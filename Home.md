# Rick and Morty AI — Wiki

App Android fan-made do universo de Rick and Morty com chat de IA agêntico integrado ao Gemini.

## Páginas

- [Setup do Projeto](Setup-do-Projeto) — como rodar, variáveis de ambiente e dependências
- [Arquitetura](Arquitetura) — módulos, camadas e decisões de design
- [Feature: Chat Agêntico](Feature-Chat-Agêntico) — como a IA navega o app com Gemini Function Calling

**Módulos core:**
- [Core: Design System](Core-Design-System) — tokens, componentes, animações e tema
- [Core: Navigation](Core-Navigation) — rotas centralizadas e fluxo de navegação
- [Core: Network](Core-Network) — cliente HTTP, retry com backoff e tratamento de erros

**Engenharia:**
- [Documentação de Engenharia](Documentação-de-Engenharia) — rules, specs (SDDs) e ADRs

## Visão Geral

O app tem três telas principais:

| Tela | Módulo | Descrição |
|------|--------|-----------|
| Home | `:feature:home` | Grid de personagens com busca e paginação |
| Detalhes | `:feature:character_details` | Perfil completo + lista de episódios |
| Chat | `:feature:chat` | Chat com Rick AI — responde e abre telas do app |

O app suporta tema claro e escuro, seguindo automaticamente a configuração do sistema.

| | Dark | Light |
|---|:---:|:---:|
| **Home** | ![Home dark](assets/home_grid.png) | ![Home light](assets/home_light.png) |
| **Detalhes** | — | ![Detalhes light](assets/detail_light.png) |
| **Chat** | ![Chat dark](assets/chat_empty.png) | ![Chat light](assets/chat_light.png) |

## Stack

- **Linguagem:** Kotlin
- **UI:** Jetpack Compose + Material 3
- **DI:** Koin
- **Navegação:** Navigation Compose
- **Rede:** Retrofit + OkHttp
- **IA:** Gemini 2.5 Flash (Google AI SDK `0.9.0`)
- **Paginação:** Paging 3
- **Imagens:** Coil
- **Testes:** JUnit 4 + MockK + Turbine + Coroutines Test