# Core: Navigation

O `:core:navigation` centraliza as definições de rotas do app. É um módulo pequeno e focado: qualquer feature ou tela que precise navegar para outro destino importa daqui, em vez de escrever strings de rota espalhadas pelo código.

---

## Por que centralizar as rotas?

Sem centralização, cada arquivo que navega precisa conhecer a string exata da rota do destino — `"detail/2"`, `"home?query=Beth"`, etc. Se uma rota mudar, é necessário atualizar todos os arquivos que a referenciam.

Com `NavDestination`, existe um único ponto de definição. Mudar uma rota significa mudar em um lugar só.

---

## Destinos disponíveis

```mermaid
graph LR
    HOME["Home\nrota: home?query={query}"]
    CHAT["Chat\nrota: chat"]
    DETAIL["Detail\nrota: detail/{itemId}"]

    HOME -->|onCharacterClick id| DETAIL
    HOME -->|onChatClick| CHAT
    CHAT -->|onNavigateToCharacter id| DETAIL
    CHAT -->|onSearchCharacters query| HOME
    DETAIL -->|onBackClick| HOME
    DETAIL -->|onBackClick| CHAT
```

---

## `NavDestination`

```kotlin
sealed class NavDestination(val route: String) {

    object Home : NavDestination("home") {
        const val routeWithQuery = "home?query={query}"
        fun createRoute(query: String) = "home?query=$query"
    }

    object Chat : NavDestination("chat")

    data class Detail(val itemId: String) : NavDestination("detail/{itemId}") {
        companion object {
            fun createRoute(itemId: String) = "detail/$itemId"
        }
    }
}
```

### Por que `Home` tem dois formatos de rota?

| Formato | Quando usar |
|---------|-------------|
| `Home.route` → `"home"` | Registrar o composable no `NavHost` e como destino de `popUpTo` |
| `Home.routeWithQuery` → `"home?query={query}"` | Declarar a rota com argumento opcional no `NavHost` |
| `Home.createRoute(query)` → `"home?query=Beth"` | Navegar passando um valor de busca |

O parâmetro `query` é **opcional** — tem `defaultValue = ""`. Isso permite que o Home funcione tanto com busca pré-aplicada (vindo do chat) quanto sem busca (entrada normal).

---

## Como a navegação funciona na prática

```mermaid
sequenceDiagram
    participant ChatScreen
    participant MainActivity
    participant NavController
    participant HomeScreen

    ChatScreen->>MainActivity: onSearchCharacters("Beth")
    MainActivity->>NavController: navigate("home?query=Beth") + popUpTo("home", inclusive=true)
    NavController->>HomeScreen: backStackEntry.arguments.getString("query") = "Beth"
    HomeScreen->>HomeScreen: query state = "Beth" → LaunchedEffect → filtra personagens
```

O `popUpTo("home") { inclusive = true }` garante que ao voltar do chat para o Home com busca, não fique uma entrada duplicada do Home na pilha de navegação.

---

## `Navigator` (interface)

O módulo também define uma interface `Navigator` para abstrair a navegação:

```kotlin
interface Navigator {
    fun navigateTo(destination: NavDestination)
    fun goBack()
}
```

Essa interface existe para permitir que ViewModels disparem navegação sem depender diretamente do `NavController` (que é um objeto de UI). Atualmente a navegação é feita via callbacks nas Screens — mas a interface está disponível caso o projeto evolua para um padrão de navegação centralizado no ViewModel.