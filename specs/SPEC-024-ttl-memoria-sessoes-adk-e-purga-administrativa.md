---
spec_id: SPEC-024
title: TTL Padrão de 30 Dias para Memória de Sessões ADK e Comando Administrativo de Purga por Agente
product:
  - paralax-platform
  - anero-cafe-support
  - customer-support-vehicles
  - duo-dermato-support
  - paralax-support
capability: conversational-ai-agent
scope: platform
bounded_context: "IA Conversacional & Resiliência (Core Subdomain)"
origin_module: paralax-agents-common
target_repositories:
  - repo: paralax-ia/paralax-agents-common
    wave: 0
    role: spike
  - repo: paralax-ia/argocd
    wave: 0
    role: spike
  - repo: paralax-ia/paralax-agents-common
    wave: 1
    role: shared-library
  - repo: paralax-ia/customer-support-vehicles
    wave: 2
    role: ai-agent
  - repo: paralax-ia/anero-cafe-support
    wave: 2
    role: ai-agent
  - repo: paralax-ia/duo-dermato-support
    wave: 2
    role: ai-agent
  - repo: paralax-ia/paralax-support
    wave: 2
    role: ai-agent
  - repo: paralax-ia/google-calendar-agent
    wave: 2
    role: a2a-agent
  - repo: paralax-ia/argocd
    wave: 3
    role: gitops
prompts: []
status: APPROVED
spec_version: "1.5.0"
related_specs:
  - SPEC-003
  - SPEC-010
  - SPEC-023
---

# SPEC-024: TTL Padrão de 30 Dias para Memória de Sessões ADK e Comando Administrativo de Purga por Agente

> **Product:** [`paralax-platform`](../products/paralax-platform.yaml) | [`anero-cafe-support`](../products/anero-cafe-support.yaml) | [`customer-support-vehicles`](../products/customer-support-vehicles.yaml) | [`duo-dermato-support`](../products/duo-dermato-support.yaml) | [`paralax-support`](../products/paralax-support.yaml)  
> **Business Capability:** [`conversational-ai-agent`](../capabilities/conversational-ai-agent/capability.yaml)  
> **Scope:** Platform (Transversal a todos os agentes que persistem sessões via Google ADK)  
> **Bounded Context:** IA Conversacional & Resiliência (Core Subdomain)  
> **Status:** DRAFT (submetida ao Gate 2 para aprovação humana)  
> **Versão:** `1.4.0`  
> **Autor:** Eduardo F. Santos  
> **Data de Criação:** 2026-12-04  
> **Arquitetura 12-Factor:** Nenhum arquivo de configuração versionado; o TTL e o backend de sessão são resolvidos exclusivamente por variáveis de ambiente (`SESSION_TTL_DAYS`, `SESSION_BACKEND`).  
> **Restrição de Fronteira (Inegociável):** Zero alterações em `paralax-ia/paralax-evo-crm` (SDK Python) e em `paralax-ia/evo-ai-crm-community` (CRM Core Ruby). A política de retenção é imposta exclusivamente na camada de biblioteca compartilhada (`paralax-agents-common`) no *seam* `BaseSessionService` do ADK.  
> **Diretriz de Prompts (SPEC-PROMPT-01):** Spec puramente de infraestrutura de runtime, sem agentes de IA nem instruções de LLM. `prompts: []` declarado no frontmatter e justificativa em §3.5.  
> **Escopo Restrito a Agentes ADK:** aplica-se **exclusivamente** a agentes que persistem sessão via Google ADK (§1.4). Agentes não-ADK (`evo-bot-runtime`, Go) e o CRM (`paralax-evo-crm`, `evo-ai-crm-community`) estão fora do escopo.  
> **Sem Sensor de Conformidade:** a generalização é garantida pelo **padrão ligado na biblioteca** (a factory já devolve o decorator) somado à **configuração declarativa no `argocd`** (§3.7). Nenhum passo bloqueante novo é adicionado ao `just verify` dos spokes.  
> **CLI Administrativa:** o comando que **zera a memória de um agente** é o `paralax-memory reset`, distribuído como *console script* do wheel `paralax-agents-common` — vive em `paralax/agents/common/memory/cli.py`, é declarado em `pyproject.toml` (`[project.scripts]`) e chega ao pod do agente junto com a dependência, **sem Dockerfile novo e sem infraestrutura nova** (§3.3.2).  
> **Reset com Backup:** nenhuma remoção massiva de memória ocorre sem exportação prévia e **verificada** para o Google Drive de artefatos do agente (§3.3.1, ordem *fail-closed*).

---

## 1. Contexto e Motivação

### 1.1. Problema de Negócio

Toda conversa atendida pelos agentes da Paralax IA (`customer-support-vehicles`, `anero-cafe-support`, `duo-dermato-support`, `paralax-support` e `google-calendar-agent`) é orquestrada pelo Google ADK e instancia um `session_service` (`google.adk.sessions`) cujo estado — `SessionState`, histórico de turnos e metadados de tools — é a **memória conversacional do agente** (ver `SessionState` na linguagem ubíqua de `capabilities/conversational-ai-agent/capability.yaml`).

O ecossistema **não possui hoje nenhuma política de retenção** para essa memória:

1. Não existe TTL declarado em nenhum ponto do ciclo de vida da sessão (`create_session` / `append_event`), de modo que a memória de um contato permanece indefinidamente no backend de sessões.
2. Não existe operação administrativa para **zerar a memória de um agente** (caso de uso de suporte: contexto envenenado por teste de QA, contato que exige descarte de dados, experiências com demonstrações comerciais, incidentes de prompt injection persistido no histórico).
3. `SPEC-003` (MERGED) já implementa a **recuperação automática de sessão ausente**: ao receber `SessionNotFoundError`, o orquestrador cria uma nova sessão transparente e atualiza a chave de mapeamento no Redis. Esta spec **reutiliza esse mecanismo como caminho de degradação** — é o que permite aplicar TTL e purgar memória **sem tocar em uma linha do CRM**.

### 1.2. Objetivos

- **O1 — TTL Padrão Universal:** toda sessão criada por qualquer agente que use o ADK nasce com expiração explícita, com **padrão de 30 dias**, configurável por variável de ambiente.
- **O2 — Comando Administrativo de Purga:** uma CLI operacional (`paralax-memory`) capaz de `status`, `list`, `purge`, **`reset`** e `sweep`, escopados por agente, por usuário/contato ou por sessão individual, com `--dry-run`, backup verificado e trilha de auditoria. O verbo canônico de "zerar a memória de um agente" é **`paralax-memory reset`** (§3.3.2).
- **O3 — Zero Alteração no CRM:** nenhuma mudança em `paralax-evo-crm` ou `evo-ai-crm-community`; a fronteira é o objeto `BaseSessionService` injetado no `Runner` de cada agente.
- **O4 — Reset Administrativo com Backup Verificado:** zerar a memória de um agente (`paralax-memory reset`) **somente** depois de exportar todas as sessões do escopo para o Google Drive de artefatos daquele agente, com verificação de integridade (hash/tamanho) e ordem *fail-closed*: sem backup íntegro, nenhuma sessão é removida.
- **O5 — Generalização Declarativa, sem Harness:** a política é fixada no código da biblioteca (padrão ligado, um único dono) e **explicitada** nos overlays do `argocd`; desvios são detectados por log estruturado de bootstrap, não por sensor bloqueante nos spokes.

### 1.3. Decisão Arquitetural Central — TTL no *Seam* `BaseSessionService`

O ADK exige que `Runner(session_service=...)` receba um objeto que satisfaça `google.adk.sessions.BaseSessionService`. Todos os agentes já injetam esse objeto no bootstrap (evidência: `SPEC-010` §3.3, onde `session_service=session_service` é repassado a `generate_crm_response`).

Portanto, a política de retenção é implementada como um **decorator de sessão** (`TTLSessionService`) que intercepta **toda** criação, leitura e escrita de sessão — **inclusive as chamadas feitas internamente por `paralax-evo-crm`** durante a recuperação de sessão expirada. Consequências:

- **Uma única linha** troca o comportamento em cada agente (`create_session_service(...)` em vez do construtor direto) → generalização real para todos os agentes presentes e futuros.
- O CRM SDK continua chamando `session_service.create_session(...)` / `get_session(...)` sem saber que existe TTL → **zero alteração no CRM**.
- A expiração é observada como "sessão ausente", exatamente o contrato que `SPEC-003` (Caso de Uso 3) já trata.

### 1.4. Inventário de Aplicabilidade — Somente Agentes ADK

A política alcança **todo agente que persiste sessão via Google ADK**, presente ou futuro. Como o padrão nasce **ligado** dentro de `create_session_service()` (§3.2), um agente novo que apenas use a factory herda a retenção de 30 dias **sem nenhuma variável de ambiente**. O inventário abaixo fixa o escopo, o alvo operacional da CLI e justifica cada exclusão:

| Repositório | Papel no `manifest.yaml` | Usa sessão ADK? | `app_name` esperado (confirmado na Onda 2) | Tratamento nesta spec |
| :--- | :--- | :---: | :--- | :--- |
| `customer-support-vehicles` | `ai-agent` | Sim | `vehicles` | **Onda 2** — bootstrap trocado pela factory |
| `anero-cafe-support` | `ai-agent` | Sim | `anero_cafe` | **Onda 2** — idem |
| `duo-dermato-support` | `ai-agent` | Sim | `duo_dermato` | **Onda 2** — idem |
| `paralax-support` | `ai-agent` | Sim | `support` | **Onda 2** — idem |
| `google-calendar-agent` | `a2a-agent` | Condicional | `google_calendar` | **Onda 2** — troca obrigatória; se o backend for `InMemorySessionService`, registrar `no-op` no PR e manter a factory para evoluções futuras |
| `evo-bot-runtime` | `orchestrator` (Go) | **Não** | — | **Fora de escopo** — orquestra canais, não instancia `BaseSessionService`; nenhuma alteração |
| `paralax-evo-crm` | `sdk` (Python) | Não (recebe objeto injetado) | — | **Zero alteração** — consome `create_session`/`get_session` sem saber do TTL |
| `evo-ai-crm-community` | `crm-backend` (Ruby) | Não | — | **Zero alteração** |
| `actions-workflows` | `ci-cd-platform` | N/A | — | Nenhuma — não injeta configuração de agente |
| `paralax-agents-common` | `shared-library` | Dono da política **e da CLI** | — | **Ondas 0 e 1** |
| `argocd` | `gitops` | N/A | — | **Ondas 0b e 3** — declaração + CronJobs |

