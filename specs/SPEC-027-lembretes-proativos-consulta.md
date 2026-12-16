---
spec_id: SPEC-027
title: "Lembretes Proativos de Consulta com Confirmação Interativa (Piloto paralax-support)"
product:
  - paralax-support
  - paralax-platform
capability: appointment-scheduling
scope: product-specific
bounded_context: "Appointment Scheduling & Calendar (Supporting Subdomain)"
origin_module: paralax-support
target_repositories:
  - repo: paralax-ia/google-calendar-agent
    wave: 1
    role: a2a-agent
  - repo: paralax-ia/paralax-evo-crm
    wave: 1
    role: sdk
  - repo: paralax-ia/evo-ai-crm-community
    wave: 1
    role: crm-backend
  - repo: paralax-ia/paralax-support
    wave: 2
    role: ai-agent
  - repo: paralax-ia/argocd
    wave: 3
    role: gitops
prompts: []
status: COMPLETED
---

# SPEC-027: Lembretes Proativos de Consulta com Confirmação Interativa (Piloto paralax-support)

> **Product:** [`paralax-support`](../products/paralax-support.yaml) | [`paralax-platform`](../products/paralax-platform.yaml)
> **Business Capability:** [`appointment-scheduling`](../capabilities/appointment-scheduling/capability.yaml)
> **Scope:** Product-Specific (piloto em `paralax-support`; generalização para os demais agentes com agenda em spec subsequente)
> **Bounded Context:** Appointment Scheduling & Calendar (Supporting Subdomain)

## 1. Contexto e Motivação

A agenda de consultas vive no Google Workspace, acessada via `google-calendar-agent` (`calendarList.list()`
+ `events.list()` por calendário e por dia, sob Domain-Wide Delegation). O passo de **criação** do evento
funciona: `create_appointment`, `cancel_appointment` e `reschedule_appointment` já operam. O passo
**posterior** não existe — criado o evento, ninguém avisa o paciente. O único caminho de comunicação
ativa disponível hoje é `notify_phone` (`paralax-evo-crm`), que dispara texto puro para um número avulso,
inadequado para lembrete de consulta porque não fecha o ciclo.

Em clínicas médicas o **no-show** é o custo operacional dominante da agenda ociosa, e o lembrete é uma
expectativa já estabelecida do paciente: não é abordagem nova a ser ensinada, é nudge que casa com
comportamento existente. O ganho maior, porém, vem da **confirmação de volta**, não do aviso: lembrete
apenas informativo reduz no-show parcialmente; lembrete com Confirmar / Reagendar / Cancelar devolve a
decisão ao paciente e libera a agenda com antecedência quando ele desiste.

O piloto acontece no `paralax-support` porque ele já tem a infraestrutura A2A do calendário montada
(`RemoteA2aAgent` do `paralax_calendar_agent` em `support/agent.py`), o `CRM_URL`/`CRM_TOKEN` já
injetados e o padrão declarativo de envs no `argocd`. A motivação por no-show se materializa na
generalização para os agentes de clínica; aqui o objetivo é fechar o ciclo técnico de ponta a ponta.

### Abordagens Consideradas
1. **Abordagem 1 (escolhida):** Kubernetes `CronJob` reutilizável no `argocd`
   (`base/appointment-reminder-cronjob/`, `schedule: "*/5 * * * *"`, `concurrencyPolicy: Forbid`)
   como relógio declarativo, disparando o endpoint de tick do agente (`POST /reminders/tick`) —
   reutilizável por qualquer agente futuro (`duo-dermato-support`, `customer-support-vehicles`, etc.)
   via overlay Kustomize, sem alterar o `evo-bot-runtime`. O `paralax-support` usa o sub-agente de
   calendário (A2A já existente) para listar as consultas na janela e o SDK `paralax-evo-crm` para
   despachar a mensagem interativa.
2. **Abordagem 2 (descartada):** Watch/push do Google Calendar (`events.watch`). Descartada por exigir
   canal HTTPS registrado, renovação de canais e novo contrato com o Google — custo desproporcional à
   cadência pretendida (lembrete é agregado, não instantâneo).
