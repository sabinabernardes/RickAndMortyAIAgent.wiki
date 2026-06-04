# Arquitetura

## Visão dos módulos

```mermaid
graph TD
    APP(":app")

    subgraph core ["core"]
        DS(":core:designsystem")
        NAV(":core:navigation")
        NET(":core:network")
        LOG(":core:logging")
        ANA(":core:analytics")
        SEC(":core:security")
        PG(":core:playground")
    end

    subgraph features ["feature"]
        HOME(":feature:home")
        DETAILS(":feature:character_details")
        CHAT(":feature:chat")
        AUTH(":feature:auth")
    end

    APP --> DS
    APP --> NAV
    APP --> NET
    APP --> LOG
    APP --> ANA
    APP --> SEC
    APP --> HOME
    APP --> DETAILS
    APP --> CHAT
    APP --> AUTH

    HOME --> DS & NET & LOG & ANA & NAV
    DETAILS --> DS & NET & LOG & ANA & NAV
    CHAT --> DS & LOG & ANA & NAV
    AUTH --> DS & SEC & LOG & ANA & NAV

    PG --> DS
```

Cada módulo `:feature:*` é uma biblioteca Android independente. O `:app` é o único que conhece todos os módulos e faz a composição via Koin e Navigation Compose.

## Camadas internas (por feature)

Cada feature segue Clean Architecture com três camadas:

```mermaid
graph LR
    subgraph presentation ["Presentation"]
        V("Screen\n(Composable)")
        VM("ViewModel\n(StateFlow)")
        US("UiState\n(sealed class)")
    end

    subgraph domain ["Domain"]
        UC("UseCase")
        REPO_I("Repository\n(interface)")
        DM("Domain Model")
    end

    subgraph data ["Data"]
        REPO_IMPL("RepositoryImpl")
        DS_I("DataSource\n(interface)")
        DS_IMPL("DataSourceImpl\n(API / SDK)")
        DM2("Data Model")
    end

    V --> VM
    VM --> US
    VM --> UC
    UC --> REPO_I
    UC --> DM
    REPO_I --> REPO_IMPL
    REPO_IMPL --> DS_I
    DS_I --> DS_IMPL
    DS_IMPL --> DM2
    DM2 --> REPO_IMPL
    REPO_IMPL --> DM
```

A camada **domain** não conhece nada de Android ou de frameworks externos — só Kotlin puro. A camada **data** implementa os contratos definidos no domain. A camada **presentation** só depende do domain via use cases.

## Injeção de dependências (Koin)

Os módulos Koin são declarados em `:app` e em cada feature com `di/`:

| Módulo Koin | Onde está | O que registra |
|-------------|-----------|----------------|
| `networkModule` | `:app` | `Retrofit` singleton, `RickAndMortyApiService` |
| `loggingModule` | `:core:logging` | `AppLogger` singleton |
| `analyticsModule` | `:core:analytics` | `AnalyticsTracker`, `PerformanceTracker` |
| `securityModule` | `:core:security` | `SecureStorage` singleton (EncryptedSharedPreferences) |
| `keysModule` | `:app` | `geminiApiKey` como named qualifier |
| `homeModule` | `:feature:home` | datasource, repository, use case, mapper, ViewModel |
| `characterDetailsModule` | `:feature:character_details` | datasources, repositories, use cases, ViewModels |
| `chatModule` | `:feature:chat` | `GenerativeModel`, datasource, repository, use cases, ViewModel |
| `authModule` | `:feature:auth` | `AuthRepository`, `LoginUseCase`, `LoginViewModel` |

## Navegação

Declarada em `MainActivity` com Navigation Compose. As rotas ficam centralizadas em `NavDestination` (`:core:navigation`):

| Destino | Rota | Parâmetro |
|---------|------|-----------|
| Login | `login` | — |
| Home | `home?query={query}` | `query: String` (opcional, default `""`) |
| Chat | `chat` | — |
| Detail | `detail/{itemId}` | `itemId: Int` |

**Fluxo:** `Login → Home` usa `popUpTo(Login) { inclusive = true }` — o botão Voltar em Home não retorna ao Login.

## Design System

Todos os tokens de UI ficam em `:core:designsystem`:

- **ColorTokens** — paleta sci-fi dark/light
- **SpacingTokens** — escala de espaçamento
- **TypographyTokens** — escala tipográfica
- **ShapeTokens** — raios de borda
- **ElevationTokens** — níveis de elevação Material 3
- **AnimationTokens** — durações e easings padronizados

Componentes reutilizáveis: `CardCharacter`, `CardCharacterSkeleton`, `SearchToolbar`, `StatusBadge`, `DialogError`, `Toolbar`.

## Rede

`NetworkClient` (`:core:network`) configura o Retrofit com:
- Base URL: `https://rickandmortyapi.com/api/`
- `GsonConverterFactory`
- `HttpLoggingInterceptor` (body)
- `ResilienceInterceptor` (retry logic)

O singleton `Retrofit` é compartilhado entre `:feature:home`, `:feature:character_details` e `:feature:chat` via Koin.