> **Regra de aderência (não bloqueante):** a generalidade é *estrutural* (factory única no SDK compartilhado), não *policiada*. Um agente que instancie `VertexAiSessionService`/`DatabaseSessionService` diretamente quebra a política; a detecção é feita pelo log estruturado de bootstrap (§3.7.4), não por sensor de `just verify`.  
> **Regra de `app_name` (crítica para a CLI):** o `app_name` passado à factory é a **chave de escopo** de todas as operações administrativas (`status`, `list`, `purge`, `reset`, `sweep`). Cada PR da Onda 2 registra o valor real do `app_name` do agente, e esse valor é o que o operador usa em `paralax-memory reset --agent <app_name>` (§3.3.2). Divergência produz namespace órfão — a operação reportaria `scanned=0` sem erro, e é justamente esse silêncio que a CLI precisa evitar (ver Cenário 20).

---

## 2. Escopo e Repositórios Afetados

```
┌──────────────────────────────────────────────────────────────────────────┐
│                ONDA 0 (SPIKE) — paralax-ia/paralax-agents-common         │
│  • Script executável `tests/integration/spike_session_ttl.py`            │
│  • Prova: (a) `expire_time`/`ttl` aceitos no `create_session` do          │
│    VertexAiSessionService; (b) renovação de TTL no `append_event`;        │
│    (c) `sessions.list`/`delete` cross-user via WIF;                       │
│    (d) contrato de ausência (None vs SessionNotFoundError)               │
└───────────────────────────────────┬──────────────────────────────────────┘
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│         ONDA 0b — paralax-ia/argocd (levantamento, `task-0b`)            │
│  • Mapear Kustomize: `base/<agente>/` e `prod/<agente>/patch-env.yaml`   │
│  • Decidir: componente compartilhado vs patch por agente (§3.7)          │
│  • Nenhuma alteração de manifesto nesta onda                             │
└───────────────────────────────────┬──────────────────────────────────────┘
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│             ONDA 1 — paralax-agents-common (shared-library)              │
│  • paralax/agents/common/memory/config.py      (MemoryRetentionSettings) │
│  • paralax/agents/common/memory/session_service.py                       │
│      TTLSessionService (decorator) + create_session_service() (factory)  │
│  • paralax/agents/common/memory/purger.py      (MemoryPurger + Inventories)│
│  • paralax/agents/common/memory/backup.py      (MemoryBackup + Drive store)│
│  • paralax/agents/common/memory/cli.py         (CLI administrativa)      │
│  • pyproject.toml: [project.scripts] paralax-memory = ...               │
│  • Suíte tests/unit/ com docstrings `Business Rule:`                     │
└──────┬─────────────────┬─────────────────┬─────────────────┬─────────────┘
       ▼                 ▼                 ▼                 ▼
┌─────────────┐ ┌───────────────┐ ┌──────────────┐ ┌──────────────────────┐
│ ONDA 2      │ │ ONDA 2        │ │ ONDA 2       │ │ ONDA 2               │
│ vehicles    │ │ anero-cafe    │ │ duo-dermato  │ │ paralax-support      │
│ google-     │ │ + `SESSION_`  │ │ + `SESSION_` │ │ + `SESSION_`         │
│ calendar-   │ │   TTL_DAYS`   │ │   TTL_DAYS`  │ │   TTL_DAYS`          │
│ agent       │ │ (agent.py)    │ │ (agent.py)   │ │ (agent.py)           │
└─────────────┘ └───────────────┘ └──────────────┘ └──────────────────────┘
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│              ONDA 3 — paralax-ia/argocd (gitops)                         │
│  • `SESSION_TTL_DAYS: "30"` + `ENABLE_SESSION_TTL: "true"` por agente ADK│
│  • `MEMORY_BACKUP_FOLDER_ID` (Drive de artefatos do agente)              │
│  • CronJobs `session-ttl-sweep` (diário) + `memory-backup-purge`         │
│  • Sem sensor de conformidade nos spokes (decisão §3.7)                  │
└──────────────────────────────────────────────────────────────────────────┘
```

- [ ] **[Onda 0] `paralax-ia/paralax-agents-common` (`task-0`, `role: spike`):** executar o spike de viabilidade do §3.1 e registrar o resultado no PR (veredito por item a–h, incluindo enumeração cross-user e upload verificado no Drive). Nenhum código de produção nesta onda.
- [ ] **[Onda 0b] `paralax-ia/argocd` (`task-0b`, `role: spike`):** levantar a estrutura do repositório (`base/<agente>/deployment.yaml`, `prod/<agente>/patch-env.yaml`, `kustomization.yaml`, existência de `components/` ou `ApplicationSet`) e registrar no PR: (a) é viável um **componente Kustomize compartilhado** aplicado a todos os overlays de agente? (b) os cinco agentes ADK estão declarados e com quais nomes reais de aplicação/deployment? (c) existe CronJob no repositório hoje? (d) qual ServiceAccount os pods dos agentes usam? **Nenhuma alteração de manifesto nesta onda.**
- [ ] **[Onda 1] `paralax-ia/paralax-agents-common` (`task-1`):**
  - `paralax/agents/common/memory/config.py`: `MemoryRetentionSettings` (pydantic-settings, 12-Factor) com `SESSION_TTL_DAYS=30`, `SESSION_TTL_MODE`, `SESSION_BACKEND`, `ENABLE_SESSION_TTL`, `MEMORY_PURGE_BATCH_SIZE`, `MEMORY_PURGE_MAX_RETRIES`.
  - `paralax/agents/common/memory/session_service.py`: `TTLSessionService` (proxy transparente sobre `BaseSessionService`), `resolve_session_expire_at()` e a factory `create_session_service()`.
  - `paralax/agents/common/memory/purger.py`: `MemoryPurger`, `MemoryPurgeScope`, `MemoryPurgeReport` e as estratégias de inventário (`VertexSessionInventory`, `DatabaseSessionInventory`, `AdkSessionInventory`) + limpeza de mapeamentos órfãos no Redis.
  - `paralax/agents/common/memory/index.py`: `SessionUserIndex` — índice `SET` de `user_id` por `app_name` no Redis, alimentado *best-effort* pelo `TTLSessionService.create_session`; **pré-requisito do inventário cross-user** do `reset` (§3.3).
  - `paralax/agents/common/memory/backup.py`: `MemoryBackup`, `MemoryBackupReport`, `MemoryBackupStore` (protocolo) e `DriveMemoryBackupStore` (export para o Drive de artefatos do agente via Service Account, com verificação de integridade por `md5Checksum`/`size` antes da remoção).
  - `paralax/agents/common/memory/cli.py` + subpacote `memory/commands/` (`status.py`, `list.py`, `purge.py`, `reset.py`, `sweep.py`, `backups.py`): implementação de todos os subcomandos, `--json`, exit codes `0/2/3/4/5` e `--operator` (§3.3.2).
  - **`pyproject.toml`:** declarar o *console script* `[project.scripts] paralax-memory = "paralax.agents.common.memory.cli:main"` — é **a entrega que materializa o comando administrativo em todos os agentes** (o binário entra no `PATH` de qualquer imagem que instale o wheel, sem alteração de Dockerfile).
  - Suíte `tests/unit/` com docstrings `Business Rule:` cobrindo TTL, expiração observada como ausência, idempotência de purga, `--dry-run`, escopo por usuário e **a superfície da CLI** (parsing de argumentos, confirmação obrigatória, mapeamento de exit codes).
- [ ] **[Onda 2] `paralax-ia/customer-support-vehicles` / `anero-cafe-support` / `duo-dermato-support` / `paralax-support` (`task-2..5`):**
  - `uv lock --upgrade-package paralax-agents-common` para a versão publicada na Onda 1 (**isso já instala o binário `paralax-memory` na imagem**; nenhum Dockerfile é alterado).
  - Substituir a construção direta do `session_service` no bootstrap (`agent.py` / `shared_libraries/agent.py`) por `create_session_service(app_name=resolve_app_name())`.
  - **Não** duplicar `SESSION_TTL_DAYS` no `config.py` do agente: o padrão tem **um único dono** (a biblioteca) e é fixado declarativamente no `argocd` (Onda 3).
  - Emitir no bootstrap **um** log estruturado `event=memory_retention app_name=<str> ttl_days=<n> enabled=<bool> backend=<str> — mecanismo de detecção de desvio **sem** sensor de conformidade (§3.7.4) e fonte do `app_name` usado pela CLI.
  - Testes unitários em `tests/unit/` provando que o serviço injetado é o decorator, que o TTL resolvido é 30 dias por padrão e que o `app_name` do log é igual ao `app_name` do `Runner`.
  - **Smoke manual registrado no PR (não é sensor de CI):** `kubectl -n prod exec deploy/<agente> -- paralax-memory status --agent <app_name>` deve retornar `backend=vertex` e a janela de TTL resolvida.
- [ ] **[Onda 2] `paralax-ia/google-calendar-agent` (`task-6`):** único agente de aplicabilidade **condicional** (§1.4). Confirmar em código se persiste sessão via ADK; se o backend for `InMemorySessionService`, registrar `no-op` explícito no PR (com a evidência do arquivo/linha) e manter a factory mesmo assim para preservar a política em evoluções futuras. **Nenhum outro agente fora dos cinco é tocado.**
- [ ] **[Onda 3] `paralax-ia/argocd` (`task-7`):** conforme veredito da Onda 0b, declarar nos overlays `prod/<agente>/patch-env.yaml` (ou no componente Kustomize compartilhado, se existir): `SESSION_TTL_DAYS: "30"`, `ENABLE_SESSION_TTL: "true"`, `MEMORY_BACKUP_FOLDER_ID` (Drive de artefatos **daquele** agente) e `MEMORY_BACKUP_RETENTION_DAYS: "90"`. CronJobs: `session-ttl-sweep` (diário, `0 4 * * *`) e `memory-backup-purge` (semanal). **Nenhum sensor de conformidade** é adicionado aos spokes (§3.7).