3. **Abordagem 3 (descartada):** Manter book de consultas em Redis no runtime, como segunda fonte de
   verdade. Descartada por duplicar estado de agenda — viola o `upstream_authoritative` da capability.

### Objetivos e Não-Objetivos
- **Objetivos:**
  - Descobrir consultas em janela temporal futura (`list_upcoming_appointments`) sem exagerar chamadas.
  - Disparar lembrete em janelas configuráveis, por padrão T-24h e T-2h.
  - Oferecer **botões interativos** (Confirmar / Reagendar / Cancelar) e reagir ao clique.
  - Ser **idempotente**: uma mesma consulta não recebe o mesmo lembrete duas vezes.
  - Ser **12-Factor**: janelas e flags via env do `argocd`, sem configuração versionada no código.
- **Não-Objetivos:**
  - Generalização para `duo-dermato-support`, `customer-support-vehicles` e demais agentes (spec seguinte).
  - Lembretes por e-mail, SMS ou push nativo.
  - Reengajamento de consulta já realizada ou já cancelada.

## 2. Escopo e Repositórios Afetados

> **Pré-requisito de Governança (PR separado, fora do escopo de implementação):**
> `capabilities/appointment-scheduling/capability.yaml` está hoje com `scope: product-specific`,
> `supported_products: [duo-dermato-support]`, `specs: []`, `runtime_contracts` poluídos com classes
> de CI/CD (`AstSensor`, `CICDValidator`, `Violation`, `RoutingResult`, `Diagnostic`, `Comparison`) e
> `downstream_consumers` só com `duo-dermato-support`. Antes do Gate 2 desta spec é necessário PR de
> saneamento que: (a) limpe `runtime_contracts`; (b) promova `scope` para `platform`; (c) inclua
> `paralax-support` em `supported_products` e `downstream_consumers`; (d) declare
> `appointment-scheduling` em `products/paralax-support.yaml`. Esse PR não se mistura com a
> implementação da SPEC-027.

### `paralax-ia/google-calendar-agent` (Onda 1)
- [ ] [Onda 1] Adicionar a tool `list_upcoming_appointments(within_hours: int, calendar_id: str | None = None) -> list[dict]`
      em `google_calendar/tools.py`, varrendo as agendas autorizadas (`list_doctors()`) com
      `events.list(timeMin=now, timeMax=now + within_hours, singleEvents=True, orderBy='startTime')`.
      Hoje a única leitura disponível é `list_appointments(calendar_id, date)`, que exige calendário
      **e** data específicos — não há varredura de janela temporal multi-agenda.
- [ ] [Onda 1] Retornar por evento: `event_id`, `calendar_id`, `summary`, `start`, `end`, `attendees`
      e `description` (o parse de paciente/contato já está embutido no `description` gravado por
      `create_appointment`).
- [ ] [Onda 1] Registrar a tool no `root_agent` e cobrir com teste unitário (`Business Rule:`),
      incluindo agenda sem eventos e falha parcial (uma agenda inacessível não derruba a varredura).
- [ ] [Onda 1] Novo campo `CALENDAR_UPCOMING_MAX_CALENDARS` em `google_calendar/config.py`
      (default conservador) para limitar o fan-out por agenda.

### `paralax-ia/paralax-evo-crm` (Onda 1)
- [x] [Onda 1] Adicionar `send_interactive_message(context_id, text, items, sender_id, sender_type='AgentBot')`
      em `paralax/evo/crm/client.py`, enviando `content_type: "input_select"` e
      `content_attributes: {"items": [{"title", "value"}]}` no payload de
      `POST /api/v1/conversations/{context_id}/messages`.
- [x] [Onda 1] Expor `ChatButton(title, value)` em `paralax/evo/crm/models.py` e validar localmente o
      limite de 3 itens (acima disso o provider converte para lista).
