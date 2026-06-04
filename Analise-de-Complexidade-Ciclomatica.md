# Análise de Complexidade Ciclomática

Guia prático baseado no estudo feito neste projeto — como gerar, ler e agir sobre os dados de complexidade do código Kotlin/Compose.

---

## O que é complexidade ciclomática?

Complexidade ciclomática (MCC — McCabe Cyclomatic Complexity) conta o **número de caminhos de execução independentes** em uma função. Cada estrutura de controle adiciona um caminho:

| Estrutura | +1 ao MCC |
|-----------|-----------|
| `if` / `else if` | sim |
| `when` (cada branch) | sim |
| `for` / `while` / `do-while` | sim |
| `&&` / `\|\|` (condição composta) | sim |
| `catch` (cada bloco) | sim |
| Função sem branches | MCC = 1 |

**Fórmula intuitiva:** MCC = número de `if/when/for/&&` + 1

### Exemplo
```kotlin
fun classify(n: Int): String {           // MCC = 1
    return when {
        n < 0   -> "negativo"            // +1 → MCC = 2
        n == 0  -> "zero"               // +1 → MCC = 3
        n < 100 -> "pequeno"            // +1 → MCC = 4
        else    -> "grande"             // else não conta
    }
}
// MCC final: 4
```

---

## Complexidade cognitiva (COG)

A complexidade cognitiva não conta caminhos — ela mede **o esforço mental para ler o código**. Penaliza nesting mais do que contagem flat.

```kotlin
fun a(x: Int): Int {
    if (x > 0) {          // +1
        if (x > 10) {     // +2 (nesting depth 1 → peso extra)
            return x * 2
        }
    }
    return x
}
// MCC = 3, COG = 3 (nesting aumenta o peso)
```

**Regra prática:** MCC alto + COG baixo → muitos branches, mas fáceis de ler (ex: `when` plano).  
MCC alto + COG alto → código aninhado, difícil de manter.

---

## Como gerar o relatório no projeto

### Relatório rápido no terminal

```bash
./gradlew complexityReport
```

Saída esperada:
```
======================================================================
  Complexidade Ciclomática — Top 25 de 136 métodos
======================================================================
Método                                     mcc  cog  Arquivo:Linha
----------------------------------------------------------------------
⚠ ChatMessageItem                           12   29  ChatScreen.kt:244
⚠ sendMessage                               11   10  ChatViewModel.kt:70
· sendAgentMessage                          10   10  ChatRepositoryImpl.kt:24
· HomeContent                                8    5  HomeScreen.kt:158
  RickAndMortyTheme                          6    0  Theme.kt:36
  ...
----------------------------------------------------------------------
  ⚠ = acima de 10  · = acima de 5  (threshold do projeto: 15)
======================================================================
```

### Relatório HTML completo (Detekt)

```bash
./gradlew detektAll
open build/reports/detekt/detekt-all.html
```

O HTML permite filtrar por regra, arquivo, e módulo. Use a barra de busca para filtrar `CyclomaticComplexMethod` e `CognitiveComplexMethod`.

---

## Como ler os números

### Thresholds de referência

| MCC | Significado | Ação |
|-----|-------------|------|
| 1–5 | Simples, fácil de testar | Nenhuma |
| 6–10 | Moderado | Monitorar |
| 11–15 | Complexo | Refatorar na próxima sprint |
| > 15 | Crítico | Refatorar antes de mergear |

> **Threshold do projeto:** 15 (configurado em `config/detekt/detekt.yml`). CI bloqueia acima disso.

### Métricas agregadas do projeto (baseline deste estudo)

```
Linhas de código (LLOC):  4.051
Complexidade total:         256 mcc
MCC por 1.000 LLOC:         114
Métodos analisados:         136  (apenas src/main)
```

**Como interpretar 114 mcc/LLOC:**
- Abaixo de 100: código essencialmente plano, poucas decisões
- 100–200: saudável para apps com UI reativa e tratamento de erros
- Acima de 200: concentração de lógica, vale investigar os outliers

114 é um número saudável para um app Android com Compose. A maior parte da complexidade está concentrada em dois lugares (ver seção abaixo).

---

## Análise dos outliers deste projeto

### 1. `ChatMessageItem` — MCC 12, COG 29

**Arquivo:** `ChatScreen.kt:244`