---

## 3. Contratos de Interface

> **Mapa rápido da CLI administrativa (para localizar o comando de reset):**
> - **Onde o código vive:** `paralax-agents-common` → `paralax/agents/common/memory/cli.py` (Onda 1, §2).
> - **Como vira comando:** `pyproject.toml` → `[project.scripts] paralax-memory = "paralax.agents.common.memory.cli:main"`.
> - **Como chega ao agente:** o wheel é instalado na imagem do agente pela dependência `paralax-agents-common` (Onda 2) — sem Dockerfile novo.
> - **Como se zera a memória:** `paralax-memory reset --agent <app_name> --confirm <app_name> --operator <id>` (§3.3.1 ordem *fail-closed* / §3.3.2 receita operacional).

### 3.1. Viabilidade Técnica e Compatibilidade de SDKs / APIs Externas

- **Dependências Externas / SDKs:**
  - `google-adk[a2a]>=2.7.1` (`google.adk.sessions.base_session_service.BaseSessionService`, `VertexAiSessionService`, `DatabaseSessionService`, `InMemorySessionService`).
  - `google-cloud-aiplatform` / `vertexai` (Agent Engine Sessions API — backend de produção dos agentes).
  - `pydantic-settings>=2.0.0` (configuração 12-Factor).
  - `click>=8.1` (CLI administrativa, mesma família já usada pelo `harness`).
  - `redis>=5.0` (opcional — higienização do mapeamento `conversation → vertex_session_id`).
- **Protocolo e Modo de Execução:** substituição de objeto em processo (decorator síncrono de interface assíncrona) + operação administrativa *out-of-band* (CLI executada dentro do pod do agente via `kubectl exec`, ou como Job/CronJob no namespace `prod`), com credenciais já disponíveis no workload (ADC / WIF).
- **Limitações Conhecidas e Paridade de Recursos:**
  - [ ] **Pendente de spike:** a `VertexAiSessionService.create_session()` da versão fixada repassa `expire_time`/`ttl` à Agent Engine Sessions API? Se **não** repassar, a estratégia é subclasse do serviço Vertex que injeta o campo via cliente `vertexai` (mantendo a interface ADK).
  - [ ] **Pendente de spike:** é possível **renovar** `expire_time` de uma sessão existente (`SESSION_TTL_MODE=sliding`)? Se não, o modo `sliding` é degradado para `absolute` com log de aviso único (nunca silencioso).
  - [ ] **Pendente de spike:** o contrato de ausência do `get_session` na versão fixada é `None` ou `SessionNotFoundError`. O decorator **espelha** o comportamento do serviço interno (sonda de capacitação na construção) para não alterar a semântica observada pelo `paralax-evo-crm`.
  - [ ] **Pendente de spike:** `sessions.list`/`sessions.delete` cross-user exigem `roles/aiplatform.user` (permissões `aiplatform.sessions.*`); confirmar que a SA usada no pod as possui para a purga por agente.
  - [ ] **Pendente de spike:** é possível **enumerar todos os usuários/sessões** de um `app_name` sem conhecer cada `user_id`? Hoje `list_sessions` é por `user_id`; se o backend não oferecer enumeração cross-user, o inventário depende do `SessionUserIndex` (§3.3).
  - [ ] **Pendente de spike:** `delete_session` exige `session_id` conhecido — confirmar remoção por `(app_name, user_id, session_id)` sem listagem global e o comportamento com sessão já ausente (`404`/`None`).
  - [ ] **Pendente de spike (bloqueante do desenho):** o proxy `TTLSessionService` **deve delegar atributos e métodos não sobrescritos** ao serviço concreto (`__getattr__`/`__setattr__` transparentes), pois `Runner`, callbacks e o SDK podem acessar superfície **além** dos cinco métodos de `BaseSessionService` (`list_events`, `delete_session`, atributos de `VertexAiSessionService`). Inventariar por introspecção quais membros o `Runner` da versão fixada acessa e provar que a delegação preserva `isinstance`/duck-typing e que atributo ausente no serviço interno continua levantando `AttributeError` (nunca silenciar).
  - [ ] **Pendente de spike:** a Service Account do pod consegue `files.create` no Drive de artefatos (escopo mínimo `drive.file`, pasta compartilhada com a SA) e o arquivo enviado expõe `md5Checksum`/`size` legíveis para verificação **antes** da remoção.
  - **Sem limitação de formato/payload:** a operação não toca conteúdo de mensagens (nenhum parse de áudio/imagem é envolvido).
- **Estratégia de Spike (Onda 0):** `tests/integration/spike_session_ttl.py` em `paralax-agents-common`, executável contra o projeto `paralax-prod`, cobrindo exatamente os **oito** itens marcados acima (a–h). **Nenhuma implementação da Onda 1 começa antes do veredito.**
- **Plano de Fallback Arquitetural:**
  1. **Vertex sem TTL nativo:** o decorator grava `session_expire_at` no `state` da sessão e o `sweep` (CronJob diário) deleta as sessões vencidas via CLI — comportamento funcional equivalente, com expiração observada no `get_session` até o sweep passar.
  2. **Backend `DatabaseSessionService`:** TTL sempre por coluna/estado + `sweep` (não há expiração nativa).
  3. **Backend `InMemorySessionService`:** TTL aplicado no estado; o processo já descarta tudo ao reiniciar — nenhuma ação adicional.
  4. **Falha de credenciais na purga:** a CLI aborta com exit code `4` e mensagem explícita (nunca reduz o escopo silenciosamente).
  5. **Falha no backup (Drive) durante o `reset`:** a CLI aborta com exit code `5` e **nenhuma** sessão é removida (ordem *fail-closed*, §3.3.1). Não existe caminho de "backup parcial + remoção".
  6. **Drive indisponível:** o `reset` não roda; a expiração por TTL continua sendo aplicada pelo decorator e pelo `sweep`, sem exceção.

---

### 3.2. Decorator de TTL e Factory (`paralax-agents-common` — `paralax/agents/common/memory/session_service.py`)

```python
from datetime import datetime
from typing import Any, Literal

from google.adk.sessions.base_session_service import BaseSessionService

SESSION_EXPIRE_STATE_KEY = "paralax_session_expire_at"
SESSION_TTL_CREATED_AT_KEY = "paralax_session_created_at"


def resolve_session_expire_at(
    created_at: datetime,
    ttl_days: int,
) -> datetime:
    """Calcula o instante de expiração de uma sessão a partir da criação e do TTL.

    Business Rule: o TTL padrão de retenção de memória conversacional é de 30 dias.

    Args:
        created_at: Instante (timezone-aware, UTC) de criação da sessão.
        ttl_days: Janela de retenção em dias (padrão 30).

    Returns:
        Instante de expiração em UTC.

    Raises:
        ValueError: Se `ttl_days` for menor ou igual a zero.
    """
    ...


class TTLSessionService(BaseSessionService):
    """Decorator transparente que impõe política de retenção sobre um `BaseSessionService`.

    Encapsula qualquer implementação concreta do ADK (`VertexAiSessionService`,
    `DatabaseSessionService` ou `InMemorySessionService`) sem alterar sua semântica
    observável, adicionando três garantias:
        1. Toda sessão criada recebe expiração explícita (`session_expire_at` no
           `state` e, quando suportado pelo backend, `expire_time`/`ttl` nativo).
        2. Sessões vencidas são observadas como ausentes, acionando a recuperação
           automática já existente em `paralax-evo-crm` (SPEC-003, Caso de Uso 3).
        3. Sessões vencidas são removidas do backend na primeira leitura (best-effort)
           e pelo comando administrativo `sweep`.

    Attributes:
        inner: Serviço de sessão concreto delegado.
        settings: Configuração de retenção resolvida por variáveis de ambiente.
        raises_on_missing: Espelha o contrato de ausência do serviço interno.
    """

    def __init__(
        self,
        inner: BaseSessionService,
        settings: "MemoryRetentionSettings",
        raises_on_missing: bool = True,
    ) -> None: ...

    async def create_session(
        self,
        *,
        app_name: str,
        user_id: str,
        state: dict[str, Any] | None = None,
        session_id: str | None = None,
    ) -> Any:
        """Cria a sessão já com expiração declarada.

        Injeta `SESSION_TTL_CREATED_AT_KEY` e `SESSION_EXPIRE_STATE_KEY` no estado
        mesclado (preservando o estado do chamador) e, quando o backend oferece TTL
        nativo, repassa `expire_time` calculado. Idempotente: se o chamador já
        declarou expiração, ela é respeitada.
        """
        ...

    async def get_session(
        self,
        *,
        app_name: str,
        user_id: str,
        session_id: str,
        config: Any | None = None,
    ) -> Any | None:
        """Recupera a sessão, tratando sessões vencidas como ausentes.

        Se `session_expire_at` (ou, para sessões legadas sem TTL declarado,
        `created_at + SESSION_TTL_DAYS`) já passou, dispara remoção best-effort e
        devolve o mesmo contrato de ausência do serviço interno (`None` ou
        `SessionNotFoundError`).
        """
        ...

    async def append_event(self, session: Any, event: Any) -> Any:
        """Delega a escrita de turno e, em modo `sliding`, renova a expiração."""
        ...

    async def list_sessions(self, *, app_name: str, user_id: str) -> Any:
        """Lista sessões delegando ao backend, ocultando as já vencidas."""
        ...

    async def delete_session(self, *, app_name: str, user_id: str, session_id: str) -> None:
        """Remove a sessão no backend (usada pela purga administrativa)."""
        ...


def create_session_service(
    app_name: str,
    inner: BaseSessionService | None = None,
    settings: "MemoryRetentionSettings | None" = None,
) -> BaseSessionService:
    """Factory única usada por todos os agentes para obter o serviço de sessão.

    Resolve o backend por `SESSION_BACKEND` (ou por inferência de ambiente quando
    vazio: `vertex` quando há `GOOGLE_CLOUD_PROJECT`, `database` quando há
    `SESSION_DB_URL`, `memory` caso contrário), constrói o serviço concreto via API
    pública do ADK e o encapsula em `TTLSessionService`. Se `ENABLE_SESSION_TTL`
    for `False`, devolve o serviço interno sem decorator (escape hatch operacional).

    Args:
        app_name: Nome canônico do agente (mesmo `app_name` usado pelo `Runner`).
        inner: Serviço concreto opcional para injeção em testes.
        settings: Configuração de retenção; resolvida do ambiente quando omitida.

    Returns:
        Instância de `BaseSessionService` pronta para o `Runner`.
    """
    ...
```

