# Feature: Home

Tela principal do app: grid de personagens com busca em tempo real, paginação remota e acesso ao chat.

**Módulo:** `:feature:home`

---

## Estrutura da tela

```
┌──────────────────────────────────────────────────────────────────┐
│  SearchToolbar                                                    │
│  [modo título]  Rick & Morty              🔍                     │
│  [modo busca]   ← [Digite o nome...                ]             │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌───────────────┐  ┌───────────────┐                           │
│  │  [Imagem]     │  │  [Imagem]     │   ← LazyVerticalGrid      │
│  │  Nome         │  │  Nome         │     2 colunas             │
│  │  ● Alive      │  │  ● Dead       │     fillMaxWidth por cell  │
│  │  Localização  │  │  Localização  │                           │
│  └───────────────┘  └───────────────┘                           │
│  ...                                                             │
│                                                                  │
├──────────────────────────────────────────────────────────────────┤
│                       [ ◎ ]  ChatPortalBar (FAB portal)         │
└──────────────────────────────────────────────────────────────────┘
```

---

## Máquina de estados

```
             ┌────────────┐
  app init ──►   Loading  │◄──── nova query (debounce)
             └─────┬──────┘
                   │
         ┌─────────┴──────────┐
         │                    │
         ▼                    ▼
  ┌────────────┐      ┌────────────┐
  │  Success   │      │   Error    │──► retry ──► Loading
  │ (PagingData│      │            │
  │  como Flow)│      └────────────┘
  └─────┬──────┘
        │ scroll para o fim
        ▼
  carrega próxima página
  (gerenciado pelo Paging 3)
```

```kotlin
sealed class CharactersUiState {
    object Loading : CharactersUiState()
    data class Success(val characters: Flow<PagingData<CharacterUiModel>>) : CharactersUiState()
    data class Error(val message: String) : CharactersUiState()
}
```

**Por que `Success` expõe um `Flow<PagingData>` e não uma lista?**

O Paging 3 emite páginas incrementalmente e gerencia load states de append (próxima página) e prepend (página anterior). Se `Success` contivesse uma `List`, a feature teria que concatenar páginas manualmente e gerenciar um estado de "carregando mais" separado. Expondo o `Flow<PagingData>` direto, o `collectAsLazyPagingItems()` no Composable assume esse trabalho.

---

## Debounce de busca

O usuário digita caractere a caractere — sem debounce, cada keystroke dispara uma requisição. O ViewModel usa operadores de Flow para evitar isso:

```
User digita "R"   ──┐
User digita "Ri"  ──┤── debounce 300ms
User digita "Ric" ──┤
User digita "Rick"──┘──► (300ms sem digitação) ──► busca disparada para "Rick"
```

Implementação no ViewModel:

```kotlin
private val _searchQuery = MutableStateFlow("")

init {
    _searchQuery
        .debounce(debounceMs)           // espera pausa na digitação
        .distinctUntilChanged()         // ignora query idêntica à anterior
        .flatMapLatest { query ->       // cancela busca anterior se nova query chegar
            fetchCharacters(query)
        }
        .launchIn(viewModelScope)
}
```

**`flatMapLatest` é essencial aqui:** se o usuário digitar "R" e uma resposta lenta ainda estiver em vôo quando ele digitar "Rick", o `flatMapLatest` cancela o Flow de "R" antes que a resposta atrasada possa sobrescrever o estado com dados incorretos.

**`debounceMs` é injetável (ADR-018):**

```kotlin
class HomeViewModel(
    private val debounceMs: Long = DEBOUNCE_MS  // default: 300L
) : ViewModel()
```

Em testes de comportamento: `debounceMs = 0L` — sem espera. Em testes de timing: `DEBOUNCE_MS`. Sem injeção, testar debounce exigiria `delay()` real nos testes unitários.

---

## Paginação com Paging 3

```
LazyVerticalGrid.collectAsLazyPagingItems()
    │
    ▼
PagingData<CharacterUiModel>    ←── ViewModel expõe Flow<PagingData>
    │
    ▼
CharacterPagingSource.load(params)
    │
    ▼
RickAndMortyApiService.getCharacters(name, page)
    │
    ▼
CharacterResponse (DTO)
    │
    ▼
CharacterData ──mapper──► CharacterDomain ──mapper──► CharacterUiModel
```

O `PagingSource` recebe a query de busca atual e a usa em cada página:

```kotlin
class CharacterPagingSource(
    private val api: RickAndMortyApiService,
    private val query: String
) : PagingSource<Int, CharacterUiModel>() {

    override suspend fun load(params: LoadParams<Int>): LoadResult<Int, CharacterUiModel> {
        val page = params.key ?: 1
        return try {
            val response = api.getCharacters(name = query, page = page)
            LoadResult.Page(
                data = response.results.map { it.toDomain().toUiModel() },
                prevKey = if (page == 1) null else page - 1,
                nextKey = if (response.info.next == null) null else page + 1
            )
        } catch (e: Exception) {
            LoadResult.Error(e)
        }
    }
}
```

**Load states no Composable:**

```kotlin
when (characters.loadState.refresh) {
    is LoadState.Loading -> SkeletonGrid()
    is LoadState.Error -> DialogError(onRetry = { characters.retry() })
    is LoadState.NotLoading -> { /* grid visível */ }
}
```

---

## Componentes de UI

| Componente | Responsabilidade |
|-----------|-----------------|
| `SearchToolbar` | Alterna entre modo título e modo busca; emite query via lambda |
| `CardCharacter` | Card do grid — `fillMaxWidth`, `maxLines=2` na localização |
| `CardCharacterSkeleton` | Versão shimmer exibida no `LoadState.Loading` |
| `ChatPortalBar` | FAB com animação de portal — navega para a tela de chat |

---

## Analytics

```kotlin
sealed class HomeEvent : AnalyticsEvent {
    data class SearchPerformed(val query: String, val resultCount: Int) : HomeEvent()
    object CharacterClicked : HomeEvent()
    object PaginationLoadedNextPage : HomeEvent()
}
```

O ViewModel é o único produtor de eventos — nunca o Composable. Ver [Core: Observabilidade](Core-Observabilidade).

---

## Mapa de arquivos

```
feature/home/
├── data/
│   ├── api/RickAndMortyApiService.kt
│   ├── model/CharacterData.kt · CharacterResponse.kt · LocationData.kt
│   ├── paging/CharacterPagingSource.kt
│   ├── mapper/CharacterMapper.kt
│   └── repository/HomeRepositoryImpl.kt
├── domain/
│   ├── model/CharacterDomain.kt
│   ├── repository/HomeRepository.kt
│   └── analytics/HomeEvent.kt
├── presentation/
│   ├── model/CharacterUiModel.kt
│   ├── HomeViewModel.kt
│   ├── CharactersUiState.kt
│   └── HomeScreen.kt
└── di/HomeModule.kt
```
