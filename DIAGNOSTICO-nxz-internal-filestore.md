# Diagnóstico — `PermissionError` em `/etc/odoo/filestore/sessions` (pod `nxz-internal`)

> **Status:** diagnóstico concluído (somente leitura, nenhuma alteração aplicada no cluster).
> **Ambiente:** OKE (Oracle Kubernetes Engine), namespace `default`.
> **App:** Odoo 17 — Deployment `nxz-internal` (imagem `registry.gitlab.com/nexuz/nxz/odoo_17/main`).
> **Data da análise:** 2026-06-11.

---

## 1. Sintoma

O pod `nxz-internal-5d44d88c9c-2xf96` retornou HTTP 500 com o seguinte traceback (Odoo 17, Python 3.10):

```
PermissionError: [Errno 13] Permission denied: '/etc/odoo/filestore/sessions'
  File ".../odoo/http.py", line 2328, in session_store
    path = odoo.tools.config.session_dir
  File ".../odoo/tools/config.py", line 791, in session_dir
    os.makedirs(d, 0o700)
  File ".../os.py", line 225, in makedirs
    mkdir(name, mode)
```

O Odoo tenta criar o diretório de sessões (`session_dir = data_dir/sessions`) e falha por permissão.

---

## 2. Veredito (causa-raiz)

**Não é um problema de ownership de arquivo.** O caminho e o dono estão corretos (`101:101`).

A causa é uma **race condition de montagem**: o diretório de dados mutável do Odoo
(`data_dir = /etc/odoo/filestore`) é um **sub-mount NFS aninhado dentro de um mount
read-only** (`/etc/odoo`, vindo de um ConfigMap).

Quando o sub-mount NFS **não está montado no momento do boot** (atraso ou indisponibilidade
momentânea do servidor NFS), o caminho `/etc/odoo/filestore` "cai" para o filesystem
**read-only** do diretório pai. O Odoo então tenta criar `sessions` sobre um FS read-only
→ `PermissionError [Errno 13]`.

---

## 3. Evidências coletadas (read-only)

### 3.1. Estrutura de mounts dentro do container (`/proc/mounts`)

```
/dev/...ocivolume-root                  /etc/odoo            xfs  ro   ← ConfigMap, READ-ONLY
10.0.40.244:/odoo-storage/nxz-internal  /etc/odoo/filestore  nfs  rw   ← NFS rw, sub-mount aninhado
```

- `/etc/odoo` → **read-only** (montado do ConfigMap `nxz-internal`, projeção `..data`).
- `/etc/odoo/filestore` → **NFS rw**, servidor `10.0.40.244:/odoo-storage/nxz-internal`
  (NFS v3, TCP, `hard,timeo=600`), aninhado dentro do caminho read-only acima.

### 3.2. Configuração do Odoo

```
# /etc/odoo/odoo.conf (vindo do ConfigMap)
data_dir = /etc/odoo/filestore
```

→ Odoo deriva `session_dir = /etc/odoo/filestore/sessions`.

### 3.3. Usuário do processo

```
uid=101(odoo) gid=101(odoo) groups=101(odoo)
```

### 3.4. SecurityContext do Deployment

```
spec.template.spec.securityContext = {}          # vazio
container.securityContext           = (vazio)
initContainers                      = (nenhum)
```

Sem `fsGroup`, `runAsUser` ou `runAsGroup`. Sem initContainer de preparação/espera.

### 3.5. Volume / PVC

```
PVC  pvc-odoo-storage  →  PV odoo-storage  |  50Gi  |  ACCESS MODES: RWX (ReadWriteMany)
storageClass: (vazio — provisionamento estático NFS)  |  idade: ~3 anos
mount: subPath "nxz-internal"
```

### 3.6. Estado atual (pod saudável)

O pod substituto `nxz-internal-754547d48b-hn6vr` (12:50) subiu **sem erro**:

```
test -w /etc/odoo/filestore  → GRAVÁVEL por odoo(101)
test -w /etc/odoo            → READ-ONLY (esperado: ConfigMap)
ls -lan /etc/odoo/filestore  → drwxrwxr-x 101 101  (sessions/ filestore/ addons/ todos 101:101)
Registry loaded in 16.040s   |  restartCount = 0
```

→ Confirma que, **quando o NFS monta a tempo**, o filestore fica gravável e o Odoo sobe normal.

---

## 4. Por que é intermitente / "se resolveu sozinho"

| Momento | Pod | NFS montou a tempo? | Resultado |
|---|---|---|---|
| 12:45 | `5d44d88c9c-2xf96` | ❌ não / indisponível | `/etc/odoo/filestore` = read-only → **HTTP 500** |
| 12:50 | `754547d48b-hn6vr` | ✅ sim | filestore gravável → **OK** |

Cada novo pod tenta remontar o NFS. O sucesso depende do **timing e da disponibilidade**
do servidor NFS `10.0.40.244` no instante do boot — por isso o erro vai e volta.

