# Arquitetura

## Visão dos módulos

```
:app
├── :core:designsystem       ← tokens, componentes, tema
├── :core:navigation         ← NavDestination
├── :core:network            ← Retrofit singleton, OkHttp
├── :core:playground         ← preview isolado do design system
├── :feature:home            ← lista de personagens
├── :feature:character_details ← detalhes + episódios
└── :feature:chat            ← chat agêntico com Gemini
```

Cada módulo `:feature:*` é uma biblioteca Android independente. O `:app` é o único que conhece todos os módulos e faz a composição via Koin e Navigation Compose.

## Camadas internas (por feature)

Cada feature segue Clean Architecture com três camadas:

```
data/
  datasource/     ← acesso à fonte de dados (API, SDK)
  mapper/         ← converte data model → domain model
  model/          ← data classes de rede/SDK
  remote/         ← interfaces Retrofit (ApiService)
  repository/     ← implementação do contrato de domínio

domain/
  model/          ← entidades puras do negócio
  repository/     ← interface (contrato)
  usecase/        ← lógica de negócio (um caso de uso por classe)

presentation/
  mapper/         ← converte domain model → UI model
  model/          ← data classes para a UI
  state/          ← sealed class de estado da tela
  view/           ← Composables (Screen)
  viewmodel/      ← ViewModel com StateFlow/SharedFlow
```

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