> **Nota de retrocompatibilidade:** `TTLSessionService` é *proxy*, não herdeiro de nenhuma implementação concreta. Nenhum chamador (`Runner`, `generate_crm_response` de `paralax-evo-crm`, callbacks dos agentes) é alterado.  
> **Nota de delegação (obrigatória):** o proxy delega **qualquer** atributo não sobrescrito ao serviço concreto (`__getattr__`) e preserva `AttributeError` para membros inexistentes — um proxy fechado nos cinco métodos de `BaseSessionService` quebra o `Runner` em runtime (verificado na Onda 0, item *h*).  
> **Nota de generalização (padrão ligado):** `create_session_service()` devolve o decorator **por padrão** (`ENABLE_SESSION_TTL=true` e `SESSION_TTL_DAYS=30` como *defaults de código*). Um agente novo que apenas use a factory herda a política **sem nenhuma variável de ambiente**; a configuração no `argocd` (§3.7) existe para **fixar e auditar** o valor, não para ativá-lo.  
> **Nota de `app_name` único:** o `app_name` passado à factory **deve** ser idêntico ao usado no `Runner`, nas chaves de mapeamento do Redis **e no argumento `--agent` da CLI** (§3.3.2). Divergência cria namespace órfão e o TTL nunca é aplicado (falha muda). A factory expõe `resolve_app_name()` para que o bootstrap tenha **uma única** fonte do nome.  
> **Convivência com a SPEC-023:** `create_cached_app(name=...)` (App/Context Caching) e `create_session_service(app_name=...)` compartilham o **mesmo** `name`; nenhum contrato MERGED da SPEC-023 é alterado.

---

### 3.3. Contrato da Purga Administrativa (`paralax/agents/common/memory/{purger,index,backup}.py`)

```python
from datetime import datetime
from typing import Any, Protocol

from pydantic import BaseModel, Field


class MemoryPurgeScope(BaseModel):
    """Escopo de uma operação de purga de memória conversacional.

    Attributes:
        app_name: Agente alvo (obrigatório; barreira contra purga acidental global).
        user_id: Restringe a purga a um contato/usuário específico.
        session_id: Restringe a purga a uma sessão específica.
        created_before: Remove apenas sessões criadas antes deste instante.
        include_redis_mapping: Higieniza o mapeamento conversa ➔ sessão no Redis.
            `False` por **padrão**: remover a sessão no backend já basta, porque a
            recuperação da SPEC-003 (Caso de Uso 3) remapeia a próxima conversa para
            uma sessão nova e vazia. O `True` é **opt-in** (`--include-redis-mapping`)
            e existe apenas para remover chaves órfãs de conversas encerradas; ligá-lo
            acopla a biblioteca ao schema de chaves Redis do CRM.
        dry_run: Quando `True`, apenas contabiliza; não remove nada.
        backup: Quando `True` (padrão), exporta a memória para o Drive antes de remover.
    """

    app_name: str
    user_id: str | None = None
    session_id: str | None = None
    created_before: datetime | None = None
    include_redis_mapping: bool = False
    dry_run: bool = False
    backup: bool = True


class MemoryPurgeReport(BaseModel):
    """Resultado auditável de uma operação de purga.

    Attributes:
        app_name: Agente alvo.
        scanned: Sessões inventariadas.
        deleted: Sessões efetivamente removidas.
        skipped: Sessões preservadas por não pertencerem ao escopo.
        failed: Pares (session_id, motivo) das remoções que falharam.
        redis_keys_deleted: Chaves de mapeamento removidas.
        duration_ms: Tempo total da operação.
        dry_run: Indica execução em modo de simulação.
        operator: Identidade do operador (`--operator` ou `MEMORY_PURGE_OPERATOR`).
        users_enumerated: Usuários distintos descobertos pelo inventário.
        backup: Metadados do export enviado ao Drive (ausente em `dry_run`).
    """

    app_name: str
    scanned: int = 0
    deleted: int = 0
    skipped: int = 0
    failed: list[tuple[str, str]] = Field(default_factory=list)
    redis_keys_deleted: int = 0
    duration_ms: int = 0
    dry_run: bool = False
    operator: str = ""
    users_enumerated: int = 0
    backup: "MemoryBackupReport | None" = None


class SessionUserIndex:
    """Índice de usuários por agente, pré-requisito do inventário cross-user.

    Mantém um `SET` no Redis (`memory:users:<app_name>`) alimentado *best-effort*
    pelo `TTLSessionService.create_session`. Existe porque `list_sessions` do ADK é
    **por `user_id`**: sem o índice, `reset --all` só alcançaria usuários que o
    operador soubesse enumerar — remoção parcial silenciosa, exatamente o que esta
    spec proíbe. Ausência de Redis aborta a operação (exit `4`), nunca a degrada
    para um subconjunto.
    """

    def __init__(self, redis_client: Any | None, app_name: str) -> None: ...

    def register(self, user_id: str) -> None:
        """Registra um `user_id` conhecido (chamado na criação de sessão)."""
        ...

    def users(self) -> list[str]:
        """Enumera os usuários conhecidos do agente."""
        ...


class MemoryBackup(BaseModel):
    """Metadados de um export de memória enviado ao Drive de artefatos do agente.

    Attributes:
        agent: Agente exportado.
        folder_id: Pasta (Drive de artefatos) que recebeu o arquivo.
        file_id: ID do arquivo no Drive (fonte de verdade do link de auditoria).
        name: Nome determinístico `<agent>/<UTC ISO>-<escopo>-memory.json.gz`.
        size_bytes: Tamanho do arquivo enviado.
        md5_checksum: Checksum lido **de volta** do Drive após o upload.
        sessions: Sessões contidas no export.
        verified: `True` somente após leitura confirmada no Drive.
    """

    agent: str
    folder_id: str
    file_id: str
    name: str
    size_bytes: int
    md5_checksum: str
    sessions: int
    verified: bool = False


class MemoryBackupReport(BaseModel):
    """Resultado do backup que precede a remoção.

    Attributes:
        created: Backups efetivamente criados.
        skipped: Backups pulados (`--no-backup` explícito ou `dry_run`).
        failed: Pares (nome, motivo) das falhas — bloqueiam a remoção.
        backups: Metadados dos arquivos verificados.
    """

    created: int = 0
    skipped: int = 0
    failed: list[tuple[str, str]] = Field(default_factory=list)
    backups: list[MemoryBackup] = Field(default_factory=list)


class MemoryBackupStore(Protocol):
    """Contrato de armazenamento de export de memória (implementável em teste)."""

    async def save(self, agent: str, payload: bytes, scope: str) -> MemoryBackup: ...

    async def purge_older_than(self, agent: str, days: int) -> int: ...


class DriveMemoryBackupStore:
    """Export de memória para o Google Drive de artefatos do agente.

    Reutiliza a Service Account já usada pelo SDK compartilhado para o Drive
    (SPEC-016/021/022) e o mesmo `google-api-python-client`, sem dependência nova.
    Escreve um único `.json.gz` por operação, lê de volta `md5Checksum`/`size` e só
    então devolve `verified=True`.

    Business Rule: a memória exportada é dado pessoal — o arquivo vai para a pasta
    restrita do agente e nunca para pasta publicamente compartilhada.
    """

    def __init__(self, folder_id: str, agent: str, service: Any | None = None) -> None: ...

    async def save(self, agent: str, payload: bytes, scope: str) -> MemoryBackup: ...

    async def purge_older_than(self, agent: str, days: int) -> int:
        """Remove backups do agente mais antigos que a retenção declarada."""
        ...


class MemoryPurger:
    """Executor da purga administrativa de memória de um agente.

    Combina um inventário específico do backend (Vertex, Database ou ADK genérico)
    com remoção em lotes, retentativas com backoff exponencial e registro estruturado
    de auditoria (agente, escopo, contagens, operador). Falhas individuais são
    acumuladas em `MemoryPurgeReport.failed` e **nunca** mascaradas.
    """

    def __init__(
        self,
        inventory: "SessionInventory",
        settings: "MemoryRetentionSettings",
        redis_client: Any | None = None,
    ) -> None: ...

    async def purge(self, scope: MemoryPurgeScope) -> MemoryPurgeReport:
        """Remove as sessões do escopo informado de forma idempotente.

        Business Rule: a purga por agente exige escopo explícito; nenhuma remoção
        massiva acontece sem `user_id`, `session_id` ou confirmação `--yes`.
        """
        ...

    async def reset(
        self,
        app_name: str,
        confirm: str,
        operator: str,
        dry_run: bool = False,
        backup: bool = True,
    ) -> MemoryPurgeReport:
        """Zera a memória de **um agente**, exportando antes para o Drive.

        Business Rule: nenhuma remoção massiva ocorre sem backup verificado — a
        ordem é exportar, verificar, remover, higienizar o Redis e reportar.
        """
        ...

    async def sweep(self, app_name: str, dry_run: bool = False) -> MemoryPurgeReport:
        """Remove sessões vencidas (fallback para backends sem TTL nativo)."""
        ...
```

**Superfície de linha de comando (`paralax-memory`):**