Alta complexidade cognitiva (29!) com MCC moderado (12) indica **nesting profundo**, não apenas muitos branches. Isso ocorre porque a função renderiza diferentes tipos de mensagem com animações condicionais:

```
ChatMessageItem
  └─ when (message.type)
       ├─ USER → layout com alinhamento right
       ├─ AI   → layout com avatar + texto com loading state
       │         └─ if (isStreaming) AnimatedText else Text
       └─ TOOL_CALL → card com ícone diferente
```

**Caminho para COG=29:** cada nível de nesting soma peso extra. Uma função que teria MCC=5 se fosse flat pode ter COG=15 se for 3 níveis de nesting.

**Como refatorar:**
```kotlin
// Antes: um Composable fazendo tudo
@Composable
fun ChatMessageItem(message: ChatMessage) {
    when (message.type) {
        USER -> { /* layout complexo */ }
        AI   -> { /* layout diferente com estados */ }
        TOOL -> { /* layout com ícone */ }
    }
}

// Depois: delegação por tipo
@Composable
fun ChatMessageItem(message: ChatMessage) {
    when (message.type) {
        USER -> UserMessageItem(message)
        AI   -> AiMessageItem(message)
        TOOL -> ToolCallItem(message)
    }
}
```
Cada sub-composable fica com MCC 3–4 e COG < 10.

---

### 2. `sendMessage` — MCC 11, COG 10

**Arquivo:** `ChatViewModel.kt:70`

MCC e COG proporcionais indicam **branches flat**, não nesting. Típico de lógica de orquestração:

```kotlin
fun sendMessage(text: String) {
    if (text.isBlank()) return                    // +1
    if (!modelAvailable) { /* erro */ return }    // +1
    viewModelScope.launch {
        try {
            val result = useCase(text)
            when (result) {                        // +3 branches
                is FunctionCall -> handleFn(result)
                is Text         -> appendText(result)
                is Error        -> showError(result)
            }
        } catch (e: CancellationException) {       // +1
            throw e
        } catch (e: Exception) {                   // +1
            showError(e)
        }
    }
}
```

MCC 11 com COG 10: aceitável para o coordenador de uma feature de chat. O risco real seria se COG fosse > 20.

**Observação importante:** o bloco `catch (e: CancellationException) { throw e }` é obrigatório para cooperação de coroutines — ele adiciona +1 ao MCC mas não pode ser removido. Não é complexidade acidental.

---

### 3. `sendAgentMessage` — MCC 10, COG 10

**Arquivo:** `ChatRepositoryImpl.kt:24`

Função que processa a resposta em stream do Gemini e decide o que fazer com cada chunk. Complexidade essencial: a API do Gemini retorna `FunctionCall`, `Text`, ou estados de tool response — cada um precisa de um caminho diferente.

---

### 4. `HomeContent` — MCC 8, COG 5

**Arquivo:** `HomeScreen.kt:158`

MCC moderado com COG baixo (5) — muitos branches mas todos no mesmo nível. Típico de `when` plano para estados de UI:

```kotlin
when {
    isLoading    -> LoadingState()
    isEmpty      -> EmptyState()
    hasError     -> ErrorState()
    else         -> CharacterGrid()
}
```

Esse padrão tem MCC alto mas é fácil de ler. **Não refatorar.**

---

## Padrões de alta complexidade em Compose

### Composables com `when` por estado de UI

```kotlin
// MCC ~6, COG ~3 — normal e aceitável
@Composable
fun ScreenContent(uiState: ScreenUiState) {
    when (uiState) {
        is Loading -> LoadingIndicator()
        is Error   -> ErrorMessage(uiState.message)
        is Empty   -> EmptyState()
        is Success -> ContentList(uiState.items)
    }
}
```

### Composables com múltiplos estados visuais

```kotlin
// MCC ~12, COG ~25 — candidato a extração de sub-composables
@Composable
fun ItemCard(item: Item, isSelected: Boolean, isHighlighted: Boolean) {
    val color = when {
        isSelected    -> selectedColor    // +1
        isHighlighted -> highlightColor   // +1
        else          -> defaultColor
    }
    if (item.hasImage) {                  // +1
        if (item.imageLoaded) {           // +2 (nesting)
            // render
        }
    }
}
```

---

## Complexidade acidental vs. essencial

Nem toda complexidade alta deve ser refatorada.

