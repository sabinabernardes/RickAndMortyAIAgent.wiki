# Feature: Chat Agêntico

O chat usa **Gemini Function Calling** para ir além de responder texto: o modelo de IA identifica a intenção do usuário e emite chamadas de função estruturadas que o app intercepta para acionar navegação real.

---

## O que é Function Calling?

Em um chat normal, o modelo de linguagem só devolve texto. Com Function Calling, você declara funções que o modelo pode "chamar" — ele não executa o código, mas devolve uma instrução estruturada dizendo _qual função chamar e com quais argumentos_. O app recebe essa instrução e executa a ação correspondente.

```
Sem Function Calling:
  Usuário → [LLM] → Texto

Com Function Calling:
  Usuário → [LLM] → Texto  +  FunctionCall { nome, argumentos }
                              ↓
                         App executa a ação
```

Neste app, as funções mapeiam para **navegação**: abrir a tela de um personagem ou filtrar a lista por nome.

---

## Fluxo completo — Diagrama de Sequência

```mermaid
sequenceDiagram
    actor U as Usuário
    participant CS as ChatScreen
    participant VM as ChatViewModel
    participant UC as SendMessageUseCase
    participant REPO as ChatRepositoryImpl
    participant DS as ChatDataSourceImpl
    participant GEMINI as Gemini 2.5 Flash
    participant SEARCH as CharacterSearchDataSource
    participant API as Rick and Morty API

    U->>CS: digita mensagem e envia
    CS->>VM: sendMessage("mostre o Morty")
    VM->>VM: adiciona mensagem do usuário ao estado
    VM->>VM: isAiTyping = true
    VM->>UC: invoke("mostre o Morty")
    UC->>REPO: sendAgentMessage("mostre o Morty")
    REPO->>DS: sendMessageWithTools(persona + prompt)
    DS->>GEMINI: generateContent(prompt, tools=[show_character, search_characters])
    GEMINI-->>DS: TextPart + FunctionCallPart{show_character, name="Morty Smith"}
    DS-->>REPO: ToolResponse(text, functionCalls)

    alt FunctionCall presente
        REPO->>SEARCH: searchByName("Morty Smith")
        SEARCH->>API: GET /character?name=Morty+Smith
        API-->>SEARCH: [{id: 2, name: "Morty Smith", ...}]
        SEARCH-->>REPO: id = 2
        REPO-->>UC: AgentMessageResult(text, navigationEvent=OpenCharacter(2))
    else Só texto
        REPO-->>UC: AgentMessageResult(text, navigationEvent=null)
    end

    UC-->>VM: AgentMessageResult
    VM->>VM: atualiza mensagens com resposta do AI
    VM->>VM: isAiTyping = false
    VM->>VM: emite _navigationEvent (SharedFlow)
    VM-->>CS: navigationEvent.collect → OpenCharacter(2)
    CS->>CS: onNavigateToCharacter(2)
    Note over CS: MainActivity navega para detail/2
```

---

## Como o repositório processa a resposta

```mermaid
flowchart TD
    A([ChatRepositoryImpl.sendAgentMessage]) --> B[sendMessageWithTools]
    B --> C{Gemini responde}

    C --> D[ToolResponse\ntext + functionCalls]

    D --> E{functionCalls\nvazio?}

    E -- Não --> F{call.name}

    F -- show_character --> G[searchByName\nnome do personagem]
    G --> H{ID encontrado?}
    H -- Sim --> I[ChatNavigationEvent\n.OpenCharacter id]
    H -- Não --> J[navigationEvent = null]

    F -- search_characters --> K[ChatNavigationEvent\n.SearchCharacters query]

    F -- outro --> J

    E -- Sim --> J

    I --> L{text em branco?}
    K --> L
    J --> L

    L -- Não --> M[usa text da resposta]
    L -- Sim e tem evento --> N[fallback: 'Aqui está, Morty. burp']
    L -- Sim e sem evento --> O[fallback: 'Não consegui processar isso.']

    M --> P([AgentMessageResult\ntext + navigationEvent])
    N --> P
    O --> P
```

---

## Componentes e responsabilidades

```mermaid
classDiagram
    class ChatViewModel {
        -_uiState: MutableStateFlow~ChatUiState~
        -_navigationEvent: MutableSharedFlow~ChatNavigationEvent~
        +sendMessage(text: String)
        +clearChat()
        +dismissError()
    }

    class SendMessageUseCase {
        +invoke(userMessage: String): AgentMessageResult
    }

    class ChatRepository {
        <<interface>>
        +sendAgentMessage(msg: String): AgentMessageResult
        +checkAvailability(): ModelAvailability
        +warmup()
    }

    class ChatRepositoryImpl {
        -dataSource: ChatDataSource
        -characterSearch: CharacterSearchDataSource
    }

    class ChatDataSource {
        <<interface>>
        +sendMessageWithTools(prompt: String): ToolResponse
        +sendMessageStream(prompt: String): Flow~String~
        +checkAvailability(): ModelAvailability
    }

    class ChatDataSourceImpl {
        -model: GenerativeModel
    }

    class CharacterSearchDataSource {
        <<interface>>
        +searchByName(name: String): Int?
    }

    class CharacterSearchDataSourceImpl {
        -api: CharacterSearchApiService
    }

    class AgentMessageResult {
        +text: String
        +navigationEvent: ChatNavigationEvent?
    }

    class ChatNavigationEvent {
        <<sealed>>
    }
    class OpenCharacter {
        +characterId: Int
    }
    class SearchCharacters {
        +query: String
    }

    ChatViewModel --> SendMessageUseCase
    SendMessageUseCase --> ChatRepository
    ChatRepository <|.. ChatRepositoryImpl
    ChatRepositoryImpl --> ChatDataSource
    ChatRepositoryImpl --> CharacterSearchDataSource
    ChatDataSource <|.. ChatDataSourceImpl
    CharacterSearchDataSource <|.. CharacterSearchDataSourceImpl
    ChatRepositoryImpl ..> AgentMessageResult
    AgentMessageResult --> ChatNavigationEvent
    ChatNavigationEvent <|-- OpenCharacter
    ChatNavigationEvent <|-- SearchCharacters
```

