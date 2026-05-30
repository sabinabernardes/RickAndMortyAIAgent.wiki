# Arquitetura

## Visão dos módulos

```mermaid
graph TD
    APP(":app")

    subgraph core ["core"]
        DS(":core:designsystem")
        NAV(":core:navigation")
        NET(":core:network")
        PG(":core:playground")
    end

    subgraph features ["feature"]
        HOME(":feature:home")
        DETAILS(":feature:character_details")
        CHAT(":feature:chat")
    end

    APP --> DS
    APP --> NAV
    APP --> NET
    APP --> HOME
    APP --> DETAILS
    APP --> CHAT

    HOME --> DS
    HOME --> NET
    DETAILS --> DS
    DETAILS --> NET
    CHAT --> DS
    CHAT --> NET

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
| `homeModule` | `:app` | datasource, repository, use case, mapper, ViewModel do Home |
| `keysModule` | `:app` | `geminiApiKey` como named qualifier |
| `characterDetailsModule` | `:feature:character_details` | datasources, repositories, use cases, ViewModels de detalhes |
| `chatModule` | `:feature:chat` | `GenerativeModel`, `CharacterSearchApiService`, datasource, repository, use cases, ViewModel do chat |

## Navegação

Declarada em `MainActivity` com Navigation Compose. As rotas ficam centralizadas em `NavDestination` (`:core:navigation`):

| Destino | Rota | Parâmetro |
|---------|------|-----------|
| Home | `home?query={query}` | `query: String` (opcional, default `""`) |
| Chat | `chat` | — |
| Detail | `detail/{itemId}` | `itemId: Int` |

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