| Tipo | Exemplo | Ação |
|------|---------|------|
| **Essencial** | `when` de estados de UI (Loading/Error/Success/Empty) | Manter |
| **Essencial** | `catch (CancellationException)` em coroutines | Manter |
| **Essencial** | Parser/mapper com muitos campos | Extrair funções menores |
| **Acidental** | Composable renderizando 3 tipos diferentes | Extrair sub-composables |
| **Acidental** | ViewModel orquestrando E processando E validando | Extrair UseCases |
| **Acidental** | Condições aninhadas que poderiam ser Guard clauses | Flatten com early returns |

---

## Estratégias de refatoração

### Guard clauses (early return)

```kotlin
// Antes — MCC 5, COG 8
fun process(data: Data?): Result {
    if (data != null) {
        if (data.isValid) {
            if (!data.isEmpty) {
                return Result.Success(transform(data))
            }
        }
    }
    return Result.Error
}

// Depois — MCC 4, COG 3
fun process(data: Data?): Result {
    if (data == null) return Result.Error
    if (!data.isValid) return Result.Error
    if (data.isEmpty) return Result.Error
    return Result.Success(transform(data))
}
```

### Extração de Composables

```kotlin
// Antes — ChatMessageItem com MCC 12
@Composable fun ChatMessageItem(msg: Message) { when (msg.role) { ... } }

// Depois — MCC de cada função: 2–4
@Composable fun ChatMessageItem(msg: Message) {
    when (msg.role) {
        USER -> UserBubble(msg)
        AI   -> AiBubble(msg)
    }
}
@Composable fun UserBubble(msg: Message) { /* simples */ }
@Composable fun AiBubble(msg: Message) { /* simples */ }
```

### Extração para UseCase

Quando um ViewModel tem MCC > 15 por fazer lógica de negócio inline, mova para um UseCase:

```kotlin
// Antes — ViewModel com validação + transformação + decisão (MCC 14)
fun onSubmit(input: String) {
    if (input.length < 3) { ... }
    if (input.contains("[^a-z]".toRegex())) { ... }
    val cleaned = input.trim().lowercase()
    if (cached.contains(cleaned)) { ... }
    // ...
}

// Depois — ViewModel delegando (MCC 3), UseCase testável isoladamente
fun onSubmit(input: String) {
    when (val result = validateAndProcessUseCase(input)) {
        is Success -> updateState(result.value)
        is Error   -> showError(result.message)
    }
}
```

---

## Ferramentas do projeto

| Comando | O que faz |
|---------|-----------|
| `./gradlew complexityReport` | Tabela terminal: top 25 métodos por MCC |
| `./gradlew detektAll` | Relatório HTML completo com todos os findings |
| `./gradlew detekt` | Análise por módulo (mais rápido, integrado ao CI) |
| `./gradlew installGitHooks` | Instala pre-commit que roda Detekt antes de cada commit |

### Configurações relevantes

| Arquivo | Propósito |
|---------|-----------|
| `config/detekt/detekt.yml` | Regras de análise estática + threshold MCC=15 que bloqueia CI |
| `config/detekt/detekt-complexity.yml` | Config especial para o `complexityReport` — threshold=1 para capturar tudo |
| `build.gradle.kts` (raiz) | Tasks `detektAll`, `complexityReport`, `installGitHooks` |

---

## Integração com CI

O CI bloqueia PRs com MCC > 15 via Detekt. O `complexityReport` é uma ferramenta de análise local — não roda no CI porque imprime no terminal e não bloqueia nada.

Fluxo recomendado:
1. Antes de abrir PR: `./gradlew complexityReport` para identificar candidatos a refatoração
2. CI bloqueia automaticamente se algum método passar de MCC 15
3. Métodos entre 10–15: monitorar, refatorar na próxima oportunidade

---

## Referências

- [Detekt — CyclomaticComplexMethod](https://detekt.dev/docs/rules/complexity/#cyclomaticcomplexmethod)
- [Detekt — CognitiveComplexMethod](https://detekt.dev/docs/rules/complexity/#cognitivecomplexmethod)
- McCabe, T.J. (1976). "A Complexity Measure". IEEE Transactions on Software Engineering
- [CI/CD com Quality Gates](CI-CD-Quality-Gates) — como o Detekt está integrado ao pipeline
