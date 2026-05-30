# Core: Design System

O `:core:designsystem` é a biblioteca de UI compartilhada do app. Ele centraliza todas as decisões visuais — cores, tamanhos, animações, componentes — para que qualquer tela seja construída a partir dos mesmos blocos e mantenha uma identidade visual consistente.

**Regra de ouro:** nenhuma feature escreve cores ou tamanhos no código. Ela importa um token do design system. Isso garante que mudar o tema escuro, por exemplo, se propaga automaticamente para o app inteiro.

---

## Estrutura do módulo

```mermaid
graph TD
    subgraph tokens ["Tokens (valores atômicos)"]
        COLOR["ColorTokens\npaleta de cores"]
        SPACE["SpacingTokens\nespaçamentos"]
        TYPE["TypographyTokens\ntipografia"]
        SHAPE["ShapeTokens\nraios de borda"]
        ELEV["ElevationTokens\nnível de sombra"]
        ANIM["AnimationTokens\nduração e easing"]
    end

    subgraph theme ["Tema"]
        SCHEME["ColorScheme\ndark + light"]
        THEME["RickAndMortyTheme\nMaterialTheme configurado"]
    end

    subgraph components ["Componentes"]
        CARD["CardCharacter"]
        SKEL["CardCharacterSkeleton"]
        TOOLBAR["SearchToolbar"]
        BADGE["StatusBadge"]
        DIALOG["DialogError"]
        TB["Toolbar"]
    end

    subgraph animation ["Animações"]
        FADE["fadeSlideIn\nentrada de itens"]
        SHIM["shimmerEffect\nskeleton loading"]
    end

    COLOR --> SCHEME --> THEME
    SPACE --> COMPONENTS
    TYPE --> COMPONENTS
    SHAPE --> COMPONENTS
    ELEV --> COMPONENTS
    ANIM --> animation

    subgraph COMPONENTS [" "]
        CARD
        SKEL
        TOOLBAR
        BADGE
        DIALOG
        TB
    end
```

---

## Tokens

Tokens são os valores mais primitivos do design system. Em vez de escrever `Color(0xFF39FF14)` direto no código, o dev usa `MaterialTheme.colorScheme.primary` — que por sua vez vem do token.

### Cores

O app tem dois esquemas de cor: **dark** (padrão sci-fi) e **light** (azul claro). O sistema troca automaticamente conforme a configuração do dispositivo.

```mermaid
graph LR
    subgraph dark ["Tema Escuro"]
        D1["primary\n#39FF14 (verde neon)"]
        D2["secondary\n#00D9FF (ciano)"]
        D3["background\n#050E1A (azul profundo)"]
        D4["surface\n#0D1F35"]
        D5["error\n#FF4444"]
    end

    subgraph light ["Tema Claro"]
        L1["primary\n#0077B6 (azul)"]
        L2["secondary\n#00B4D8"]
        L3["background\n#F8FAFE"]
        L4["surface\n#FFFFFF"]
        L5["error\n#B00020"]
    end
```

### Espaçamento

Escala de espaçamento fixa em dp. Todas as margens, paddings e gaps do app usam esses valores:

| Token | Valor | Uso típico |
|-------|-------|-----------|
| `spacing2` | 2dp | Separadores finos |
| `spacing4` | 4dp | Gap entre elementos próximos |
| `spacing8` | 8dp | Padding interno de cards |
| `spacing16` | 16dp | Padding horizontal de telas |
| `spacing24` | 24dp | Espaço entre seções |
| `spacing32` | 32dp | Padding de telas grandes |
| `spacing64` | 64dp | Altura de elementos de destaque |

### Tipografia

| Estilo | Tamanho | Peso | Onde é usado |
|--------|---------|------|-------------|
| `displayLarge` | 32sp | Bold | Títulos de destaque |
| `headlineMedium` | 24sp | SemiBold | Título da SearchToolbar |
| `bodyLarge` | 16sp | Normal | Nome do personagem no card |
| `labelSmall` | 12sp | Medium | Espécie, localização, badges |

### Elevação (sombra)

