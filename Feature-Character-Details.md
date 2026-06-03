# Feature: Character Details

Exibe o perfil completo de um personagem e a lista de episódios em que aparece.

**Módulo:** `:feature:character_details`

---

## O problema do batch de episódios

A API retorna episódios de um personagem como lista de URLs:

```json
{
  "id": 1,
  "name": "Rick Sanchez",
  "episode": [
    "https://rickandmortyapi.com/api/episode/1",
    "https://rickandmortyapi.com/api/episode/2",
    "https://rickandmortyapi.com/api/episode/28"
  ]
}
```

Buscar episódio por episódio seria N chamadas HTTP seriais. A API suporta batch: `/api/episode/1,2,28` — uma única chamada retorna todos. A extração de IDs das URLs é feita no `GetEpisodesUseCase` (ADR-007, ADR-008).

```kotlin
class GetEpisodesUseCase(private val repo: EpisodeRepository) {
    suspend operator fun invoke(episodeUrls: List<String>): List<EpisodeDomain> {
        val ids = episodeUrls.map { it.substringAfterLast("/") }
        return repo.getEpisodes(ids.joinToString(","))
    }
}
```

**Por que UseCase e não repositório direto?** Extração de IDs de URLs é regra de negócio — não deve vazar para a camada de dados.

---

## Estados aninhados independentes

Personagem e episódios têm ciclos de carregamento diferentes. A solução é dois estados aninhados:

```kotlin
sealed class CharacterDetailsUiState {
    object Loading : CharacterDetailsUiState()
    data class Success(
        val character: CharacterDetailsUiModel,
        val episodesState: EpisodesState       // estado próprio dos episódios
    ) : CharacterDetailsUiState()
    data class Error(val message: String) : CharacterDetailsUiState()
}

sealed class EpisodesState {
    object Loading : EpisodesState()
    data class Success(val episodes: List<EpisodeUiModel>) : EpisodesState()
    data class Error(val message: String) : EpisodesState()
}
```

Isso permite mostrar o personagem carregado enquanto os episódios ainda carregam:

```
CharacterDetailsUiState.Success(
    character = ✅ renderizado,
    episodesState = EpisodesState.Loading  ← skeleton só aqui
)
```

---

## Sequence diagram: carregamento completo

```
CharacterDetailsScreen    ViewModel    GetCharacterDetailsUseCase    GetEpisodesUseCase    API
         │                    │                    │                        │               │
         │ LaunchedEffect(id) │                    │                        │               │
         │───────────────────►│                    │                        │               │
         │                    │ invoke(id)          │                        │               │
         │                    │───────────────────►│                        │               │
         │                    │                    │── GET /character/{id} ─────────────────►│
         │                    │                    │◄─────────────────────────────────────── │
         │                    │◄───────────────────│ CharacterDetailsDomain  │               │
         │                    │                    │                        │               │
         │ uiState = Success(char, EpisodesState.Loading)                   │               │
         │◄───────────────────│                    │                        │               │
         │ renderiza hero     │                    │                        │               │
         │                    │ invoke(episodeUrls) │                        │               │
         │                    │────────────────────────────────────────────►│               │
         │                    │                    │                        │── GET /episode/1,2,28 ──►│
         │                    │                    │                        │◄──────────────────────── │
         │                    │◄────────────────────────────────────────────│               │
         │ uiState = Success(char, EpisodesState.Success(list))             │               │
         │◄───────────────────│                    │                        │               │
         │ renderiza episódios│                    │                        │               │
```

---

## Layout da tela

```
┌──────────────────────────────────────────┐
│  ← Toolbar (transparente → opaca no scroll)│
├──────────────────────────────────────────┤
│                                          │
│       [Hero Image — full width]          │
│                                          │
│  ┌────────────────────────────────────┐  │ ← card sobrepõe a imagem
│  │  Rick Sanchez         headlineLarge│  │
│  │  ● Alive · Human · Male           │  │ ← StatusBadge
│  │  Origin: Earth (C-137)            │  │
│  │  Location: Citadel of Ricks       │  │
│  ├────────────────────────────────────┤  │
│  │  EPISÓDIOS                        │  │
│  │  ┌────────────────────────────┐   │  │
│  │  │ S01E01  Pilot              │   │  │
│  │  │ December 2, 2013           │   │  │
│  │  └────────────────────────────┘   │  │
│  │  [CardCharacterSkeleton × 3]      │  │ ← se EpisodesState.Loading
│  └────────────────────────────────────┘  │
└──────────────────────────────────────────┘
```

---

## Caso especial da API: objeto vs array (ADR-010)

Quando apenas um episódio é solicitado (`/api/episode/1`), a API retorna um **objeto JSON**. Quando múltiplos são solicitados (`/api/episode/1,2`), retorna um **array**. O mesmo endpoint, formatos diferentes.

Solução: `TypeAdapter` customizado no Gson que detecta o tipo do token de abertura (`{` vs `[`) e desserializa adequadamente nos dois casos.

---

## Mapa de arquivos

```
feature/character_details/
├── data/
│   ├── api/CharacterDetailsApiService.kt
│   ├── api/EpisodeApiService.kt
│   ├── model/CharacterDetailsData.kt · EpisodeData.kt
│   ├── mapper/CharacterDetailsMapper.kt
│   └── repository/CharacterDetailsRepositoryImpl.kt · EpisodeRepositoryImpl.kt
├── domain/
│   ├── model/CharacterDetailsDomain.kt · EpisodeDomain.kt
│   ├── repository/CharacterDetailsRepository.kt · EpisodeRepository.kt
│   └── usecase/GetCharacterDetailsUseCase.kt · GetEpisodesUseCase.kt
├── presentation/
│   ├── model/CharacterDetailsUiModel.kt · EpisodeUiModel.kt
│   ├── CharacterDetailsViewModel.kt
│   ├── CharacterDetailsUiState.kt · EpisodesState.kt
│   └── CharacterDetailsScreen.kt
└── di/CharacterDetailsModule.kt
```

---

## Trade-offs

| Decisão | Trade-off | Implicação futura |
|---------|-----------|-------------------|
| Estados aninhados | Mais sealed classes | Fácil adicionar terceiro bloco (galeria, localização) sem mudar o estado principal |
| Batch de episódios | Uma chamada só | URL pode ficar longa para personagens com 50+ episódios — monitorar |
| Carregamento incremental (ADR-009) | UX melhor (personagem aparece rápido) | Dois estados de erro independentes para tratar |
