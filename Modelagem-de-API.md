# Modelagem de API

Contratos de request/response para todos os endpoints consumidos pelo app.

Para configuração do cliente HTTP (retry, interceptors, NetworkResult), ver [Core: Network](Core-Network).

---

## Rick and Morty API

Base URL: `https://rickandmortyapi.com/api/`

### GET /character

Usado por: `:feature:home` (via Paging 3)

```
GET /character?name={name}&page={page}
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `name` | String | Não | Filtro por nome (busca parcial, case-insensitive) |
| `page` | Int | Não | Página (default: 1, 20 itens por página) |

**Response:**

```json
{
  "info": {
    "count": 826,
    "pages": 42,
    "next": "https://rickandmortyapi.com/api/character?page=2",
    "prev": null
  },
  "results": [
    {
      "id": 1,
      "name": "Rick Sanchez",
      "status": "Alive",
      "species": "Human",
      "type": "",
      "gender": "Male",
      "origin": { "name": "Earth (C-137)", "url": "..." },
      "location": { "name": "Citadel of Ricks", "url": "..." },
      "image": "https://rickandmortyapi.com/api/character/avatar/1.jpeg",
      "episode": ["https://rickandmortyapi.com/api/episode/1", "..."],
      "url": "https://rickandmortyapi.com/api/character/1",
      "created": "2017-11-04T18:48:46.250Z"
    }
  ]
}
```

**Paginação:** `info.next == null` indica última página — usado pelo `CharacterPagingSource` para definir `nextKey = null`.

**DTO mapeado:**

```kotlin
data class CharacterResponse(val info: PageInfo, val results: List<CharacterData>)
data class PageInfo(val count: Int, val pages: Int, val next: String?, val prev: String?)
data class CharacterData(val id: Int, val name: String, val status: String,
                         val species: String, val image: String, val location: LocationData)
```

---

### GET /character/{id}

Usado por: `:feature:character_details`

```
GET /character/{id}
```

Retorna objeto único com todos os campos, incluindo `episode` (lista de URLs), `origin`, `gender`, `type` e `created`. O DTO de detalhes é separado do DTO de lista — campos extras não poluem o modelo de listagem.

**DTO mapeado:**

```kotlin
data class CharacterDetailsData(
    val id: Int, val name: String, val status: String, val species: String,
    val type: String, val gender: String,
    val origin: OriginData, val location: LocationDetailsData,
    val image: String, val episode: List<String>,   // URLs de episódios
    val url: String, val created: String
)
```

---

### GET /episode/{ids}

Usado por: `:feature:character_details` (após carregar personagem)

```
GET /episode/1,2,28
```

IDs extraídos das URLs de episódio do personagem (`"https://.../episode/1"` → `"1"`), concatenados por vírgula. Uma única chamada retorna todos os episódios.

**Quirk da API (ADR-010):** quando um único ID é enviado, a API retorna um **objeto JSON**. Com múltiplos IDs, retorna um **array**. Tratado com `TypeAdapter` customizado no Gson.

**Response (múltiplos IDs):**

```json
[
  {
    "id": 1,
    "name": "Pilot",
    "air_date": "December 2, 2013",
    "episode": "S01E01",
    "characters": ["https://rickandmortyapi.com/api/character/1", "..."],
    "url": "https://rickandmortyapi.com/api/episode/1",
    "created": "2017-11-10T12:56:33.798Z"
  }
]
```

**DTO mapeado:**

```kotlin
data class EpisodeData(
    val id: Int,
    val name: String,
    @SerializedName("air_date") val airDate: String,
    val episode: String    // ex: "S01E01"
)
```

---

## Gemini API (via SDK)

Não é REST puro — o SDK encapsula a comunicação e expõe uma interface Kotlin.

**Configuração:**

```kotlin
val model = GenerativeModel(
    modelName = "gemini-2.5-flash",
    apiKey = BuildConfig.GEMINI_API_KEY,
    generationConfig = generationConfig {
        temperature = 0.9f
        maxOutputTokens = 2048
    },
    tools = listOf(Tool(listOf(openCharacterDeclaration, searchCharactersDeclaration))),
    systemInstruction = content { text(RICK_PERSONA_PROMPT) }
)
```

A API key vem de `local.properties` via `BuildConfig` — nunca vai para o repositório.

**Streaming de resposta:**

```kotlin
model.generateContentStream(userMessage).collect { chunk ->
    emit(chunk.text ?: "")
}
```

**Function Calling:** o modelo pode retornar um `FunctionCall` em vez de texto, indicando intenção de navegação. O app executa a ação e pode retornar o resultado ao modelo como `FunctionResponse` para continuar o fluxo.

---

## Resumo dos endpoints

| Endpoint | Módulo | Retorno | Paginado |
|----------|--------|---------|----------|
| `GET /character` | `:feature:home` | `CharacterResponse` | Sim (Paging 3) |
| `GET /character/{id}` | `:feature:character_details` | `CharacterDetailsData` | Não |
| `GET /episode/{ids}` | `:feature:character_details` | `List<EpisodeData>` (ou objeto único) | Não |
| Gemini SDK stream | `:feature:chat` | `Flow<String>` (tokens) | Não |
| Gemini SDK function call | `:feature:chat` | `FunctionCall` | Não |