Material 3 usa elevação para criar hierarquia visual — superfícies mais altas ficam mais destacadas:

| Token | Valor | Onde é usado |
|-------|-------|-------------|
| `Level0` | 0dp | Cards sem sombra |
| `Level1` | 1dp | — |
| `Level2` | 3dp | SearchToolbar, ChatPortalBar |
| `Level3` | 6dp | — |
| `Level4` | 8dp | — |
| `Level5` | 12dp | — |

### Animações

Durações e easings padronizados para manter consistência de movimento em todo o app:

| Token | Valor | Uso |
|-------|-------|-----|
| `DurationShort` | 150ms | Transições rápidas |
| `DurationMedium` | 300ms | Transições padrão |
| `DurationLong` | 600ms | Transições complexas |
| `DurationEnter` | 300ms | Entrada de elementos |
| `StaggerDelay` | 30ms | Delay entre itens de lista |
| `StaggerMaxDelay` | 150ms | Limite máximo de stagger |
| `DefaultEasing` | EaseInOut | Movimento geral |
| `EasingEnter` | EaseOut | Entrada de itens |

---

## Tema

O `RickAndMortyTheme` é um wrapper do `MaterialTheme` do Jetpack Compose. Toda tela do app é envolvida por ele:

```
RickAndMortyTheme
  └── MaterialTheme(colorScheme, typography)
        └── conteúdo da tela
```

Ao chamar `MaterialTheme.colorScheme.primary` em qualquer Composable dentro do tema, o valor correto (dark ou light) é retornado automaticamente — sem nenhum `if`.

---

## Animações

### `fadeSlideIn` — entrada de itens em lista

Cada card da lista entra com uma animação combinada de **fade** (opacidade 0→1) + **slide** (desloca 48dp pra cima). Em listas, cada item tem um delay escalonado (stagger) para criar efeito cascata.

```mermaid
sequenceDiagram
    participant Item0 as Card índice 0
    participant Item1 as Card índice 1
    participant Item2 as Card índice 2

    Note over Item0: delay 0ms → aparece
    Note over Item1: delay 30ms → aparece
    Note over Item2: delay 60ms → aparece
```

O slide usa física de **spring** (mola) — o Material 3 Expressive recomenda spring para movimento espacial pois parece mais natural que uma curva de tempo fixa. O fade usa `tween` porque springs não funcionam bem para opacidade.

### `shimmerEffect` — skeleton loading

Enquanto os dados carregam, os cards mostram um placeholder animado com brilho deslizando da esquerda para a direita. É um `LinearGradient` que se move ao longo da largura do componente em loop infinito de 1200ms.

---

## Componentes

### `CardCharacter`

Card dos personagens na tela Home. Recebe imagem, nome, status, espécie e localização. Internamente usa:
- `Image` com `ContentScale.Crop` para a foto
- `StatusBadge` sobreposto no canto superior direito
- Textos com `TextOverflow.Ellipsis` para evitar quebra de layout
- `fillMaxWidth()` para adaptar ao grid de 2 colunas

### `CardCharacterSkeleton`

Versão placeholder do `CardCharacter` exibida durante carregamento. Tem a mesma estrutura do card real, mas os campos são substituídos por `Box` com `shimmerEffect`.

### `SearchToolbar`

Barra no topo da tela Home com título e campo de busca. Comportamento:
- Limpa o foco do teclado ao entrar na tela (via `LaunchedEffect + focusManager.clearFocus()`)
- O campo filtra os personagens em tempo real via `onQueryChange`
- Tem proteção para não executar o `clearFocus` em Preview do Android Studio (`LocalInspectionMode`)

### `StatusBadge`

Badge colorido com o status do personagem:

| Status | Cor |
|--------|-----|
| Alive | Verde `#2ECC71` |
| Dead | Vermelho `#E74C3C` |
| Unknown | Cinza |

### `DialogError`

Diálogo de erro com mensagem, botão de fechar e botão de tentar novamente. Usado nas telas de lista e detalhes quando a API falha.

### `Toolbar`

Barra de navegação simples com botão de voltar. Usada na tela de detalhes do personagem.