# Core: Network

O `:core:network` configura a camada de comunicação HTTP do app. Ele cria o cliente Retrofit compartilhado que todas as features usam para fazer requisições à [Rick and Morty API](https://rickandmortyapi.com).

---

## O que este módulo faz

Em linguagem simples: é o "carteiro" do app. Toda vez que o app precisa buscar personagens, episódios ou qualquer dado do servidor, a requisição passa por aqui. O módulo cuida de:

1. Saber o endereço do servidor (`BASE_URL`)
2. Formatar as requisições e respostas (JSON ↔ objetos Kotlin)
3. Registrar no log o que vai e vem (para debug)
4. Tentar de novo automaticamente se o servidor falhar

---

## Estrutura

```mermaid
graph TD
    subgraph network [":core:network"]
        NC["NetworkClient\nsingleton Retrofit"]
        RI["ResilienceInterceptor\nretry + backoff"]
        LOG["HttpLoggingInterceptor\nlogs de requisição"]
        NR["NetworkResult\nsealed class de resultado"]
    end

    subgraph features ["Features"]
        HOME_API["RickAndMortyApiService\n:feature:home"]
        DETAIL_API["CharacterDetailsApiService\n:feature:character_details"]
        SEARCH_API["CharacterSearchApiService\n:feature:chat"]
    end

    NC --> HOME_API
    NC --> DETAIL_API
    NC --> SEARCH_API
    RI --> NC
    LOG --> NC
```

O `NetworkClient` expõe um único `Retrofit` singleton que é registrado no Koin pelo `networkModule` em `:app`. Cada feature pega esse singleton via injeção e cria sua própria interface de API:

```kotlin
// Em :app — Modules.kt
val networkModule = module {
    single<Retrofit> { NetworkClient.retrofit }
    single<RickAndMortyApiService> { get<Retrofit>().create(RickAndMortyApiService::class.java) }
}
```

---

## `NetworkClient`

Configura e expõe o `Retrofit` pronto para uso:

| Configuração | Valor | Por quê |
|--------------|-------|---------|
| `BASE_URL` | `https://rickandmortyapi.com/api/` | Endereço base da API pública do show |
| Conversor | `GsonConverterFactory` | Converte JSON automaticamente para data classes Kotlin |
| Logging | `HttpLoggingInterceptor` (BODY) | Registra headers e corpo de cada requisição no Logcat durante desenvolvimento |
| Resiliência | `ResilienceInterceptor` | Tenta novamente em caso de falha do servidor |

---

## `ResilienceInterceptor` — Retry com Exponential Backoff

Este interceptor protege o app contra instabilidades de rede e limites de taxa da API.

### O que é Exponential Backoff?

Quando uma requisição falha, em vez de tentar imediatamente de novo (o que pode sobrecarregar ainda mais o servidor), o app espera um tempo crescente entre as tentativas:

```mermaid
sequenceDiagram
    participant App
    participant API as Rick and Morty API

    App->>API: requisição
    API-->>App: 500 Server Error

    Note over App: espera 1s (tentativa 1)
    App->>API: tenta de novo
    API-->>App: 500 Server Error

    Note over App: espera 2s (tentativa 2)
    App->>API: tenta de novo
    API-->>App: 500 Server Error

    Note over App: espera 4s (tentativa 3)
    App->>API: tenta de novo
    API-->>App: 200 OK ✓
```

### Quando o retry é ativado?

| Código HTTP | Significado | Faz retry? |
|-------------|-------------|-----------|
| `429` | Too Many Requests (limite de requisições) | Sim |
| `500` | Internal Server Error | Sim |
| `503` | Service Unavailable | Sim |
| Outros `5xx` | Erros de servidor | Sim |
| `4xx` (exceto 429) | Erros do cliente | Não |
| `2xx` | Sucesso | Não precisa |

### Header `Retry-After`

Se o servidor responde com o header `Retry-After: 30`, significa "espere 30 segundos antes de tentar de novo". O `ResilienceInterceptor` respeita esse header e usa o valor informado pelo servidor em vez do backoff calculado.

### Configuração padrão

| Parâmetro | Valor | Significado |
|-----------|-------|-------------|
| `maxRetries` | 3 | Máximo de tentativas após a falha inicial |
| `initialDelay` | 1000ms | Espera na primeira tentativa |

Fórmula do backoff: `initialDelay × 2^tentativa` → 1s, 2s, 4s.

---

## `NetworkResult`

Sealed class que padroniza os possíveis estados de uma operação de rede:

```mermaid
stateDiagram-v2
    [*] --> Loading : requisição iniciada
    Loading --> Success : dados recebidos
    Loading --> Error : exceção / falha de rede
    Loading --> Empty : resposta vazia (lista vazia)
    Loading --> Unauthorized : HTTP 401
```

| Estado | Quando ocorre |
|--------|---------------|
| `Loading` | Requisição em andamento |
| `Success<T>` | Dados recebidos com sucesso, carrega o dado tipado |
| `Error` | Exceção lançada (rede, timeout, parse) |
| `Empty` | Requisição bem-sucedida mas sem dados |
| `Unauthorized` | Token inválido ou sessão expirada (HTTP 401) |

Usar uma sealed class em vez de tratar exceções diretamente nas features permite que cada tela reaja a cada estado de forma explícita, sem `try/catch` espalhados pelo código.