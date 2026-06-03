# Acessibilidade — WCAG 2.1 AA

O app implementa conformidade **WCAG 2.1 nível AA** em todos os módulos de UI. As correções cobrem TalkBack, contraste de cores, semântica de componentes e anúncio de estados dinâmicos — sem alterar o layout visual para o usuário com visão.

---

## O que é WCAG 2.1 AA?

WCAG (Web Content Accessibility Guidelines) é o padrão internacional de acessibilidade. O nível AA é o requisito mínimo aceito por lojas de apps e legislações de acessibilidade. Os critérios relevantes para apps Android são:

| Critério | Requisito |
|---|---|
| **1.4.3 Contraste mínimo** | Texto normal ≥ 4.5:1, texto grande ≥ 3:1 |
| **1.3.1 Info e relacionamentos** | Estrutura semântica comunicada ao leitor de tela |
| **4.1.2 Nome, função, valor** | Componentes interativos têm nome e role acessíveis |
| **4.1.3 Mensagens de status** | Mudanças de estado são anunciadas sem mover o foco |

---

## Problemas corrigidos

### Design System (`core/designsystem`)

#### `CardCharacter` — semântica do card clicável

**Problema:** O `Card` não tinha role nem `contentDescription`. O TalkBack lia cada `Text` filho separado — "Rick Sanchez", depois "Human", depois "Earth C-137" — sem indicar que o card era interativo.

**Correção:**
```kotlin
val clickLabel = stringResource(R.string.card_character_click_label, name)
Card(
    modifier = modifier
        .semantics(mergeDescendants = true) {
            role = Role.Button
            contentDescription = clickLabel  // "Ver detalhes de Rick Sanchez"
        }
        .clickable(onClickLabel = clickLabel) { onClick() }
)
```

`mergeDescendants = true` faz com que o TalkBack trate o card inteiro como um único elemento, lendo o `contentDescription` em vez dos textos filhos separados.

---

#### `CardCharacter` — contraste do texto auxiliar

**Problema:** `onSurface.copy(alpha = 0.55f)` em fundo branco resulta em `#898989`, contraste ≈ 3.8:1 — abaixo do mínimo AA de 4.5:1.

**Correção:** Elevado para `alpha = 0.70f` → `#767676`, contraste ≈ 4.5:1.

---

#### `StatusBadge` — contraste das cores de status

**Problema:** As cores originais não atingiam 4.5:1 com texto branco:

| Status | Cor original | Contraste | Cor corrigida | Contraste |
|---|---|---|---|---|
| Alive | `#2ECC71` | ~2.3:1 ❌ | `#1E8449` | ~4.6:1 ✅ |
| Dead | `#E74C3C` | ~3.6:1 ❌ | `#A93226` | ~6.1:1 ✅ |
| Unknown | `#9E9E9E` | ~2.8:1 ❌ | `#616161` | ~4.6:1 ✅ |

**Correção:** Tokens adicionados em `ColorTokens`:
```kotlin
val StatusAlive   = Color(0xFF1E8449)
val StatusDead    = Color(0xFFA93226)
val StatusUnknown = Color(0xFF616161)

val OnStatusAlive   = Color(0xFFFFFFFF)
val OnStatusDead    = Color(0xFFFFFFFF)
val OnStatusUnknown = Color(0xFFFFFFFF)
```

O `StatusBadge` usa par `(backgroundColor, textColor)` via destructuring:
```kotlin
val (backgroundColor, textColor) = when (status.lowercase()) {
    "alive" -> ColorTokens.StatusAlive to ColorTokens.OnStatusAlive
    "dead"  -> ColorTokens.StatusDead  to ColorTokens.OnStatusDead
    else    -> ColorTokens.StatusUnknown to ColorTokens.OnStatusUnknown
}
```

---

#### `Toolbar` — contentDescription hardcoded

**Problema:** `contentDescription = "Voltar"` era string literal — não localizável.

**Correção:** `stringResource(R.string.toolbar_back_content_description)`

---

#### `SearchToolbar` — campo sem label e contraste baixo

**Problema:**
1. `OutlinedTextField` sem `label` → TalkBack anunciava só o conteúdo digitado, sem identificar o campo
2. `alpha = 0.45f` no placeholder → contraste ≈ 3.3:1, abaixo do mínimo AA
3. Strings de placeholder e label hardcoded