| Comando | Efeito | Saída |
| :--- | :--- | :--- |
| `paralax-memory --version` | Versão do pacote `paralax-agents-common` instalado na imagem | Texto |
| `paralax-memory status --agent anero_cafe` | Total de sessões, vencidas, janela de TTL resolvida e backend | Texto; `--json` para máquina |
| `paralax-memory list --agent anero_cafe --limit 50` | Inventário (`session_id`, `user_id`, `create_time`, `expire_at`) | Tabela ou JSON |
| `paralax-memory purge --agent anero_cafe --session <id> --yes` | Zera a memória de uma conversa | `MemoryPurgeReport` |
| `paralax-memory purge --agent anero_cafe --user <user_id> --yes` | Zera a memória de um contato | `MemoryPurgeReport` |
| **`paralax-memory reset --agent anero_cafe --confirm anero_cafe --operator <id>`** | **Zera a memória do agente (verbo canônico)**, com backup prévio no Drive e higienização do Redis | `MemoryPurgeReport` (com `backup`) |
| `paralax-memory reset --agent anero_cafe --confirm anero_cafe --operator <id> --dry-run` | Simula o reset: inventaria e estima o backup; **não envia** e **não** remove | `MemoryPurgeReport` (`dry_run=true`) |
| `paralax-memory reset ... --no-backup --force-no-backup` | Reset **sem** backup: exige segunda flag explícita | `MemoryPurgeReport` |
| `paralax-memory purge --agent anero_cafe --all --confirm anero_cafe` | Alias legado de `reset` (mesma ordem *fail-closed*) | `MemoryPurgeReport` |
| `paralax-memory backups list --agent anero_cafe` | Lista exports no Drive (nome, data, sessões, `verified`) | Tabela ou JSON |
| `paralax-memory backups purge --agent anero_cafe --older-than 90` | Aplica a retenção dos próprios backups (LGPD) | Contagem de removidos |
| `paralax-memory purge --agent anero_cafe --all --dry-run` | Simulação: conta sem remover | `MemoryPurgeReport` (`dry_run=true`) |
| `paralax-memory reset ... --include-redis-mapping` | **Opt-in:** também higieniza as chaves `conversa ➔ sessão` no Redis (padrão: não toca no Redis) | `MemoryPurgeReport` (`redis_keys_deleted`) |
| `paralax-memory sweep --agent anero_cafe` | Remove sessões vencidas (job diário) | `MemoryPurgeReport` |

**Códigos de saída:** `0` sucesso · `2` escopo inválido/confirmação ausente · `3` falhas parciais (relatório detalhado em `failed`) · `4` falha de credenciais/conectividade com backend ou Redis · `5` **backup não verificado — nada foi removido**.

#### 3.3.1. Reset com Backup Verificado — Ordem *Fail-Closed*

`reset` é o verbo operacional de "zerar a memória de um agente". A sequência é **estritamente ordenada** e cada etapa bloqueia a seguinte:

1. **Autorização:** `--agent <x> --confirm <x>` + `--operator`/`MEMORY_PURGE_OPERATOR`. Sem operador identificado → exit `2` (trilha de auditoria é obrigatória).
2. **Inventário:** `SessionUserIndex` (Redis) ∪ inventário do backend (§3.1, itens e/f) produz `(user_id, session_id)` de **todas** as sessões do `app_name`. Usuário presente no índice e ausente no backend é contabilizado, não ignorado.
3. **Export:** sessões serializadas em `memory.json.gz` (estado, eventos, metadados, `create_time`, `expire_at`), sem transformação semântica, com cabeçalho de esquema `{"schema": "paralax.memory.backup/1"}`.
4. **Upload e verificação:** `DriveMemoryBackupStore.save()` cria o arquivo na pasta de artefatos do agente e **lê de volta** `md5Checksum`/`size`. `verified=False` ⇒ exit `5`, **zero remoções**.
5. **Remoção:** `delete_session` em lotes (`MEMORY_PURGE_BATCH_SIZE`) com retentativas (`MEMORY_PURGE_MAX_RETRIES`).
6. **Higienização:** mapeamento `conversa ➔ sessão` no Redis; falha aqui é registrada e **não** interrompe a remoção já feita (§4, Cenário 9).
7. **Relatório:** `operator`, `users_enumerated`, `backup` (`file_id`, `md5`, `sessions`, `verified`), `deleted`, `failed`.

> **Retenção dos backups:** o export contém memória conversacional (dado pessoal) e herda a política — `MEMORY_BACKUP_RETENTION_DAYS=90`, limpo pelo CronJob `memory-backup-purge` (§3.7). Backup **não** é arquivo permanente: é janela de recuperação.  
> **Uma pasta por agente:** `MEMORY_BACKUP_FOLDER_ID` é específico do agente, compartilhado apenas com a SA do agente e com o grupo de operadores — o reset de `anero-cafe` não toca o histórico de `vehicles`.

#### 3.3.2. Onde a CLI Vive, Como Ela Chega ao Agente e Como Zerar a Memória

**a) Código, declaração e distribuição**

| Aspecto | Definição |
| :--- | :--- |
| **Repositório** | `paralax-ia/paralax-agents-common` (Onda 1) |
| **Módulo** | `paralax/agents/common/memory/cli.py` (+ subpacote `memory/commands/`: `status.py`, `list.py`, `purge.py`, `reset.py`, `sweep.py`, `backups.py`) |
| **Entrypoint declarado** | `pyproject.toml` → `[project.scripts] paralax-memory = "paralax.agents.common.memory.cli:main"` |
| **Framework de CLI** | `click>=8.1` (subcomandos + `--json` global) |
| **Distribuição** | Wheel SemVer `minor` publicado no Artifact Registry no fechamento da Onda 1 |
| **Chegada ao pod** | O agente já depende de `paralax-agents-common`; `uv lock --upgrade-package paralax-agents-common` (Onda 2) instala o *console script* no `PATH` do container — **nenhum Dockerfile é alterado, nenhuma imagem extra é construída** |
| **Prova de disponibilidade** | `kubectl -n prod exec deploy/<agente> -- paralax-memory --version` (smoke manual registrado no PR da Onda 2 — **não** é sensor de CI, §3.7) |

**b) Modos de execução (todos sem infraestrutura nova)**

| Modo | Quando usar | Comando base | Observação |
| :--- | :--- | :--- | :--- |
| **`kubectl exec` no pod do agente (recomendado)** | Operação pontual de reset/purga | `kubectl -n prod exec -it deploy/<agente> -- paralax-memory ...` | Herda **todo** o ambiente do workload: `SESSION_BACKEND`, `MEMORY_BACKUP_FOLDER_ID`, conexão Redis, `GOOGLE_CLOUD_PROJECT` e a Workload Identity (WIF) já configurada — zero configuração adicional |
| **Job efêmero no namespace `prod`** | Purgar sem pod em execução/derrubado | `kubectl -n prod create job --from=cronjob/...` ou manifesto ad-hoc com a mesma imagem | **Obrigatório** reutilizar a mesma `serviceAccountName` e o mesmo `envFrom`/`env` do Deployment; caso contrário a WIF não resolve e a CLI falha com exit `4` |
| **CronJob** | `sweep` diário e `backups purge` semanal | declarado no `argocd` (§3.7.3) | Não é reset; é higiene programada |

**c) Receita canônica — zerar a memória de um agente**

```bash
# 0) Descobrir o alvo e o app_name canônico (o mesmo logado no bootstrap, §3.7.4)
kubectl -n prod get deploy | grep -E 'anero|vehicles|duo|paralax-support|calendar'
kubectl -n prod logs deploy/anero-cafe-support | grep 'event=memory_retention'

# 1) Inventariar SEM remover nada (valida app_name, backend, TTL e volume)
kubectl -n prod exec deploy/anero-cafe-support -- \
  paralax-memory status --agent anero_cafe --json

# 2) Ensaiar o reset (não envia backup, não remove)
kubectl -n prod exec deploy/anero-cafe-support -- \
  paralax-memory reset --agent anero_cafe --confirm anero_cafe \
  --operator "$USER" --dry-run --json

# 3) Executar o reset (backup verificado ➔ remoção), com trilha de auditoria
kubectl -n prod exec -it deploy/anero-cafe-support -- \
  paralax-memory reset --agent anero_cafe --confirm anero_cafe --operator "$USER"

# 4) Conferir o backup no Drive de artefatos do agente
kubectl -n prod exec deploy/anero-cafe-support -- \
  paralax-memory backups list --agent anero_cafe
```

Escopos menores seguem a mesma CLI, trocando `reset` por `purge`:

```bash
# Um contato
kubectl -n prod exec deploy/anero-cafe-support -- \
  paralax-memory purge --agent anero_cafe --user +5511998765432 --yes --operator "$USER"

# Uma conversa
kubectl -n prod exec deploy/anero-cafe-support -- \
  paralax-memory purge --agent anero_cafe --session <session_id> --yes --operator "$USER"
```

**d) Pré-requisitos de runtime da execução**

- `SESSION_BACKEND` e `GOOGLE_CLOUD_PROJECT` resolvidos (herdados do Deployment).
- Permissões `aiplatform.sessions.*` na SA do pod (§3.1, itens *d*/*e*/*f*).
- `MEMORY_BACKUP_FOLDER_ID` preenchido (Onda 3) e pasta compartilhada com a SA (`drive.file`).
- Conectividade com o Redis usado pela SPEC-003 **somente** para o `SessionUserIndex` — ausência ⇒ exit `4`, nunca degradação para subconjunto (§4, Cenário 14).

**e) Diagnóstico por código de saída**

| Exit | Significado | Ação do operador |
| :---: | :--- | :--- |
| `0` | Concluído (ou nada a fazer — idempotente) | Conferir `scanned`/`deleted` no relatório |
| `2` | Escopo inválido, `--confirm`/`--operator` ausente | Corrigir o comando; nada foi removido |
| `3` | Falhas parciais | Ler `failed` no relatório; reexecutar é seguro (idempotente) |
| `4` | Credenciais/backend/Redis inacessíveis | Verificar WIF, `app_name` e `SESSION_BACKEND`; **nada** foi removido |
| `5` | Backup não verificado | Verificar Drive/`MEMORY_BACKUP_FOLDER_ID`; **nada** foi removido |

> **Desvio silencioso proibido:** `reset` com `scanned=0` **não** é sucesso operacional; a CLI emite aviso explícito (`event=memory_reset_empty_scope app_name=<x>`) e o operador deve confirmar o `app_name` no log de bootstrap antes de considerar o agente limpo. Isso evita o pior cenário administrativo: acreditar que a memória foi zerada quando o escopo estava errado.

---

### 3.4. Matriz de Variáveis de Ambiente 12-Factor

