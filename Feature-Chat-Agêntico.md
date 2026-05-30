# Feature: Chat Agêntico

## O que é isso, em linguagem simples

Imagine que você está conversando com um assistente. Em um chat normal, você pergunta algo e ele te responde com texto — só isso. Ele fala, mas não faz nada.

O chat agêntico é diferente: além de responder, o assistente **age**. Você digita _"me mostra o Morty"_ e duas coisas acontecem ao mesmo tempo — o Rick responde com uma frase irônica **e** o app abre automaticamente a tela do Morty Smith. Sem você precisar procurar nada.

É como a diferença entre perguntar para alguém _"onde fica a cozinha?"_ e essa pessoa te levar lá.

---

## O que acontece quando você manda uma mensagem

```mermaid
flowchart LR
    A(["👤 Você digita\n'me mostra o Morty'"])
    B(["🤖 Rick AI entende\na intenção"])
    C(["🔍 App busca\no Morty na API"])
    D(["💬 Rick responde\ncom texto"])
    E(["📱 App abre\na tela do Morty"])

    A --> B
    B --> C
    C --> D
    C --> E
```

Tudo isso acontece em segundos, de forma automática. Você só digitou — o resto foi o app trabalhando nos bastidores.

---

## Como a IA sabe que deve abrir uma tela?

O Gemini não executa código. O que ele faz é ler a sua mensagem e decidir: _"essa pessoa quer ver um personagem específico — vou sinalizar isso"_. Ele devolve uma instrução estruturada (um JSON com nome e argumentos) que o app interpreta e executa.

```mermaid
flowchart TD
    MSG["'me mostra o Rick Sanchez'"]

    subgraph GEMINI ["Gemini 2.5 Flash"]
        ENTENDE["entende a intenção"]
        DECIDE["decide chamar\nshow_character"]
    end

    subgraph APP ["App Android"]
        BUSCA["busca o personagem\nna API do show"]
        NAVEGA["abre a tela\nde detalhes"]
        FALA["exibe a resposta\ndo Rick"]
    end

    MSG --> ENTENDE --> DECIDE
    DECIDE --> BUSCA --> NAVEGA
    DECIDE --> FALA
```

O Gemini conhece duas "ações" que o app sabe executar:

| Ação | Quando é usada | Exemplo de comando |
|------|---------------|-------------------|
| Abrir tela de um personagem | Usuário quer ver alguém específico | _"mostra o Rick"_, _"abre o Morty"_ |
| Filtrar a lista por nome | Usuário quer ver vários personagens | _"lista todas as Beths"_, _"busca personagens robôs"_ |

Se a pergunta for genérica — _"quem é o Evil Morty?"_ — o Gemini só responde com texto, sem acionar nenhuma ação.

---

## O que o Gemini retorna em cada caso

O Gemini pode devolver três combinações de resposta, e o app trata cada uma diferente:

```mermaid
flowchart TD
    MSG(["Mensagem do usuário"])
    MSG --> GEMINI["Gemini 2.5 Flash"]

    GEMINI --> A["Só texto\n\nex: 'Evil Morty é uma versão sombria\ndo Morty do universo C-137...'"]
    GEMINI --> B["Texto + ação\n\nex: 'Aí está o seu Rick, Morty. *burp*'\n+ show_character(name='Rick Sanchez')"]
    GEMINI --> C["Só ação\nsem texto\n\n+ show_character(name='Rick Sanchez')"]

    A --> RA["App exibe o texto\nSem navegação"]
    B --> RB["App exibe o texto\nNavega para a tela"]
    C --> RC["App usa texto de fallback\n'Aqui está, Morty. *burp*'\nNavega para a tela"]
```

| Tipo de resposta | Quando acontece | O que o app faz |
|-----------------|-----------------|-----------------|
| Só texto | Pergunta genérica sem intenção de navegação | Exibe a resposta do Rick normalmente |
| Texto + ação | Comando de navegação — Gemini inclui resposta e função | Exibe o texto E navega para a tela |
| Só ação | Gemini decide não gerar texto junto | Usa fallback _"Aqui está, Morty. \*burp\*"_ e navega |

O caso mais comum é **texto + ação** — o Rick comenta algo sobre o personagem enquanto o app já está abrindo a tela.

---

## Exemplos de comandos

| O que você digita | O que o app faz |
|-------------------|-----------------|
| _"mostre o Rick Sanchez"_ | Abre a tela de detalhes do Rick |
| _"abre o Morty"_ | Abre a tela de detalhes do Morty Smith |
| _"quero ver todas as Beths"_ | Abre o Home com busca filtrada por "Beth" |
| _"lista personagens robôs"_ | Abre o Home com busca filtrada por "Robot" |
| _"quem é o Evil Morty?"_ | Só responde com texto, sem navegar |
| _"qual episódio tem mais personagens?"_ | Só responde com texto, sem navegar |

---

## Demonstração

### Tela do chat

### Tela do chat

| Chat vazio e depois a pergunta | Resposta "Quem é o Evil Morty" |
|:----------:|:--------------------:|
| <img src="assets/chat_empty.png" width="240"> | <img src="assets/chat_text_response.png" width="240"> |

