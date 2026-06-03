# Mobile System Design

Seção de especificação técnica do projeto — cobre módulos, features, modelagem de API e dados. Complementa as páginas individuais de core e features com uma visão de sistema end-to-end.

---

## Índice

### Features
- [Feature: Home](Feature-Home) — Paging 3, debounce de busca, grid, ChatPortalBar
- [Feature: Character Details](Feature-Character-Details) — batch de episódios, estados aninhados, sequence diagram
- [Feature: Chat Agêntico](Feature-Chat-Agêntico) — streaming de LLM, Function Calling, navegação via IA

### Modelagem
- [Modelagem de API](Modelagem-de-API) — endpoints, contratos request/response, NetworkResult, Gemini SDK
- [Modelagem de Dados](Modelagem-de-Dados) — fluxo DTO → Domain → UiModel, mappers, invariantes por camada

### Infraestrutura (páginas existentes)
- [Arquitetura](Arquitetura) — Clean Architecture, camadas, DI, fluxo de dados
- [Core: Network](Core-Network) — cliente HTTP, retry com backoff, NetworkResult
- [Core: Navigation](Core-Navigation) — rotas centralizadas, NavDestination sealed class
- [Core: Design System](Core-Design-System) — tokens, componentes atômicos, tema
- [Core: Observabilidade](Core-Observabilidade) — logging, analytics, performance tracking

---

## Visão de sistema

```
┌─────────────────────────────────────────────────────────────┐
│                        :app                                 │
│  NavHost · Koin Setup · MainActivity                        │
└──────────┬──────────────┬──────────────┬────────────────────┘
           │              │              │
    ┌──────▼──────┐ ┌─────▼──────┐ ┌────▼───────────────┐
    │:feature:home│ │:feature:   │ │:feature:chat        │
    │             │ │character_  │ │                     │
    │ Paging 3    │ │details     │ │ Gemini SDK          │
    │ Debounce    │ │            │ │ Function Calling    │
    │ Grid 2 cols │ │ Batch fetch│ │ Streaming tokens    │
    └──────┬──────┘ └─────┬──────┘ └────┬────────────────┘
           │              │              │
    ┌──────▼──────────────▼──────────────▼────────────────┐
    │                   :core:*                            │
    │  network · navigation · designsystem                 │
    │  logging · analytics · playground                    │
    └──────────────────────────────────────────────────────┘
```

## Fluxo de dados (resumo)

```
User Action
    │
    ▼
Composable  ──onEvent()──►  ViewModel
                                │
                          UseCase (se existir)
                                │
                        RepositoryImpl
                                │
                        ApiService / SDK
                                │
                        DTO → Domain → UiModel
                                │
                        StateFlow<UiState>
                                │
                        collectAsState()
                                │
                            UI renderiza
```

O estado flui em uma única direção. Efeitos colaterais (navegação, analytics) saem por `SharedFlow` separado do estado principal.

---

## Decisões de sistema documentadas

Cada decisão relevante tem um ADR em `.claude/adrs/`. Ver [Documentação de Engenharia](Documentação-de-Engenharia) para o índice completo.

| Área | ADRs relacionados |
|------|------------------|
| Chat / IA | ADR-001, ADR-002, ADR-003, ADR-004, ADR-005, ADR-006 |
| Character Details | ADR-007, ADR-008, ADR-009, ADR-010 |
| Observabilidade | ADR-011, ADR-012, ADR-013, ADR-014, ADR-015, ADR-016 |
| Home | ADR-017, ADR-018 |
| CI/CD | ADR-019 |