| Variável | Tipo | Padrão no Código | Valor no ArgoCD (`prod`) | Descrição |
| :--- | :---: | :---: | :---: | :--- |
| `SESSION_TTL_DAYS` | `int` | `30` | `"30"` | Janela de retenção da memória conversacional. **Padrão universal de 30 dias.** |
| `SESSION_TTL_MODE` | `str` | `absolute` | `"absolute"` | `absolute` (criação + TTL) ou `sliding` (renovado a cada turno, se o backend suportar). |
| `ENABLE_SESSION_TTL` | `bool` | `true` | `"true"` | Escape hatch: desliga o decorator em incidentes (retorna ao comportamento legado). |
| `SESSION_BACKEND` | `str` | `""` (inferido) | `"vertex"` | Força o backend (`vertex` \| `database` \| `memory`). |
| `SESSION_DB_URL` | `str` | `""` | — | DSN do `DatabaseSessionService`, quando aplicável. |
| `MEMORY_PURGE_BATCH_SIZE` | `int` | `100` | `"100"` | Tamanho do lote de remoção. |
| `MEMORY_PURGE_MAX_RETRIES` | `int` | `3` | `"3"` | Retentativas por sessão com backoff exponencial. |
| `MEMORY_PURGE_OUTPUT` | `str` | `text` | `"json"` | Formato do relatório (`text` \| `json`) para coleta em logs. |
| `MEMORY_BACKUP_ENABLED` | `bool` | `true` | `"true"` | Export obrigatório antes de remoção massiva. Desligar exige `--no-backup --force-no-backup` por operação, nunca por env em produção. |
| `MEMORY_BACKUP_FOLDER_ID` | `str` | `""` | *por agente* | Pasta do Drive de artefatos **do agente** que recebe os exports. Ausente ⇒ `reset` falha com exit `5`. |
| `MEMORY_BACKUP_RETENTION_DAYS` | `int` | `90` | `"90"` | Retenção dos próprios backups (LGPD), aplicada por `memory-backup-purge`. |
| `MEMORY_PURGE_OPERATOR` | `str` | `""` | *por execução* | Identidade do operador na auditoria; `--operator` tem precedência. |

> Nenhuma variável existente muda de nome, tipo ou semântica. A mudança é **puramente aditiva**.

---

### 3.5. Governança de Prompts (SPEC-PROMPT-01)

**`prompts: []` — nenhum prompt criado, alterado ou promovido.** A entrega é composta exclusivamente por infraestrutura de runtime: (a) decorator de sessão sobre `BaseSessionService`, (b) biblioteca de purga/backup, (c) CLI administrativa `paralax-memory`. Nenhum artefato desta spec participa do `system instruction`, de `instructions`/`prompts.py` ou de qualquer composição de prompt dos agentes — os arquivos tocados são `memory/*.py`, `pyproject.toml` e o bootstrap (`agent.py`), sem conteúdo de instrução. Portanto a onda de implementação **não** executa `draft` no Langfuse, e o `harness spec finish` não realiza promoção de prompts.

---

### 3.6. Contrato de Fronteira — Zero Alteração no CRM

| Repositório | Alteração permitida nesta spec |
| :--- | :--- |
| `paralax-ia/evo-ai-crm-community` (CRM Core, Ruby) | **Nenhuma.** |
| `paralax-ia/paralax-evo-crm` (SDK Python) | **Nenhuma.** Consome `create_session` / `get_session` / `append_event` sem saber do TTL. |
| `paralax-ia/paralax-agents-common` | Ondas 0 e 1 completas (biblioteca + CLI + entrypoint `pyproject.toml`). |
| Agentes (`vehicles`, `anero-cafe`, `duo-dermato`, `paralax-support`, `google-calendar-agent`) | Somente bootstrap do `session_service` + variável de ambiente. |
| `paralax-ia/argocd` | Overlays com env vars + CronJobs (`session-ttl-sweep`, `memory-backup-purge`). |
| Google Drive (externo, sem repo) | Pasta de artefatos por agente: `files.create`, `files.list` e `files.delete` restritos à pasta do agente, via Service Account. |

**Prova de fronteira (verificada no Cross-Repo Gate):** o diff consolidado desta spec **não pode** conter arquivos de `evo-ai-crm-community` nem de `paralax-evo-crm`; qualquer violação reprova o gate.

**Único acoplamento permitido com o CRM:** import **somente-leitura** de constante pública do `paralax-evo-crm` para compor o padrão de chave `conversa ➔ sessão`; se a constante não for pública, `SCAN` por prefixo documentado + teste de contrato por introspecção. Alterar o SDK para "extrair a constante e reutilizar" **reprova o gate** — conveniência não justifica mexer no CRM.

---

### 3.7. Generalização Declarativa no `argocd` (sem Harness de Conformidade)

**Decisão do operador:** a generalidade **não** será garantida por um sensor bloqueante adicionado ao `just verify` de cada spoke. Ela se apoia em dois fatos verificáveis:

1. **Padrão ligado no código:** `create_session_service()` devolve `TTLSessionService` por padrão — todo agente ADK existente (Onda 2) e todo agente futuro que use a factory herdam a retenção sem configuração.
2. **Declaração explícita no GitOps:** o `argocd` fixa os valores por agente, tornando a política auditável em revisão de PR em vez de implícita no código de aplicação.

#### 3.7.1. O que a Onda 0b precisa responder

| # | Pergunta | Impacto |
| :--- | :--- | :--- |
| Q1 | Existe `components/` (Kustomize Component) ou `ApplicationSet` reutilizável? | Define **um** ponto de edição vs cinco patches |
| Q2 | Os cinco agentes ADK estão declarados? Quais os nomes reais de overlay e de deployment (ex.: `customer-support-v2-vehicles`)? | Evita patch em app inexistente **e** define o `deploy/<nome>` usado em `kubectl exec ... paralax-memory` (§3.3.2) |
| Q3 | Já existe CronJob no repositório? Com qual padrão de ServiceAccount/namespace? | Reuso em `session-ttl-sweep` e `memory-backup-purge` |
| Q4 | Há `patch-env.yaml` por agente em `prod/`? | Define o arquivo de destino da declaração |

#### 3.7.2. Contrato declarativo (independente do veredito)

| Chave | Onde | Valor |
| :--- | :--- | :--- |
| `SESSION_TTL_DAYS` | overlay do agente | `"30"` |
| `SESSION_TTL_MODE` | overlay do agente | `"absolute"` |
| `ENABLE_SESSION_TTL` | overlay do agente | `"true"` |
| `MEMORY_BACKUP_FOLDER_ID` | overlay do agente | pasta de artefatos **daquele** agente |
| `MEMORY_BACKUP_RETENTION_DAYS` | componente/overlay | `"90"` |

Se Q1 = componente compartilhado: uma definição + referência nos cinco overlays. Caso contrário: cinco `patch-env.yaml` explícitos — repetição aceita, abstração prematura recusada.

#### 3.7.3. CronJobs

| Job | Agenda | Ação | Primeira semana |
| :--- | :--- | :--- | :--- |
| `session-ttl-sweep` | `0 4 * * *` | `paralax-memory sweep --agent <x>` (necessário só se o spike reprovar TTL nativo) | `--dry-run` |
| `memory-backup-purge` | `0 5 * * 0` | `paralax-memory backups purge --agent <x> --older-than 90` | — |

#### 3.7.4. Detecção de desvio (substitui o sensor)

O bootstrap de cada agente ADK emite **um** log estruturado `event=memory_retention app_name=<str> ttl_days=<n> enabled=<bool> backend=<str>`. Esse evento tem dupla função: (a) é o mecanismo de detecção de desvio; (b) é a **fonte do `app_name`** que o operador informa em `paralax-memory --agent <app_name>` (§3.3.2). A observabilidade já é declarativa no `manifest.yaml` (`cloud_environments.production.logging`); a Onda 3 adiciona uma métrica baseada em log (`memory_retention_disabled`) com alerta quando `enabled=false` ou o evento estiver ausente por 24h em um agente ADK.

**Risco aceito e explícito:** um agente que instancie o serviço de sessão fora da factory é detectado *a posteriori* (log/alerta), **não** no CI. A mitigação estrutural é a factory ser o único caminho no SDK compartilhado.

---

### 3.8. Bootstrap do Agente — `paralax-ia/customer-support-vehicles`

- **Ponto de troca:** substituir a instanciação direta de `VertexAiSessionService` / `DatabaseSessionService` no bootstrap do agente por `create_session_service(app_name="vehicles")` de `paralax.agents.common.memory.session_service` (Onda 2).
- **Variáveis de ambiente esperadas (12-Factor via §3.4):** `SESSION_TTL_DAYS` (default `30`), `SESSION_BACKEND`, `SESSION_SWEEP_INTERVAL_HOURS`, `SESSION_SWEEP_BATCH_SIZE`, `MEMORY_BACKUP_DRIVE_FOLDER_ID`.
- **Fronteira:** zero alterações em `paralax-evo-crm` ou `evo-ai-crm-community`. Registrar o `app_name` real no PR da Onda 2.

### 3.9. Bootstrap do Agente — `paralax-ia/anero-cafe-support`

- **Ponto de troca:** substituir a instanciação direta de `VertexAiSessionService` / `DatabaseSessionService` no bootstrap do agente por `create_session_service(app_name="anero_cafe")` de `paralax.agents.common.memory.session_service` (Onda 2).
- **Variáveis de ambiente esperadas (12-Factor via §3.4):** `SESSION_TTL_DAYS` (default `30`), `SESSION_BACKEND`, `SESSION_SWEEP_INTERVAL_HOURS`, `SESSION_SWEEP_BATCH_SIZE`, `MEMORY_BACKUP_DRIVE_FOLDER_ID`.
- **Fronteira:** zero alterações em `paralax-evo-crm` ou `evo-ai-crm-community`. Registrar o `app_name` real no PR da Onda 2.

### 3.10. Bootstrap do Agente — `paralax-ia/duo-dermato-support`

- **Ponto de troca:** substituir a instanciação direta de `VertexAiSessionService` / `DatabaseSessionService` no bootstrap do agente por `create_session_service(app_name="duo_dermato")` de `paralax.agents.common.memory.session_service` (Onda 2).
- **Variáveis de ambiente esperadas (12-Factor via §3.4):** `SESSION_TTL_DAYS` (default `30`), `SESSION_BACKEND`, `SESSION_SWEEP_INTERVAL_HOURS`, `SESSION_SWEEP_BATCH_SIZE`, `MEMORY_BACKUP_DRIVE_FOLDER_ID`.
- **Fronteira:** zero alterações em `paralax-evo-crm` ou `evo-ai-crm-community`. Registrar o `app_name` real no PR da Onda 2.