### Fluxo agêntico — abrir personagem

Comando: _"mostra o Rick Sanchez"_ → Rick responde e o app navega automaticamente para a tela de detalhes.

<img src="assets/chat_show_character.gif" width="300">

### Resultado: tela de detalhes aberta pelo chat

<img src="assets/detail_after_agent.png" width="240">

### Fluxo agêntico — buscar personagens

Comando: _"quero ver todas as Beths"_ → Home abre com a busca aplicada.

<img src="assets/chat_search_characters.gif" width="300">

### Resultado: Home com busca aplicada pelo chat

<img src="assets/home_search_beth.png" width="240">

---

## Como o Rick fala — a persona

O app instrui o Gemini a responder com a personalidade do Rick Sanchez. Esse texto é enviado junto com cada mensagem do usuário, antes da pergunta:

```
Você é um especialista apaixonado no universo de Rick and Morty.
Responda com o tom sarcástico, brilhante e impaciente do Rick Sanchez.
Use gírias do Rick ocasionalmente (como "Morty", "wubba lubba dub dub", "burp").
Seja direto e um pouco condescendente, mas sempre preciso sobre o universo do show.
Quando o usuário pedir para VER ou MOSTRAR um personagem específico, use show_character.
Quando o usuário pedir para BUSCAR ou LISTAR personagens por nome, use search_characters.
```

As duas últimas linhas são a chave do comportamento agêntico — é assim que o modelo sabe quando acionar as funções de navegação.

---

## Funções declaradas para o Gemini

O app registra duas funções que o Gemini pode acionar. Cada função tem um nome e uma descrição — é essa descrição que o modelo lê para decidir quando chamá-la:

| Função | Parâmetro | O que faz no app |
|--------|-----------|-----------------|
| `show_character` | `name` — nome do personagem | Abre a tela de detalhes daquele personagem |
| `search_characters` | `query` — texto de busca | Abre o Home com a busca aplicada |

### Como o Gemini decide qual chamar?

- Se você pede para **ver** alguém específico → `show_character`
- Se você pede para **listar ou buscar** personagens → `search_characters`
- Se a pergunta não se encaixa em nenhuma → responde só com texto

---

## Por que a resposta não aparece palavra por palavra?

Em chats com IA, é comum o texto aparecer sendo "digitado" em tempo real (streaming). Aqui isso não é possível porque as instruções de navegação chegam como resposta completa — não dá para navegar para uma tela antes de receber o nome do personagem.

Por isso o app exibe o indicador "Rick está digitando..." enquanto aguarda, e a resposta aparece completa quando chega.

---

## Para quem é dev: Function Calling

O mecanismo por trás disso é o **Gemini Function Calling**. Ao criar o modelo, o app declara funções com nome e descrição. O Gemini usa essas descrições para decidir, a cada mensagem, se deve chamar alguma delas.

O modelo **não executa o código** — ele devolve uma instrução estruturada. O app intercepta, executa a ação e segue o fluxo.

---

## O que o Gemini devolve — estrutura da resposta

A resposta do SDK (`GenerateContentResponse`) pode conter duas partes independentes:

**Caso 1 — Só texto** (pergunta genérica)
```
GenerateContentResponse
  └── candidates[0]
        └── content
              └── TextPart("Evil Morty é uma versão sombria do Morty...")
```

**Caso 2 — Texto + função** (comando agêntico com comentário)
```
GenerateContentResponse
  └── candidates[0]
        └── content
              ├── TextPart("Aí está o seu Rick, Morty. *burp*")
              └── FunctionCallPart(
                      name = "show_character",
                      args = { "name": "Rick Sanchez" }
                  )
```

**Caso 3 — Só função** (Gemini decide não gerar texto)
```
GenerateContentResponse
  └── candidates[0]
        └── content
              └── FunctionCallPart(
                      name = "search_characters",
                      args = { "query": "Beth" }
                  )
```

O SDK expõe duas propriedades de conveniência no objeto de resposta:

| Propriedade | Tipo | O que retorna |
|-------------|------|---------------|
| `response.text` | `String?` | Texto concatenado de todos os `TextPart`, ou `null` se não houver |
| `response.functionCalls` | `List<FunctionCallPart>` | Lista de todas as chamadas de função, ou lista vazia |

O app mapeia isso para `ToolResponse`, que é o modelo interno da camada de dados:

```kotlin
// ChatDataSourceImpl.kt
val response = model.generateContent(prompt)
return ToolResponse(
    text = response.text,                          // String? — null se não há texto
    functionCalls = response.functionCalls.map {   // List<FunctionCallData>
        FunctionCallData(name = it.name, args = it.args)
    }
)

// ToolResponse.kt
data class ToolResponse(
    val text: String?,
    val functionCalls: List<FunctionCallData>
)

data class FunctionCallData(
    val name: String,
    val args: Map<String, String?>   // args são strings simples, não JsonElement
)
```

> **Detalhe importante:** `FunctionCallPart.args` no SDK 0.9.0 é `Map<String, String?>` — strings simples, não `JsonElement`. Isso é diferente de outras versões do SDK e de outras linguagens.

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

