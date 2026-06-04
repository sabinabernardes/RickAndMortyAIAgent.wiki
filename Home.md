# Rick and Morty AI — Wiki

App Android fan-made do universo de Rick and Morty com chat de IA agêntico integrado ao Gemini.

## Páginas

- [Setup do Projeto](Setup-do-Projeto) — como rodar, variáveis de ambiente e dependências
- [Arquitetura](Arquitetura) — módulos, camadas e decisões de design
- [Feature: Chat Agêntico](Feature-Chat-Agêntico) — como a IA navega o app com Gemini Function Calling
- [Feature: Auth Simulada](Feature-Auth-Simulada) — autenticação local para estudo: Clean Architecture, JWT mock, validação no use case

**Mobile System Design:**
- [Mobile System Design](Mobile-System-Design) — visão de sistema end-to-end, índice de features e modelagem
- [Feature: Home](Feature-Home) — Paging 3, debounce de busca, grid, ChatPortalBar
- [Feature: Character Details](Feature-Character-Details) — batch de episódios, estados aninhados
- [Modelagem de API](Modelagem-de-API) — contratos de endpoint, request/response, Gemini SDK
- [Modelagem de Dados](Modelagem-de-Dados) — fluxo DTO → Domain → UiModel, mappers

**Módulos core:**
- [Core: Design System](Core-Design-System) — tokens, componentes, animações e tema
- [Core: Navigation](Core-Navigation) — rotas centralizadas e fluxo de navegação
- [Core: Network](Core-Network) — cliente HTTP, retry com backoff e tratamento de erros
- [Core: Observabilidade](Core-Observabilidade) — logging, analytics e performance tracking — todos os eventos por feature
- [Core: Security](Core-Security) — EncryptedSharedPreferences, Android Keystore, interface SecureStorage

**Qualidade:**
- [Testes de UI](Testes-de-UI) — Robolectric, Roborazzi, cobertura por módulo e goldens

**Engenharia:**
- [Documentação de Engenharia](Documentação-de-Engenharia) — rules, specs (SDDs) e ADRs
- [Testes de UI](Testes-de-UI) — Robolectric, createComposeRule e cobertura por módulo
- [Acessibilidade WCAG 2.1 AA](Acessibilidade-WCAG-2.1-AA) — TalkBack, contraste, semântica e live regions
- [CI/CD com Quality Gates](CI-CD-Quality-Gates) — Detekt, coverage gate, jobs paralelos e auto-merge
- [Screenshot Testing com Roborazzi](Screenshot-Testing-Roborazzi) — goldens, record vs verify, dark mode, troubleshooting
- [Análise de Complexidade Ciclomática](Analise-de-Complexidade-Ciclomatica) — como ler o complexityReport, thresholds, outliers do projeto e estratégias de refatoração

## Visão Geral

O app tem quatro telas principais:

| Tela | Módulo | Descrição |
|------|--------|-----------|
| Login | `:feature:auth` | Autenticação simulada — estudo de segurança Android |
| Home | `:feature:home` | Grid de personagens com busca e paginação |
| Detalhes | `:feature:character_details` | Perfil completo + lista de episódios |
| Chat | `:feature:chat` | Chat com Rick AI — responde e abre telas do app |

O app suporta tema claro e escuro, seguindo automaticamente a configuração do sistema.

| | Dark | Light |
|---|:---:|:---:|
| **Home** | <img src="assets/home_grid.png" width="220"> | <img src="assets/home_light.png" width="220"> |
| **Detalhes** | <img src="assets/detail_dark.png" width="220"> | <img src="assets/detail_light.png" width="220"> |
| **Chat** | <img src="assets/chat_empty.png" width="220"> | <img src="assets/chat_light.png" width="220"> |

## Stack

- **Linguagem:** Kotlin
- **UI:** Jetpack Compose + Material 3
- **DI:** Koin
- **Navegação:** Navigation Compose
- **Rede:** Retrofit + OkHttp
- **IA:** Gemini 2.5 Flash (Google AI SDK `0.9.0`)
- **Paginação:** Paging 3
- **Imagens:** Coil
- **Testes:** JUnit 4 + MockK + Turbine + Coroutines Test + Roborazzi (screenshot)