### 3.11. Bootstrap do Agente — `paralax-ia/paralax-support`

- **Ponto de troca:** substituir a instanciação direta de `VertexAiSessionService` / `DatabaseSessionService` no bootstrap do agente por `create_session_service(app_name="support")` de `paralax.agents.common.memory.session_service` (Onda 2).
- **Variáveis de ambiente esperadas (12-Factor via §3.4):** `SESSION_TTL_DAYS` (default `30`), `SESSION_BACKEND`, `SESSION_SWEEP_INTERVAL_HOURS`, `SESSION_SWEEP_BATCH_SIZE`, `MEMORY_BACKUP_DRIVE_FOLDER_ID`.
- **Fronteira:** zero alterações em `paralax-evo-crm` ou `evo-ai-crm-community`. Registrar o `app_name` real no PR da Onda 2.

### 3.12. Bootstrap do Agente — `paralax-ia/google-calendar-agent`

- **Ponto de troca:** substituir a instanciação direta de `VertexAiSessionService` / `DatabaseSessionService` no bootstrap do agente por `create_session_service(app_name="google_calendar")` de `paralax.agents.common.memory.session_service` (Onda 2). Se o backend atual for `InMemorySessionService`, manter a factory e registrar `no-op` no PR.
- **Variáveis de ambiente esperadas (12-Factor via §3.4):** `SESSION_TTL_DAYS` (default `30`), `SESSION_BACKEND`, `SESSION_SWEEP_INTERVAL_HOURS`, `SESSION_SWEEP_BATCH_SIZE`, `MEMORY_BACKUP_DRIVE_FOLDER_ID`.
- **Fronteira:** zero alterações em `paralax-evo-crm` ou `evo-ai-crm-community`.

## 4. Critérios de Aceitação (Gherkin)

### Cenário 1: TTL Padrão de 30 Dias em Toda Sessão Criada por Qualquer Agente
- **Dado** que um agente (`customer-support-vehicles`, `anero-cafe-support`, `duo-dermato-support`, `paralax-support` ou `google-calendar-agent`) foi inicializado com `create_session_service(app_name=...)` e nenhuma variável `SESSION_TTL_DAYS` explícita
- **Quando** uma nova sessão for criada para um contato que inicia conversa
- **Então** o estado da sessão deve conter `paralax_session_expire_at` igual a `paralax_session_created_at + 30 dias`
- **E** quando o backend suportar TTL nativo (veredito do spike da Onda 0), a expiração também deve estar declarada no recurso remoto da sessão.

### Cenário 2: TTL Configurável por Agente sem Alterar Código
- **Dado** que `SESSION_TTL_DAYS="7"` está definido apenas no deployment do `duo-dermato-support`
- **Quando** uma sessão for criada nesse agente
- **Então** a expiração deve ser de 7 dias
- **E** os demais agentes, sem a variável, devem continuar expirando em 30 dias.

### Cenário 3: Sessão Vencida é Observada como Ausente e Recuperada Sem Tocar no CRM
- **Dado** que existe uma sessão cujo `paralax_session_expire_at` já passou
- **Quando** o orquestrador de `paralax-evo-crm` executar `get_session(...)` no serviço decorado
- **Então** o decorator deve se comportar como sessão ausente, conforme o contrato do serviço interno (`None` ou `SessionNotFoundError`)
- **E** a recuperação automática da `SPEC-003` (Caso de Uso 3) deve criar uma nova sessão transparente e responder ao contato
- **E** nenhum arquivo de `paralax-evo-crm` ou `evo-ai-crm-community` deve ser modificado.

### Cenário 4: Reset da Memória de um Agente com Backup Prévio no Drive
- **Dado** que o agente `anero-cafe` possui N sessões persistidas de múltiplos contatos
- **E** que `MEMORY_BACKUP_FOLDER_ID` aponta para a pasta de artefatos do agente
- **Quando** o operador executar `paralax-memory reset --agent anero_cafe --confirm anero_cafe --operator <id>`
- **Então** o arquivo `<agent>/<UTC>-reset-memory.json.gz` deve existir na pasta, com `md5Checksum`/`size` conferidos por leitura de volta
- **E** somente após a verificação as N sessões devem ser removidas do backend
- **E** o relatório deve informar `scanned=N`, `deleted=N`, `failed=[]`, `operator=<id>`, `users_enumerated=<U>` e `backup.verified=true`
- **E** o próximo turno de qualquer contato deve criar uma sessão nova e vazia.

### Cenário 5: Purga Sem Confirmação Explícita é Recusada
- **Dado** que o operador executar `paralax-memory purge --agent anero_cafe --all` sem `--confirm`
- **Quando** a CLI validar o escopo
- **Então** nenhuma sessão deve ser removida
- **E** o processo deve sair com código `2` e mensagem explicando a confirmação exigida.

### Cenário 6: Purga Escopada Não Afeta Outros Contatos
- **Dado** que `+5511998765432` e `+5511911112222` possuem sessões no mesmo agente
- **Quando** o operador executar `paralax-memory purge --agent anero_cafe --user +5511998765432 --yes`
- **Então** apenas as sessões do primeiro contato devem ser removidas
- **E** as sessões do segundo contato devem permanecer intactas (`skipped > 0` quando aplicável).

### Cenário 7: `--dry-run` Não Remove Nada
- **Dado** que o operador executar `paralax-memory purge --agent anero_cafe --all --dry-run`
- **Quando** a CLI concluir o inventário
- **Então** o relatório deve retornar `dry_run=true` com a contagem prevista
- **E** nenhuma sessão nem chave de Redis deve ser removida.

### Cenário 8: Purga Idempotente e Falhas Reportadas sem Mascaramento
- **Dado** que a purga total de um agente já foi executada com sucesso
- **Quando** a operação for reexecutada
- **Então** `deleted` deve ser `0` e o código de saída `0`
- **E** se ao menos uma remoção falhar (ex: `429`/`503` do backend), a operação **não** deve ser abortada silenciosamente: o par `(session_id, motivo)` deve constar em `failed` e o código de saída deve ser `3`.

### Cenário 9: Mapeamento Conversa ➔ Sessão no Redis (Padrão Intocado, Higienização Opt-In)
- **Dado** que a purga foi executada **sem** `--include-redis-mapping` (padrão `false`)
- **Quando** a operação concluir
- **Então** nenhuma chave de mapeamento deve ser removida (`redis_keys_deleted=0`) e a purga **não** deve exigir conectividade com o Redis
- **E** o próximo turno daquela conversa deve criar e mapear uma sessão nova, pelo caminho de recuperação já existente da SPEC-003
- **E**, quando `--include-redis-mapping` **for** informado, o mapeamento antigo não deve existir e a ausência de conectividade com o Redis não deve interromper a purga das sessões (falha registrada no relatório).

### Cenário 10: Sessões Legadas Sem TTL Declarado Também Expiram
- **Dado** que existe uma sessão criada antes desta spec, sem `paralax_session_expire_at` no estado
- **Quando** ela completar 30 dias de criação ou o `sweep` for executado
- **Então** deve ser tratada como vencida e removida
- **E** a regra deve derivar do `create_time` do backend, sem inferência por conteúdo de mensagem.

### Cenário 11: Escape Hatch Operacional
- **Dado** que `ENABLE_SESSION_TTL="false"` foi definido em um agente para mitigar um incidente
- **Quando** o agente inicializar
- **Então** a factory deve devolver o serviço concreto sem decorator
- **E** o log de bootstrap deve registrar explicitamente que a política de retenção está desativada (nunca de forma silenciosa).

### Cenário 12: Falha de Backup Aborta o Reset (*Fail-Closed*)
- **Dado** que o Drive responde `403`/`503` ou o `md5Checksum` lido de volta não confere
- **Quando** o operador executar `paralax-memory reset --agent anero_cafe --confirm anero_cafe`
- **Então** o processo deve sair com código `5`
- **E** **nenhuma** sessão deve ser removida (`deleted=0`) nem chave de Redis higienizada
- **E** o motivo deve constar em `backup.failed` do relatório.

### Cenário 13: `reset --dry-run` Não Envia Backup Nem Remove
- **Dado** que o operador executar `paralax-memory reset --agent anero_cafe --confirm anero_cafe --dry-run`
- **Então** nenhum arquivo deve ser criado no Drive (`backup=None`)
- **E** nenhuma sessão removida (`deleted=0`, `dry_run=true`).

### Cenário 14: Inventário Cross-User Alcança Contatos Não Listados pelo Backend
- **Dado** que o backend não enumera sessões por `app_name` e o `SessionUserIndex` conhece 12 `user_id`
- **Quando** o `reset` inventariar o escopo
- **Então** os 12 usuários devem ser varridos e `users_enumerated=12`
- **E** se o Redis estiver indisponível, a operação deve abortar com exit `4` em vez de remover um subconjunto silencioso.

### Cenário 15: Escopo Restrito a Agentes ADK
- **Dado** o diff consolidado desta spec
- **Quando** o Cross-Repo Gate avaliar os arquivos alterados
- **Então** não pode existir nenhum arquivo de `evo-bot-runtime`, `paralax-evo-crm` ou `evo-ai-crm-community`
- **E** o único acoplamento admitido com o SDK do CRM é import somente-leitura de constante pública (§3.6).

### Cenário 16: Declaração ArgoCD Verificável por Kustomize
- **Dado** o overlay `prod/<agente>` de cada um dos cinco agentes ADK
- **Quando** executar `kubectl kustomize prod/<agente>`
- **Então** a saída deve conter `SESSION_TTL_DAYS` = `"30"`, `ENABLE_SESSION_TTL` = `"true"` e `MEMORY_BACKUP_FOLDER_ID` não vazio
- **E** nenhum `just verify` de spoke deve ganhar passo novo de conformidade (decisão §3.7).

### Cenário 17: Backups Herdam a Retenção (LGPD)
- **Dado** um backup criado há 95 dias com `MEMORY_BACKUP_RETENTION_DAYS=90`
- **Quando** o CronJob `memory-backup-purge` executar
- **Então** o arquivo deve ser removido do Drive e a remoção registrada
- **E** backups com menos de 90 dias devem permanecer intactos.