**Correção:**
```kotlin
OutlinedTextField(
    label = { Text(text = stringResource(R.string.search_toolbar_label)) },
    placeholder = {
        Text(
            text = stringResource(R.string.search_toolbar_placeholder),
            color = MaterialTheme.colorScheme.onSurface.copy(alpha = 0.60f)  // era 0.45f
        )
    },
    ...
)
```

---

### Feature: Home (`feature/home`)

#### `HomeScreen` — botão de chat sem descrição garantida

**Problema:** `Surface(onClick = onClick)` sem `contentDescription` explícito. O TalkBack pode ou não inferir o texto do filho dependendo do merge de semântica.

**Correção:**
```kotlin
val chatButtonDesc = stringResource(R.string.home_chat_button_description)
Surface(
    modifier = Modifier.semantics { contentDescription = chatButtonDesc },
    ...
)
```

---

#### `HomeScreen` — loading skeleton sem anúncio

**Problema:** Os 6 skeletons de loading não comunicavam ao TalkBack que a lista estava carregando.

**Correção:**
```kotlin
val loadingDesc = stringResource(R.string.home_loading_description)
LazyVerticalGrid(
    modifier = modifier.semantics(mergeDescendants = true) {
        contentDescription = loadingDesc  // "Carregando personagens"
    }
)
```

---

### Feature: Character Details (`feature/character_details`)

#### Botão Voltar — string hardcoded

Corrigido para `stringResource(DesignSystemR.string.toolbar_back_content_description)`.

#### Toolbar de scroll — nome duplicado

**Problema:** O `Text(character.name)` no toolbar colapsável tem `alpha = toolbarFraction` mas o TalkBack ainda lê o nome duas vezes (hero + toolbar), mesmo quando o toolbar é invisível.

**Correção:**
```kotlin
Text(
    text = character.name,
    modifier = Modifier
        .alpha(toolbarFraction)
        .semantics { if (toolbarFraction < 0.5f) hideFromAccessibility() }
)
```

#### `DetailItem` — labels e valores separados

**Problema:** "Status" e "Alive" eram dois `Text` separados. TalkBack lia com pausa: "Status... Alive".

**Correção:** `Modifier.semantics(mergeDescendants = true) {}` no `Row` do `DetailItem`.

#### `CircularProgressIndicator` sem descrição

```kotlin
CircularProgressIndicator(
    modifier = Modifier.semantics {
        contentDescription = stringResource(R.string.loading_content_description)
    }
)
```

#### Estado de erro sem live region

```kotlin
Text(
    text = state.message,
    modifier = Modifier.semantics { liveRegion = LiveRegionMode.Assertive }
)
```

`LiveRegionMode.Assertive` faz o TalkBack interromper o que estiver lendo e anunciar o erro imediatamente.

---

### Feature: Chat (`feature/chat`)

#### Mensagens sem identificação de remetente

**Problema:** O TalkBack lia só o texto da mensagem, sem indicar quem enviou.

**Correção:**
```kotlin
val senderLabel = if (isUser) stringResource(R.string.chat_sender_user)
                  else stringResource(R.string.chat_sender_ai)
val typingDesc  = stringResource(R.string.chat_ai_typing_description)
val bubbleDesc  = if (message.isStreaming && message.text.isEmpty()) typingDesc
                  else "$senderLabel: ${message.text}"

Surface(
    modifier = Modifier.semantics { contentDescription = bubbleDesc }
)
```

TalkBack lê: *"Você: oi Rick"* ou *"Rick AI: Wubba lubba dub dub!"*

#### TypingIndicator sem anúncio de estado

**Problema:** Quando a IA estava processando, o `TypingIndicator` dentro do `IconButton` não tinha descrição acessível.

**Correção:** Colocar a descrição nos filhos do `IconButton` (não no modifier externo, que é ignorado pelo merge boundary do botão):
```kotlin
IconButton(onClick = onSend, enabled = isEnabled && inputText.isNotBlank()) {
    if (!isEnabled) {
        Box(modifier = Modifier.semantics { contentDescription = aiTypingDesc }) {
            TypingIndicator(color = MaterialTheme.colorScheme.primary)
        }
    } else {
        Icon(imageVector = Icons.Default.Send, contentDescription = sendDesc, ...)
    }
}
```