- [x] [Onda 1] Centralizar no SDK (`paralax/evo/crm/client.py`): `get_contact_conversations(contact_id, status='all')`
      (`GET /api/v1/conversations` com `Accept: application/json`), `get_active_conversation_by_phone(phone_number)`
      e `send_interactive_with_fallback(...)`.
- [x] [Onda 1] Generalizar em `paralax/evo/crm/reminders.py`: `ReminderScheduler`, `parse_reminder_selection`,
      `before_agent_reminder_callback` e `create_reminders_router(config, crm_client)` reutilizáveis por qualquer agente.
- [x] [Onda 1] Testes unitários (`Business Rule:`) completos; `send_message` existente permanece inalterado.

### `paralax-ia/evo-ai-crm-community` (Onda 1)
- [ ] [Onda 1] Confirmar que `MessagesController#create` + `Messages::MessageBuilder` aceitam
      `content_type: "input_select"` e `content_attributes.items` de origem API (o builder já lê
      `content_attributes[:items]` e `evolution_go_service.rb::send_interactive_message` já roteia
      `input_select`; verificar a allowlist de `permitted_params`). Se não aceitar, incluir na allowlist.
- [ ] [Onda 1] Confirmar o retorno do clique: `Integrations::BotProcessorService` devolve
      `message.content_attributes['submitted_values'].first['value']` em `message.updated`.

### `paralax-ia/paralax-support` (Onda 2)
- [ ] [Onda 2] `support/reminders.py`: `ReminderScheduler` que lista as consultas via sub-agente de
      calendário (`list_upcoming_appointments`, A2A já configurado em `support/agent.py`), casa cada
      consulta com as janelas e deduplica por Redis.
- [ ] [Onda 2] Tool `send_appointment_reminder(...)`: resolve o contato no CRM, obtém a conversa ativa
      e despacha via `send_interactive_message` com os três botões.
- [ ] [Onda 2] Handler determinístico do clique (`before_agent_callback` no `root_agent` +
      `parse_reminder_selection(text)`) reconhecendo os tokens `appt_confirm:<event_id>`,
      `appt_reschedule:<event_id>` e `appt_cancel:<event_id>` **sem** passar pelo LLM.
- [ ] [Onda 2] `appt_confirm` registra nota interna (`record_internal_note`) na conversa;
      `appt_cancel` delega a `cancel_appointment` do calendário; `appt_reschedule` encadeia o fluxo
      existente de agendamento (`check_availability` ➔ `reschedule_appointment`).
- [ ] [Onda 2] Novos campos em `support/config.py` (`Config`): `ENABLE_APPOINTMENT_REMINDERS`
      (default `false`), `REMINDER_WINDOWS_HOURS` (default `24,2`), `REMINDER_DEDUPE_TTL_HOURS`
      (default `48`), `REMINDER_TICK_TOLERANCE_MINUTES` (default `10`).
- [ ] [Onda 2] Testes unitários (`Business Rule:`) para: duas janelas, dedupe, clique em cada botão e
      fallback de texto quando a interação falhar.

### `paralax-ia/argocd` (Onda 3)
- [ ] [Onda 3] Criar base Kustomize reutilizável `base/appointment-reminder-cronjob/` (`cronjob.yaml` +
      `kustomization.yaml`) com `schedule: "*/5 * * * *"`, `concurrencyPolicy: Forbid` e envio de
      `POST $(AGENT_REMINDER_URL)` para qualquer agente que adote lembretes proativos.
- [ ] [Onda 3] Em `base/paralax-support/deployment.yaml`: `ENABLE_APPOINTMENT_REMINDERS`,
      `REMINDER_WINDOWS_HOURS: "24,2"`, `REMINDER_DEDUPE_TTL_HOURS: "48"`.
- [ ] [Onda 3] Em `prod/paralax-support/patch-env.yaml`: override dos valores acima, no mesmo padrão
      de `ENABLE_AUDIO_SUPPORT` / `AUDIO_MODEL`.