### Cenário 18: Detecção de Desvio por Log Estruturado
- **Dado** um agente ADK cujo bootstrap instancia o serviço de sessão fora da factory
- **Quando** o pod iniciar
- **Então** o evento `memory_retention` deve estar ausente (ou `enabled=false`) nos logs
- **E** a métrica baseada em log `memory_retention_disabled` deve acionar alerta em até 24h, sem bloquear o deploy.

### Cenário 19: `paralax-memory` Disponível na Imagem do Agente sem Dockerfile Novo
- **Dado** que a Onda 1 publicou o wheel com `[project.scripts] paralax-memory` e a Onda 2 atualizou o lock do agente
- **Quando** o operador executar `kubectl -n prod exec deploy/anero-cafe-support -- paralax-memory --version`
- **Então** o comando deve responder com a versão de `paralax-agents-common` instalada no container
- **E** nenhum `Dockerfile` do agente pode ter sido alterado no diff desta spec.

### Cenário 20: Reset Executado no Pod Herda Ambiente e Credenciais, e Escopo Vazio é Sinalizado
- **Dado** um Deployment de agente com WIF, `SESSION_BACKEND` e `MEMORY_BACKUP_FOLDER_ID` já configurados
- **Quando** o operador executar `kubectl -n prod exec -it deploy/<agente> -- paralax-memory reset --agent <app_name> --confirm <app_name> --operator <id>`
- **Então** a CLI deve operar sem nenhuma variável adicional exportada manualmente e sem Job/infra nova
- **E** se `app_name` estiver errado e o inventário retornar zero sessões, a CLI deve emitir `event=memory_reset_empty_scope app_name=<x>` com código de saída `0` acompanhado de aviso explícito — nunca silenciar o escopo vazio como se a memória tivesse sido zerada.

---

## 5. Plano de Rollout e Compatibilidade

1. **Sequência por Ondas:**
   - **Onda 0 (`paralax-agents-common`, spike):** executar `spike_session_ttl.py` contra `paralax-prod`; registrar veredito dos **oito** itens do §3.1 (a–h) no PR. Bloqueia a Onda 1.
   - **Onda 0b (`argocd`, levantamento):** responder Q1–Q4 do §3.7.1 no PR (incluindo os nomes reais de deployment usados nos comandos `kubectl exec ... paralax-memory`). Bloqueia a Onda 3 (não a Onda 1).
   - **Onda 1 (`paralax-agents-common`):** `MemoryRetentionSettings`, `TTLSessionService`, `create_session_service`, `MemoryPurger`, `MemoryBackup`, **CLI `paralax-memory` com o entrypoint declarado em `pyproject.toml`** ➔ `just verify` ➔ merge ➔ release SemVer **`minor`** (aditivo) no Artifact Registry.
   - **Onda 2 (cinco agentes):** `uv lock --upgrade-package paralax-agents-common` (instala o binário `paralax-memory` na imagem sem alterar Dockerfile) ➔ troca do bootstrap por `create_session_service(...)` ➔ `SESSION_TTL_DAYS` no `config.py` ➔ `just verify` ➔ PR por agente **com o smoke `paralax-memory status --agent <app_name>` registrado**.
   - **Onda 3 (`argocd`):** env vars por agente (§3.7.2) + `MEMORY_BACKUP_FOLDER_ID` + CronJobs `session-ttl-sweep` (`0 4 * * *`, `--dry-run` na primeira semana) e `memory-backup-purge` (`0 5 * * 0`) + métrica baseada em log `memory_retention_disabled`. **Nenhum sensor de conformidade nos spokes.**
   - **Fechamento (Gate 5):** `harness spec finish SPEC-024` promove o status para `MERGED` na capability `conversational-ai-agent`, sem promoção de prompts (`prompts: []`, §3.5).

2. **Compatibilidade e Rollback:**
   - **Retrocompatibilidade total:** nenhuma assinatura pública existente muda; `TTLSessionService` é decorator sobre `BaseSessionService`, e a factory é um ponto de entrada novo. A CLI é um *console script* adicional — não renomeia nem remove comandos existentes.
   - **Rollback em uma variável:** `ENABLE_SESSION_TTL="false"` restaura o comportamento legado sem redeploy de código. A CLI continua disponível e operacional nesse estado (a purga não depende do decorator).
   - **Rollback de dados:** nenhum dado é migrado. O `reset` é **irreversível por decisão**, mas deixa caminho de recuperação: o export `.json.gz` no Drive de artefatos do agente (verificado por `md5Checksum`) é a fonte para reconstrução manual de uma sessão específica; `--dry-run`, dupla confirmação (`--confirm <agent>`) e backup obrigatório impedem remoção acidental ou sem cópia.
   - **Alinhamento LGPD:** 30 dias é a janela padrão de retenção de memória conversacional; a purga sob demanda atende pedidos de descarte, e os **próprios backups** expiram em 90 dias (`MEMORY_BACKUP_RETENTION_DAYS`) — não se troca "memória esquecida" por "backup eterno". A pasta de artefatos é restrita ao agente e ao grupo de operadores. Traces no Langfuse (com mascaramento de PII já existente) **não** são afetados por esta spec e permanecem governados pelos seus próprios TTLs.
   - **Zero alteração de contrato no CRM:** o SDK `paralax-evo-crm` e o CRM Core `evo-ai-crm-community` permanecem intocados, o que mantém o risco de rollout restrito à camada de biblioteca e ao bootstrap dos agentes.

---

## 6. Histórico de Versões

| Versão | Data | Autor | Mudanças |
| :--- | :--- | :--- | :--- |
| `1.5.0` | 2026-12-05 | Eduardo F. Santos | **Correção de inconsistência de contrato de import (bloqueava a Onda 2):** §3.8–§3.12 referenciavam `paralax.agents.common.session.factory`, pacote/módulo que não existe em §2 (`paralax/agents/common/memory/session_service.py`) nem em §3.2/§3.3. As cinco seções passam a apontar `create_session_service()` de `paralax.agents.common.memory.session_service`, alinhando o caminho de import ao dono declarado do módulo (19 referências a `memory/` contra 5 ao outlier). Sem isso, os cinco agentes da Onda 2 importariam de caminho inexistente. Nenhuma mudança de comportamento, escopo, ondas ou cenários Gherkin. |
| `1.4.0` | 2026-12-05 | Eduardo F. Santos | **Republicação para Gate 2:** frontmatter e cabeçalho normalizados para `status: APPROVED` (submissão formal de aprovação humana, sem divergência entre metadados e corpo); `spec_version` incrementada para `1.4.0`; histórico de versões reordenado (mais recente primeiro). Conteúdo técnico (TTL no *seam* `BaseSessionService`, CLI `paralax-memory` com `reset` e backup *fail-closed*, zero alteração no CRM, ondas 0–3, 20 cenários Gherkin) inalterado em relação a `1.3.0`. |
| `1.3.0` | 2026-12-05 | Eduardo F. Santos | **CLI administrativa elevada a contrato de primeira classe (§3.3.2):** onde o código vive (`memory/cli.py` + `memory/commands/`), declaração do *console script* em `pyproject.toml` (`[project.scripts] paralax-memory`), distribuição via wheel (chega ao pod sem Dockerfile novo), modos de execução (`kubectl exec` / Job efêmero / CronJob), **receita canônica de reset da memória**, pré-requisitos de runtime, diagnóstico por exit code e aviso explícito de escopo vazio; mapa rápido de localização no topo do §3; `app_name` adicionado ao log de bootstrap (§3.7.4) e à tabela de inventário (§1.4) como chave de escopo da CLI; `O2` passa a citar `reset`; Onda 1 inclui o entrypoint e testes de superfície da CLI; Onda 2 inclui smoke manual `paralax-memory status`; Cenários 19 e 20; `prompts: []` declarado no frontmatter. |
| `1.2.0` | 2026-12-05 | Eduardo F. Santos | (a) `include_redis_mapping` passa a **`False` por padrão** com opt-in explícito `--include-redis-mapping` — a remoção da sessão no backend já basta, pois a recuperação da SPEC-003 remapeia a próxima conversa, e o default deixa de acoplar a lib ao schema de chaves Redis do CRM (Cenário 9 reescrito); (b) **delegação obrigatória do proxy** (`__getattr__` transparente, item *h* do spike da Onda 0) — proxy fechado nos cinco métodos de `BaseSessionService` quebra o `Runner`; (c) Onda 0 passa de 7 para 8 itens verificáveis. |
| `1.1.0` | 2026-12-05 | Eduardo F. Santos | (a) **Escopo restrito a agentes ADK** com inventário de aplicabilidade (§1.4) — `evo-bot-runtime` e o CRM explicitamente fora; (b) **`reset` como verbo canônico** com **backup verificado no Drive de artefatos do agente** e ordem *fail-closed* (§3.3.1, exit `5`); (c) `SessionUserIndex` como pré-requisito do inventário cross-user; (d) **remoção do sensor de conformidade** em favor de **generalização declarativa no `argocd`** + detecção por log estruturado (§3.7, Onda 0b de levantamento); (e) matriz 12-Factor ampliada (`MEMORY_BACKUP_*`, `MEMORY_PURGE_OPERATOR`); (f) cenários 12–18. |
| `1.0.0` | 2026-12-04 | Eduardo F. Santos | Versão inicial: TTL de 30 dias no *seam* `BaseSessionService`, CLI `paralax-memory` (`status`/`list`/`purge`/`sweep`), fronteira zero-CRM, ondas 0–3. |

---

> **Nota de escopo (v1.4.0):** esta spec **não** cobre memória de longo prazo/RAG, caches de conteúdo externo (SPEC-016/021/022/023) nem traces do Langfuse (SPEC-011). Cobre exclusivamente `SessionState` de sessões Google ADK, sua política de retenção e a operação administrativa de purga/backup via CLI `paralax-memory`.
>
> **Nota de submissão (Gate 2):** esta versão `1.5.0` é submetida ao Gate 2 (aprovação humana formal). A aprovação via `harness spec approve SPEC-024` atualiza `capabilities/conversational-ai-agent/capability.yaml` e libera o fan-out topológico (`harness spec plan ... --mode local`) das ondas 0 → 3 descritas no §5. `prompts: []` (§3.5) confirma que não há promoção de prompts no `harness spec finish`.