#### `ModelUnavailableContent` sem live region

```kotlin
Column(
    modifier = Modifier.semantics { liveRegion = LiveRegionMode.Polite }
)
```

`LiveRegionMode.Polite` anuncia a mudança de estado quando o TalkBack termina o que está lendo.

---

## Strings adicionadas

| Chave | Valor | Módulo |
|---|---|---|
| `toolbar_back_content_description` | "Voltar" | `:core:designsystem` |
| `card_character_location_label` | "Localização" | `:core:designsystem` |
| `card_character_click_label` | "Ver detalhes de %1$s" | `:core:designsystem` |
| `search_toolbar_label` | "Buscar personagem" | `:core:designsystem` |
| `search_toolbar_placeholder` | "Buscar personagem..." | `:core:designsystem` |
| `loading_content_description` | "Carregando" | `:core:designsystem` |
| `home_loading_description` | "Carregando personagens" | `:feature:home` |
| `home_chat_button_description` | "Abrir chat com Rick AI" | `:feature:home` |
| `chat_ai_typing_description` | "Rick AI está digitando" | `:feature:chat` |
| `chat_sender_user` | "Você" | `:feature:chat` |
| `chat_sender_ai` | "Rick AI" | `:feature:chat` |

---

## Testes de acessibilidade

Os testes de acessibilidade seguem o mesmo padrão Robolectric do projeto. Veja [Testes de UI](Testes-de-UI) para a configuração.

### `CardCharacterTest` — role e contentDescription

```kotlin
@Test
fun `GIVEN card WHEN rendered THEN node has role Button`() {
    composeTestRule.setContent { CardCharacter(painter = ..., name = "Rick Sanchez", ...) }
    val hasButtonRole = SemanticsMatcher("has Role Button") {
        it.config.contains(SemanticsProperties.Role) &&
        it.config[SemanticsProperties.Role] == Role.Button
    }
    composeTestRule.onNode(hasButtonRole).assertExists()
}

@Test
fun `GIVEN card WHEN rendered THEN card has merged content description`() {
    composeTestRule.setContent { CardCharacter(painter = ..., name = "Rick Sanchez", ...) }
    composeTestRule.onNode(hasContentDescription("Rick Sanchez", substring = true)).assertExists()
}
```

### `HomeScreenTest` — loading com descrição

```kotlin
@Test
fun `GIVEN loading state WHEN rendered THEN loading grid has content description`() {
    composeTestRule.setContent {
        RickAndMortyTheme { LoadingContent() }
    }
    composeTestRule.onNode(
        hasContentDescription("Carregando personagens", substring = true)
    ).assertExists()
}
```

### `ChatScreenTest` — remetente e typing

```kotlin
@Test
fun `GIVEN ai typing WHEN rendered THEN send button area has typing description`() {
    ...
    composeTestRule.onNode(
        hasContentDescription("Rick AI está digitando", substring = true)
    ).assertExists()
}

@Test
fun `GIVEN user message WHEN rendered THEN bubble has sender prefix`() {
    ...
    composeTestRule.onNode(
        hasContentDescription("Você: Olá Rick", substring = true)
    ).assertExists()
}
```

### Executar os testes

```bash
./gradlew :core:designsystem:testDebugUnitTest \
          :feature:home:testDebugUnitTest \
          :feature:character_details:testDebugUnitTest \
          :feature:chat:testDebugUnitTest
```

---

## Como testar manualmente com TalkBack

1. **Ativar:** Configurações → Acessibilidade → TalkBack (ou segurar Vol+ e Vol− por 3 segundos)
2. **Navegar:** deslizar direita/esquerda com 1 dedo entre elementos; 2 toques para ativar
3. **Fluxo a verificar:**
   - Home → card anunciado como botão com nome do personagem
   - Badge de status lido com a cor correta (não apenas "Alive")
   - Botão de chat anunciado como "Abrir chat com Rick AI"
   - Skeleton de loading anunciado como "Carregando personagens"
   - Details → itens de detalhe lidos como par (ex: "Status: Alive")
   - Chat → mensagens lidas com remetente ("Você: ..." / "Rick AI: ...")
   - Chat → quando IA processa, área do botão diz "Rick AI está digitando"