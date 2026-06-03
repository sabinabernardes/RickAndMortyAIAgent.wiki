# Modelagem de Dados

Fluxo de transformação de dados entre as camadas: DTO (vem da API) → Domain (regras de negócio) → UiModel (pronto para renderizar).

---

## Por que três camadas de modelo?

Cada camada tem invariantes diferentes — não é boilerplate:

| | DTO | Domain | UiModel |
|--|-----|--------|---------|
| Conhece Gson/Retrofit | ✅ | ❌ | ❌ |
| Pode ter nulos da API | ✅ | ❌ (tratado) | ❌ |
| Tem enums fechados | ❌ (string livre) | ✅ | ✅ |
| Tem formatação visual | ❌ | ❌ | ✅ |
| Importa `android.*` | ❌ | ❌ | ✅ (pode) |

**Exemplo concreto:** a API retorna `status` como string livre (`"Alive"`, `"Dead"`, `"unknown"`). O DTO preserva isso. O Domain converte para `CharacterStatus` enum — o compilador avisa se um `when` não tratar todos os casos. O UiModel usa o enum para determinar a cor do badge sem lógica condicional.

---

## Diagrama geral do fluxo

```
           DTO                Domain              UiModel
  ┌─────────────────┐  mapper  ┌──────────────┐  mapper  ┌──────────────────┐
  │ CharacterData   │─────────►│CharacterDomain│─────────►│CharacterUiModel  │
  └─────────────────┘          └──────────────┘          └──────────────────┘

  ┌─────────────────────┐      ┌────────────────────┐    ┌──────────────────────────┐
  │CharacterDetailsData │─────►│CharacterDetailsDomain────►CharacterDetailsUiModel   │
  └─────────────────────┘      └────────────────────┘    └──────────────────────────┘

  ┌─────────────┐              ┌──────────────┐          ┌───────────────┐
  │ EpisodeData │─────────────►│EpisodeDomain │─────────►│EpisodeUiModel │
  └─────────────┘              └──────────────┘          └───────────────┘

  ┌─────────────────┐          ┌──────────────────┐      ┌───────────────────┐
  │ ChatMessageData │─────────►│ChatMessageDomain  │─────►│ChatMessageUiModel │
  └─────────────────┘          └──────────────────┘      └───────────────────┘
```

---

## Feature: Home

### DTO → Domain

```kotlin
// DTO (fiel à API)
data class CharacterData(
    val id: Int,
    val name: String,
    val status: String,        // string livre: "Alive", "Dead", "unknown"
    val species: String,
    val image: String,
    val location: LocationData
)

// Domain (invariantes garantidas)
data class CharacterDomain(
    val id: Int,
    val name: String,
    val status: CharacterStatus,  // enum fechado
    val species: String,
    val image: String,
    val location: String          // apenas o nome extraído
)

enum class CharacterStatus { ALIVE, DEAD, UNKNOWN }
```

**Mapper:**

```kotlin
fun CharacterData.toDomain() = CharacterDomain(
    id = id,
    name = name,
    status = when (status.lowercase()) {
        "alive" -> CharacterStatus.ALIVE
        "dead"  -> CharacterStatus.DEAD
        else    -> CharacterStatus.UNKNOWN
    },
    species = species,
    image = image,
    location = location.name    // LocationData → String
)
```

### Domain → UiModel

```kotlin
data class CharacterUiModel(
    val id: Int,
    val name: String,
    val status: CharacterStatus,
    val species: String,
    val imageUrl: String,    // renomeado: semanticamente é uma URL, não um drawable
    val location: String
)

fun CharacterDomain.toUiModel() = CharacterUiModel(
    id = id, name = name, status = status, species = species,
    imageUrl = image, location = location
)
```

---

## Feature: Character Details

O personagem de detalhes tem mais campos que o de listagem — DTOs separados evitam campos opcionais desnecessários no modelo de lista.

### DTO de personagem

```kotlin
data class CharacterDetailsData(
    val id: Int, val name: String, val status: String,
    val species: String, val type: String, val gender: String,
    val origin: OriginData, val location: LocationDetailsData,
    val image: String,
    val episode: List<String>,    // URLs — ex: "https://.../episode/1"
    val url: String, val created: String
)
```

### DTO de episódio

```kotlin
data class EpisodeData(
    val id: Int,
    val name: String,
    @SerializedName("air_date") val airDate: String,
    val episode: String    // "S01E01"
)
```

### Domain de episódio

```kotlin
data class EpisodeDomain(
    val id: Int,
    val code: String,     // "S01E01" — renomeado para clareza
    val name: String,
    val airDate: String
)
```

---

## Feature: Chat

O chat tem modelos mais simples — a complexidade está no streaming e no Function Calling, não no shape dos dados.

```kotlin
// DTO (para persistência local futura)
data class ChatMessageData(val role: String, val text: String, val timestampMs: Long)

// Domain
enum class MessageRole { USER, AI }
data class ChatMessageDomain(val role: MessageRole, val text: String, val timestampMs: Long)

// UiModel — tem campo extra exclusivo da UI
data class ChatMessageUiModel(
    val role: MessageRole,
    val text: String,
    val isStreaming: Boolean = false    // true enquanto tokens do Gemini chegam
)
```

`isStreaming` não pertence ao Domain porque é estado de apresentação — indica ao Composable que deve renderizar cursor piscante ou animação "digitando".

---

## Onde vivem os mappers

Os mappers são funções de extensão declaradas na camada de **data**, próximas ao DTO:

```
feature/home/data/mapper/CharacterMapper.kt
    fun CharacterData.toDomain(): CharacterDomain
    fun CharacterDomain.toUiModel(): CharacterUiModel

feature/character_details/data/mapper/CharacterDetailsMapper.kt
    fun CharacterDetailsData.toDomain(): CharacterDetailsDomain
    fun EpisodeData.toDomain(): EpisodeDomain
    fun CharacterDetailsDomain.toUiModel(): CharacterDetailsUiModel
    fun EpisodeDomain.toUiModel(): EpisodeUiModel
```

Os mappers de Domain → UiModel ficam na camada de **data** também para manter a regra de que o Domain não conhece a camada de apresentação.

---

## Por que não usar o DTO diretamente na UI?

Três situações reais neste projeto onde a separação importou:

1. **Nulos da API:** `CharacterDetailsData.type` pode ser string vazia `""`. O mapper converte para `null` ou "N/A" antes de chegar à UI — sem verificação defensiva no Composable.

2. **Renaming semântico:** `image` no DTO → `imageUrl` no UiModel. Deixa explícito que é uma URL para carregamento assíncrono (Coil), não um `@DrawableRes`.

3. **Isolamento de mudança:** se a API mudar o nome de um campo JSON, apenas o DTO e o mapper precisam de alteração — Domain e UI não sabem que houve mudança.