---

## Estados da UI

```mermaid
stateDiagram-v2
    [*] --> Loading : ViewModel init

    Loading --> Conversation : modelo disponível\n+ warmup concluído
    Loading --> ModelUnavailable : SDK reporta indisponível
    Loading --> ModelDownloadable : modelo não baixado

    Conversation --> Conversation : sendMessage\nclearChat\ndismissError

    state Conversation {
        [*] --> Idle
        Idle --> Typing : usuário envia mensagem\nisAiTyping = true
        Typing --> Idle : resposta recebida\nisAiTyping = false
        Typing --> WithError : exceção lançada\nerrorMessage != null
        WithError --> Idle : dismissError
    }
```

---

## Fluxo de navegação — como o evento chega à tela

```mermaid
flowchart LR
    subgraph VM ["ChatViewModel"]
        SF["_navigationEvent\nMutableSharedFlow"]
    end

    subgraph CS ["ChatScreen (Composable)"]
        LE["LaunchedEffect(Unit)\nviewModel.navigationEvent.collect"]
    end

    subgraph MA ["MainActivity"]
        NAV["navController.navigate(...)"]
    end

    SF -->|emit| LE
    LE -->|OpenCharacter id| NAV
    LE -->|SearchCharacters query| NAV
    NAV -->|detail/id| DET["CharacterDetailsScreen"]
    NAV -->|home?query=X| HOME["HomeScreen\ncom busca aplicada"]
```

`SharedFlow` é usado — e não `StateFlow` — porque o evento de navegação é **one-shot**: deve ser consumido uma vez e não reemitido para novos coletores.

---

## Funções declaradas para o Gemini

| Função | Parâmetro | Tipo | Obrigatório | Efeito |
|--------|-----------|------|-------------|--------|
| `show_character` | `name` | String | Sim | Abre `CharacterDetailsScreen` do personagem |
| `search_characters` | `query` | String | Sim | Abre `HomeScreen` com busca pré-aplicada |

### Por que o Gemini sabe quando chamar cada função?

A descrição de cada função é o que guia o modelo. O Gemini usa o texto da `description` para inferir a intenção:

- `"Abre a tela de detalhes de um personagem... pelo nome"` → ativado quando o usuário quer **ver um personagem específico**
- `"Abre a tela inicial com uma busca aplicada por nome"` → ativado quando o usuário quer **listar ou filtrar personagens**

Perguntas genéricas ("quem é o Evil Morty?") não disparam nenhuma função — o Gemini responde só com texto.

---

## Decisão: `generateContent` vs streaming

| Abordagem | Prós | Contras |
|-----------|------|---------|
| `generateContent` (usada) | Compatível com Function Calling; resposta completa de uma vez | Sem streaming de texto |
| `generateContentStream` | Streaming de texto em tempo real | Function calls não chegam em chunks — incompatível |

Function calls fazem parte do corpo completo da resposta. Por isso usamos `generateContent()` (não streaming) para todas as mensagens enquanto tools estão ativas. O indicador `isAiTyping = true` cobre o tempo de espera visualmente.

---

## Persona do Rick

O prompt de sistema é concatenado antes de cada mensagem do usuário:

```
Você é um especialista apaixonado no universo de Rick and Morty.
Responda com o tom sarcástico, brilhante e impaciente do Rick Sanchez.
Use gírias do Rick ocasionalmente (como "Morty", "wubba lubba dub dub", "burp").
Seja direto e um pouco condescendente, mas sempre preciso sobre o universo do show.
Quando o usuário pedir para VER ou MOSTRAR um personagem específico, use show_character.
Quando o usuário pedir para BUSCAR ou LISTAR personagens por nome, use search_characters.
```

---

## Exemplos de comandos e comportamento esperado

| Comando | Função chamada | Navegação |
|---------|---------------|-----------|
| "mostre o Rick Sanchez" | `show_character(name="Rick Sanchez")` | → Detalhes do Rick (id=1) |
| "quero ver todas as Beths" | `search_characters(query="Beth")` | → Home filtrado por "Beth" |
| "abre o Morty" | `show_character(name="Morty Smith")` | → Detalhes do Morty (id=2) |
| "quem é o Evil Morty?" | nenhuma | Só resposta em texto |
| "lista personagens robôs" | `search_characters(query="Robot")` | → Home filtrado por "Robot" |
| "qual episódio tem mais personagens?" | nenhuma | Só resposta em texto |