- [ ] [Onda 3] Em `prod/paralax-support/kustomization.yaml`: incluir `../../base/appointment-reminder-cronjob`
      com patch de nome e `AGENT_REMINDER_URL=http://paralax-support:8080/reminders/tick`, e limpar a
      duplicidade atual de entradas em `images` (`latest` e `v0.4.5`).

## 3. Contratos de Interface

### `paralax-ia/google-calendar-agent`
- **`list_upcoming_appointments(within_hours: int, calendar_id: str | None = None) -> list[dict]`**
  ```json
  [{
    "event_id": "abc123",
    "calendar_id": "medico@clinica.com",
    "summary": "Consulta - Maria Silva",
    "start": "2026-11-02T14:00:00-03:00",
    "end": "2026-11-02T14:30:00-03:00",
    "attendees": ["maria@exemplo.com"],
    "description": "Paciente: Maria Silva\nContato: +5561999999999"
  }]
  ```
  - Regras: `within_hours` deve ser `> 0` e `<= 168` (7 dias); a varredura respeita
    `CALENDAR_DOMAIN_FILTER` e `CALENDAR_LIST_CACHE_TTL_SECONDS` já existentes; falha em uma agenda é
    logada e ignorada.

### `paralax-ia/paralax-evo-crm`
- **`send_interactive_message(context_id, text, items: list[ChatButton], sender_id, sender_type="AgentBot") -> None`**
  - Payload:
    ```json
    {
      "content": "Olá Maria, sua consulta é amanhã às 14h. Confirma?",
      "content_type": "input_select",
      "message_type": "outgoing",
      "sender_type": "AgentBot",
      "sender_id": 42,
      "content_attributes": {
        "items": [
          {"title": "Confirmar", "value": "appt_confirm:abc123"},
          {"title": "Reagendar", "value": "appt_reschedule:abc123"},
          {"title": "Cancelar",  "value": "appt_cancel:abc123"}
        ]
      }
    }
    ```
  - Limite: `len(items) <= 3` para botões; `> 3` vira lista no provider (comportamento já existente
    no CRM). `displayText` é truncado em 20 caracteres pelo provider — rótulos devem ser curtos.

### `paralax-ia/paralax-support`
- **Tokens dos botões:** `appt_confirm:<event_id>`, `appt_reschedule:<event_id>`, `appt_cancel:<event_id>`.
- **Idempotência:** chave Redis `reminder:sent:{event_id}:{window_hours}`, TTL `REMINDER_DEDUPE_TTL_HOURS`.
- **Janela:** a consulta dispara quando `start - now` está em `[window - tolerance, window + tolerance]`,
  com `tolerance = REMINDER_TICK_TOLERANCE_MINUTES`.
- **Contrato de retorno do clique:** `content_attributes['submitted_values'][0]['value']` chega ao
  agente como texto da mensagem e é interceptado pelo `before_agent_callback`.

### 3.1. Viabilidade Técnica e Compatibilidade de SDKs / APIs Externas
- **Dependências Externas / SDKs:** nenhuma nova no agente; `google-api-python-client` já em uso via
  `build_calendar_service()`; `paralax-evo-crm >= 0.2.28` (com `send_interactive_message`).
- **Protocolo e Modo de Execução:** polling (sem watch/push), A2A síncrono HTTP para o calendário e
  para o endpoint do `paralax-support`.
- **Limitações Conhecidas e Paridade de Recursos:**
  - [x] `events.list` suporta `timeMin`/`timeMax` por calendário; **não** existe API que agregue
        múltiplos calendários em uma chamada — a agregação é feita no nosso loop.
  - [x] Quotas do Google Calendar podem limitar o fan-out; mitigado por
        `CALENDAR_UPCOMING_MAX_CALENDARS` e pelo cache já existente da lista de médicos.
  - [x] Botões WhatsApp: `evolution_go_service.rb::send_interactive_message` aceita `<= 3` itens
        (botões); acima disso vira lista; `displayText` truncado em 20 caracteres.
  - [x] O retorno do clique chega como `message.updated` com `submitted_values`, não como mensagem nova.