---

## 5. Fatores agravantes (estruturais)

| # | Fator | Estado atual | Risco |
|---|---|---|---|
| 1 | `data_dir` aninhado em mount read-only | `/etc/odoo/filestore` dentro de `/etc/odoo` (ConfigMap ro) | Atraso do NFS no boot expõe FS read-only → o erro |
| 2 | `securityContext: {}` | sem `fsGroup`/`runAsUser` | Depende do export NFS já estar `101:101`; K8s não auto-corrige (NFS ignora `fsGroup`) |
| 3 | `strategy: RollingUpdate` | dois pods coexistem no rollout (PVC RWX) | Janela de estado inconsistente sobre o mesmo export NFS |
| 4 | NFS v3 / TCP | `10.0.40.244`, `hard,timeo=600` | Latência/pisco do servidor no boot reproduz o erro |

---

## 6. Estratégias de solução

> Ordenadas por solidez. A **opção 1** ataca a causa-raiz; as demais são defesa em profundidade.
> Recomenda-se combinar **1 + 2**.

### Opção 1 — Desaninhar o `data_dir` do mount read-only ⭐ (causa-raiz)

Mover o diretório de dados para fora de `/etc/odoo`, de modo que **nunca** haja um FS
read-only por baixo do caminho de escrita.

- `odoo.conf`: `data_dir = /var/lib/odoo`
- Deployment: montar o PVC NFS em `/var/lib/odoo` (em vez de `/etc/odoo/filestore`).
- `/etc/odoo` continua exclusivo para a config (ConfigMap, read-only) — sem sub-mount aninhado.

**Prós:** elimina a condição que gera o erro. **Contras:** exige migração do conteúdo
existente (`filestore/`, `sessions/`, `addons/`) para o novo ponto, ou reapontar o subPath.

### Opção 2 — `initContainer` que espera o NFS estar montado e gravável

Bloqueia o start do Odoo até o volume estar realmente pronto:

```yaml
initContainers:
  - name: wait-for-nfs
    image: busybox:1.36
    command:
      - sh
      - -c
      - |
        until mountpoint -q /etc/odoo/filestore && test -w /etc/odoo/filestore; do
          echo "aguardando NFS em /etc/odoo/filestore..."; sleep 1;
        done
    volumeMounts:
      - name: vol-data-dir-hom
        mountPath: /etc/odoo/filestore
        subPath: nxz-internal
```

**Prós:** simples, não muda a topologia atual. **Contras:** não remove o aninhamento
read-only; mitiga apenas a race de timing.

### Opção 3 — Trocar `strategy` para `Recreate`

Evita a sobreposição de pods no rollout (referência: o Deployment `docs-mcp` deste repo
usa `Recreate` exatamente por isso).

```yaml
spec:
  strategy:
    type: Recreate
```

**Prós:** reduz a janela de inconsistência. **Contras:** introduz pequeno downtime no
deploy; não resolve sozinho a causa-raiz.

### Opção 4 — `securityContext` explícito

Tornar a intenção de identidade/posse explícita:

```yaml
securityContext:
  runAsUser: 101
  runAsGroup: 101
  fsGroup: 101
```

**Prós:** documenta a expectativa. **Contras:** sendo NFS, o ownership real continua
ditado pelo export do servidor (`fsGroup` costuma ser ignorado em NFS) — efeito limitado.

---

## 7. Recomendação

1. **Curto prazo (mitigação):** Opção 2 (`initContainer`) + Opção 3 (`Recreate`).
   Param o sangramento sem migração de dados.
2. **Definitivo (causa-raiz):** Opção 1 — desaninhar `data_dir` para `/var/lib/odoo`,
   planejando a migração do conteúdo NFS.
3. Verificar também a **saúde/disponibilidade do servidor NFS `10.0.40.244`** durante os
   horários dos incidentes — a race só dispara quando o NFS atrasa ou pisca no boot.

---

## Apêndice — comandos de inspeção usados (todos read-only)

```bash
kubectl get deploy nxz-internal -o yaml
kubectl get pod  nxz-internal-754547d48b-hn6vr -o jsonpath='{.status.containerStatuses[*].restartCount}'
kubectl exec  nxz-internal-754547d48b-hn6vr -- id
kubectl exec  nxz-internal-754547d48b-hn6vr -- cat /proc/mounts | grep /etc/odoo
kubectl exec  nxz-internal-754547d48b-hn6vr -- grep data_dir /etc/odoo/odoo.conf
kubectl exec  nxz-internal-754547d48b-hn6vr -- ls -lan /etc/odoo /etc/odoo/filestore
kubectl exec  nxz-internal-754547d48b-hn6vr -- sh -c 'test -w /etc/odoo/filestore && echo OK'
kubectl get pvc pvc-odoo-storage
```
