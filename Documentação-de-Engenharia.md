# Documentação de Engenharia

Este projeto mantém três camadas de documentação técnica versionadas junto com o código, dentro da pasta `.claude/` e `.gemini/rules/`. Cada camada tem um propósito diferente.

```mermaid
graph TD
    RULES["📋 Rules\n.gemini/rules/\nRegras permanentes do projeto"]
    SPECS["📄 Specs SDDs\n.claude/specs/\nO que construir e por quê"]
    ADRS["🏛 ADRs\n.claude/adrs/\nDecisões arquiteturais tomadas"]

    RULES -->|guiam| SPECS
    SPECS -->|geram| ADRS
    ADRS -->|retroalimentam| RULES
```

---

## 📋 Rules — Regras permanentes

As rules ficam em `.gemini/rules/` e definem os padrões que **todo o código deve seguir sempre**, independente da feature. São lidas por ferramentas de IA (Gemini, Claude) para garantir consistência automática nas sugestões de código.

| Arquivo | O que define |
|---------|-------------|
| `ARCHITECTURE.md` | Clean Architecture obrigatória, separação de camadas, módulos por feature |
| `TESTING.md` | JUnit 4 + MockK, padrão Given-When-Then, `runTest` para coroutines |
| `COROUTINES.md` | Nunca hardcodar dispatchers, usar `viewModelScope`, preferir `StateFlow` |
| `DESIGN_SYSTEM.md` | Apenas tokens do design system — zero valores hardcodados em features |

**Exemplo prático:** a rule `DESIGN_SYSTEM.md` impede que um dev escreva `padding(16.dp)` diretamente — o correto é `padding(SpacingTokens.spacing16)`. Isso garante que uma mudança no token propague para todo o app.

---

## 📄 Specs — O que construir

As specs ficam em `.claude/specs/` e documentam features **antes e durante** a implementação. Cada feature tem pelo menos um **SDD (Software Design Document)**, e features maiores têm também **DoR** e **DoD**.

| Tipo | Significado | Quando é criado |
|------|-------------|-----------------|
| **SDD** | Software Design Document — o quê, como e por quê implementar | Antes de começar a feature |
| **DoR** | Definition of Ready — critérios para a feature estar pronta para implementar | Junto com o SDD |
| **DoD** | Definition of Done — critérios para considerar a feature concluída | Junto com o SDD |

### Specs existentes

| Spec | Feature | Status |
|------|---------|--------|
| `chat-feature-sdd.md` | Chat com IA — Gemini API direto | Implementado |
| `agentic-chat-sdd.md` | Chat Agêntico — IA abre telas do app | Implementado |
| `episode-list-details-sdd.md` | Lista de episódios na tela de detalhes | Planejado |
| `design-system-polish-sdd.md` | Polish do design system e animações de entrada | Planejado |
| `design-system-polish-dor.md` | DoR do polish do design system | Planejado |
| `design-system-polish-dod.md` | DoD do polish do design system | Planejado |
| `ui-polish-splash-details-chat-sdd.md` | Splash Screen + Detail Redesign + Chat Polish | Planejado |

---

## 🏛 ADRs — Decisões arquiteturais

ADRs (Architecture Decision Records) documentam **decisões técnicas importantes que foram tomadas**, incluindo o contexto, as alternativas consideradas e o motivo da escolha. São imutáveis — uma decisão revista não apaga a anterior, gera um novo ADR.

```mermaid
flowchart LR
    CONTEXTO["Contexto\n(por que precisamos decidir)"]
    ALTERNATIVAS["Alternativas\n(o que consideramos)"]
    DECISAO["Decisão\n(o que escolhemos)"]
    CONSEQUENCIAS["Consequências\n(impactos e trade-offs)"]

    CONTEXTO --> ALTERNATIVAS --> DECISAO --> CONSEQUENCIAS
```

### ADRs do projeto

| ADR | Decisão | Feature |
|-----|---------|---------|
| [ADR-001](https://github.com/sabinabernardes/RickAndMorty/blob/master/.claude/adrs/ADR-001-escolha-provedor-ia.md) | Escolha do provedor de IA: ML Kit Gemini Nano (on-device) | `:feature:chat` |
| [ADR-002](https://github.com/sabinabernardes/RickAndMorty/blob/master/.claude/adrs/ADR-002-ciclo-vida-generativemodel.md) | `GenerativeModel` como `single` no Koin (não `factory`) | `:feature:chat` |
| [ADR-003](https://github.com/sabinabernardes/RickAndMorty/blob/master/.claude/adrs/ADR-003-persona-no-repository.md) | Persona do Rick concatenada no `ChatRepositoryImpl` | `:feature:chat` |
| [ADR-004](https://github.com/sabinabernardes/RickAndMorty/blob/master/.claude/adrs/ADR-004-design-chatuistate.md) | `ChatUiState` unificado com `Conversation` como estado principal | `:feature:chat` |
| [ADR-005](https://github.com/sabinabernardes/RickAndMorty/blob/master/.claude/adrs/ADR-005-sem-core-network.md) | `:feature:chat` não depende de `:core:network` | `:feature:chat` |
| [ADR-006](https://github.com/sabinabernardes/RickAndMorty/blob/master/.claude/adrs/ADR-006-pivot-gemini-api-direto.md) | **Pivot:** substituição do ML Kit pelo Gemini API direto com `BuildConfig` | `:feature:chat` |
| [ADR-007](https://github.com/sabinabernardes/RickAndMorty/blob/master/.claude/adrs/ADR-007-episodes-inside-character-details-module.md) | Episódios dentro de `:feature:character_details`, sem novo módulo | `:feature:character_details` |
| [ADR-008](https://github.com/sabinabernardes/RickAndMorty/blob/master/.claude/adrs/ADR-008-multi-id-episode-request.md) | Busca de múltiplos episódios em uma única request com IDs concatenados | `:feature:character_details` |
| [ADR-009](https://github.com/sabinabernardes/RickAndMorty/blob/master/.claude/adrs/ADR-009-incremental-loading-episodes.md) | Carregamento incremental: personagem primeiro, episódios depois | `:feature:character_details` |
| [ADR-010](https://github.com/sabinabernardes/RickAndMorty/blob/master/.claude/adrs/ADR-010-api-single-object-vs-array.md) | Tratamento do quirk da API: resposta como objeto único ou array | `:feature:character_details` |

### ADR em destaque: ADR-006 — O pivot do ML Kit para Gemini API

O ADR-006 é o mais relevante para entender a arquitetura atual do chat. O plano original usava **Gemini Nano on-device** (ML Kit) — sem internet, processamento local no dispositivo. Após testes no Samsung Galaxy Z Flip 6, o AICore não era suportado pelo aparelho.

A decisão foi pivotar para **Gemini 2.5 Flash via API direta**, com a chave armazenada em `local.properties` e injetada via `BuildConfig` — mais simples, compatível com qualquer dispositivo Android com internet, e sem custo de latência de download de modelo.