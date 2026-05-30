# Feature: Chat Agêntico

O chat não é só uma interface de texto — ele usa **Gemini Function Calling** para identificar intenções do usuário e acionar navegação real dentro do app.

## Como funciona

```
Usuário: "mostre o Morty que mais aparece"
    ↓
ChatViewModel.sendMessage()
    ↓
SendMessageUseCase → ChatRepository.sendAgentMessage()
    ↓
ChatDataSourceImpl.sendMessageWithTools(prompt)
  → GenerativeModel.generateContent() com Tool definitions
    ↓
Gemini responde com:
  TextPart: "Aí está, Morty. *burp* Aparece em 51 episódios."
  FunctionCallPart: show_character(name="Morty Smith")
    ↓
ChatRepositoryImpl detecta FunctionCallPart
  → CharacterSearchDataSource.searchByName("Morty Smith")
  → GET rickandmortyapi.com/api/character?name=Morty+Smith
  → retorna id=2
  → emite ChatNavigationEvent.OpenCharacter(id=2)
    ↓
ChatViewModel coleta resultado → emite via _navigationEvent (SharedFlow)
    ↓
ChatScreen coleta no LaunchedEffect → chama onNavigateToCharacter(2)
    ↓
MainActivity navega para detail/2 → CharacterDetailsScreen
```

## Funções disponíveis para o Gemini

| Função | Parâmetro | Efeito no app |
|--------|-----------|---------------|
| `show_character` | `name: String` | Abre a tela de detalhes do personagem |
| `search_characters` | `query: String` | Abre o Home com busca aplicada |

### Definição no código

```kotlin
// ChatModule.kt
val showCharacterFn = defineFunction(
    name = "show_character",
    description = "Abre a tela de detalhes de um personagem de Rick and Morty pelo nome",
    parameters = listOf(Schema.str("name", "Nome do personagem")),
    requiredParameters = listOf("name")
)
val searchCharactersFn = defineFunction(
    name = "search_characters",
    description = "Abre a tela inicial com uma busca aplicada por nome de personagem",
    parameters = listOf(Schema.str("query", "Nome ou fragmento para buscar")),
    requiredParameters = listOf("query")
)
GenerativeModel(
    modelName = "gemini-2.5-flash",
    apiKey = ...,
    tools = listOf(Tool(functionDeclarations = listOf(showCharacterFn, searchCharactersFn)))
)
```

## Decisão: generateContent (não streaming)

Function calls chegam como resposta completa, não em chunks. Por isso o chat usa `generateContent()` (não streaming) enquanto tools estão ativas. O indicador de "digitando..." cobre o tempo de espera.

## Persona do Rick

O prompt de sistema injeta a persona do Rick Sanchez antes de cada mensagem:

```
Você é um especialista apaixonado no universo de Rick and Morty.
Responda com o tom sarcástico, brilhante e impaciente do Rick Sanchez.
Use gírias do Rick ocasionalmente (como "Morty", "wubba lubba dub dub", "burp").
Quando o usuário pedir para VER um personagem, use show_character.
Quando o usuário pedir para BUSCAR ou LISTAR personagens, use search_characters.
```

## Estrutura do módulo `:feature:chat`

```
chat/
  data/
    datasource/   ChatDataSource (interface + Impl com Gemini SDK)
    mapper/       ChatMessageMapper
    model/        ChatMessageData, ToolResponse, FunctionCallData
    repository/   ChatRepositoryImpl
  domain/
    model/        AgentMessageResult, ChatNavigationEvent, MessageRole, ModelAvailability
    repository/   ChatRepository (interface)
    usecase/      SendMessageUseCase, CheckModelAvailabilityUseCase
  presentation/
    mapper/       ChatMessageUiMapper
    model/        ChatMessageUiModel
    state/        ChatUiState
    view/         ChatScreen
    viewmodel/    ChatViewModel
search/
  data/
    datasource/   CharacterSearchDataSource (interface + Impl)
    model/        CharacterSearchResponse, CharacterSearchResult
    remote/       CharacterSearchApiService (Retrofit)
di/
  ChatModule.kt
```

## Estados da UI (`ChatUiState`)

| Estado | Quando ocorre |
|--------|---------------|
| `Conversation` | Modelo disponível — lista de mensagens + flags `isAiTyping`, `errorMessage` |
| `ModelUnavailable` | SDK não consegue usar o modelo |
| `ModelDownloadable` | Modelo precisa ser baixado antes de usar |

## Eventos de navegação (`ChatNavigationEvent`)

Emitidos via `SharedFlow` no ViewModel e coletados via `LaunchedEffect` na `ChatScreen`:

```kotlin
sealed class ChatNavigationEvent {
    data class OpenCharacter(val characterId: Int) : ChatNavigationEvent()
    data class SearchCharacters(val query: String) : ChatNavigationEvent()
}
```

## Exemplos de comandos

| Comando do usuário | Ação esperada |
|--------------------|---------------|
| "mostre o Rick Sanchez" | Navega para detalhes do Rick (id=1) |
| "quero ver todas as Beths" | Abre Home com busca "Beth" |
| "quem é o Evil Morty?" | Responde com texto, sem navegar |
| "mostra o personagem mais louco" | Gemini decide qual função chamar (ou só responde) |