- **Estratégia de Spike (Onda 0):** não se aplica — todas as APIs usadas já estão em produção em algum
  ponto do ecossistema.
- **Plano de Fallback Arquitetural:** se o envio interativo falhar, cair para `send_message` com texto
  puro + instrução de responder "SIM", "REAGENDAR" ou "CANCELAR". Se o `paralax-support` estiver fora
  do ar, o `evo-bot-runtime` apenas loga e tenta no próximo tick (sem dead-letter).

### 3.5. Governança de Prompts (SPEC-PROMPT-01)
`prompts: []` — **justificativa:** a mensagem de lembrete é texto determinístico gerado por template e
o clique do botão é tratado por handler determinístico (`before_agent_callback` +
`parse_reminder_selection`) antes de qualquer chamada ao LLM. Nenhum prompt de sistema é criado ou
alterado nesta spec.

## 4. Critérios de Aceitação (Gherkin)

- **Cenário 1: Lembrete na janela de 24h**
  - **Dado** uma consulta agendada para daqui a 24 horas (± tolerância) e `ENABLE_APPOINTMENT_REMINDERS=true`
  - **Quando** o ticker do `evo-bot-runtime` invocar a varredura
  - **Então** o paciente deve receber uma mensagem com os botões Confirmar, Reagendar e Cancelar.

- **Cenário 2: Lembrete na janela de 2h**
  - **Dado** a mesma consulta com o lembrete de 24h já enviado
  - **Quando** faltarem 2 horas (± tolerância)
  - **Então** um novo lembrete deve ser enviado na janela de 2h, distinto do de 24h.

- **Cenário 3: Idempotência**
  - **Dado** que o lembrete da janela de 24h já foi enviado para o `event_id`
  - **Quando** o ticker rodar novamente dentro da mesma janela
  - **Então** nenhuma nova mensagem deve ser enviada ao paciente.

- **Cenário 4: Confirmação pelo botão**
  - **Dado** um lembrete enviado com os três botões
  - **Quando** o paciente clicar em "Confirmar"
  - **Então** o sistema deve registrar nota interna de confirmação na conversa do CRM e responder ao paciente.

- **Cenário 5: Cancelamento pelo botão**
  - **Dado** um lembrete enviado
  - **Quando** o paciente clicar em "Cancelar"
  - **Então** o evento deve ser cancelado na agenda do médico via `cancel_appointment` e a nota interna
    deve registrar o cancelamento.

- **Cenário 6: Reagendamento pelo botão**
  - **Dado** um lembrete enviado
  - **Quando** o paciente clicar em "Reagendar"
  - **Então** o sistema deve iniciar o fluxo de disponibilidade (`check_availability`) e, escolhido o
    novo horário, chamar `reschedule_appointment`.

- **Cenário 7: Lembrete desativado**
  - **Dado** `ENABLE_APPOINTMENT_REMINDERS=false`
  - **Quando** o ticker rodar
  - **Então** nenhuma mensagem deve ser enviada e nenhuma consulta ao CRM deve ocorrer.

- **Cenário 8: Falha no envio interativo**
  - **Dado** que o envio com botões falha no provider
  - **Quando** o lembrete for despachado
  - **Então** o sistema deve cair para texto puro com instrução de resposta textual, sem abortar a varredura.

## 5. Plano de Rollout e Compatibilidade
- **Onda 1:** `google-calendar-agent` (release SemVer minor com a nova tool), `paralax-evo-crm`
  (`0.2.28`) e `evo-ai-crm-community` (ajuste de allowlist, se necessário).
- **Onda 2:** `paralax-support` e `evo-bot-runtime` consumindo as novas versões.
- **Onda 3:** `argocd` com envs em base + override em prod e bump de tag; feature flag
  `ENABLE_APPOINTMENT_REMINDERS=false` como default para deploy seguro, ligada manualmente em prod.
- **Compatibilidade:** todas as mudanças são aditivas. `send_message` e `list_appointments` permanecem
  inalterados. Rollback = desligar `ENABLE_APPOINTMENT_REMINDERS`.
