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

## `NetworkResult` — Response Monad

Sealed class que padroniza os possíveis estados de uma operação de rede. O padrão seguido é o **Response Monad**: cada chamada de rede retorna um tipo que representa de forma explícita todos os desfechos possíveis — sucesso, erro de negócio, erro de infraestrutura — sem que o chamador precise tratar exceções.

```mermaid
stateDiagram-v2
    [*] --> Loading : requisição iniciada
    Loading --> Success : 2xx com body
    Loading --> Empty : 2xx sem body (null)
    Loading --> BusinessError : 4xx com body
    Loading --> Unauthorized : HTTP 401
    Loading --> NetworkError : 5xx / timeout / IOException
```

| Estado | Quando ocorre | Carrega |
|--------|---------------|---------|
| `Loading` | Requisição em andamento (gerenciado pelo ViewModel) | — |
| `Success<T>` | 2xx com body não-nulo | `ResponseEnvelope<T>` com `data` e `headers` |
| `Empty` | 2xx com body nulo | — |
| `BusinessError` | 4xx com body (ex: 404, 409, 422) | `code: Int`, `message: String` |
| `NetworkError` | 5xx, timeout, `IOException` | `exception: Throwable` |
| `Unauthorized` | HTTP 401 | — |

---

## Por que separar `BusinessError` de `NetworkError`?

Antes dessa separação, qualquer falha HTTP caía no mesmo `Error(exception: Throwable)`. Isso forçava cada feature a inspecionar o código HTTP dentro da UI:

```kotlin
// Antes — lógica de protocolo HTTP vazando para o ViewModel
is NetworkResult.Error -> {
    val code = (result.exception as? HttpException)?.code()
    if (code == 404) { ... } else { ... }
}
```

Com a separação explícita, cada camada faz só o que é sua responsabilidade:

```kotlin
// Depois — a sealed class carrega a semântica
is NetworkResult.BusinessError -> {
    // erro previsto, tratável — mostrar mensagem ao usuário
    _uiState.value = UiState.Error("Erro ${result.code}: ${result.message}")
}
is NetworkResult.NetworkError -> {
    // erro imprevisível — fallback genérico, talvez retry
    _uiState.value = UiState.Error("Sem conexão")
}
```

| Tipo de erro | Quem deve tratar | Como |
|---|---|---|
| `BusinessError` (4xx) | Cada feature, de forma específica | Exibir mensagem de negócio |
| `NetworkError` (5xx, IO) | Tratamento genérico | "Sem conexão", retry |
| `Unauthorized` (401) | Camada de navegação | Logout global |

---

## `ResponseEnvelope<T>` — headers junto com o dado

O Retrofit, por padrão, descarta o envelope HTTP e entrega apenas o body (`T`). Isso significa que informações importantes dos headers de resposta — `X-Request-Id` para rastreamento, `X-RateLimit-Remaining` para backoff, `Retry-After` para espera — chegam ao repositório e são descartadas silenciosamente.

`ResponseEnvelope<T>` resolve isso: `Success` carrega os dois juntos.

```kotlin
data class ResponseEnvelope<T>(
    val data: T,
    val headers: okhttp3.Headers
)
```

Acesso no ViewModel:

```kotlin
is NetworkResult.Success -> {
    val character = result.data              // acesso direto ao dado
    val traceId = result.envelope.headers["X-Request-Id"]  // header disponível quando necessário
}
```

A propriedade `result.data` funciona via extension property — compatibilidade total com code existente, sem necessidade de migração forçada.

---

## `safeApiCall` — a borda da camada de dados

`safeApiCall` é o único lugar do app que contém `try/catch`. Ele envolve qualquer chamada Retrofit e converte o resultado em `NetworkResult<T>`:

```kotlin
// Repositório — único ponto de uso de safeApiCall
override suspend fun getCharacterDetails(id: Int): NetworkResult<CharacterDetailsDomain> =
    safeApiCall { dataSource.getCharacterDetails(id) }
        .mapSuccess { CharacterDetailsMapper.toDomain(it) }
```

**Regra:** `safeApiCall` fica exclusivamente nos repositórios. DataSources e UseCases nunca tratam exceções — eles apenas lançam ou propagam.

### `mapSuccess` — transformação sem quebrar o envelope

Ao converter DTO → Domain, precisamos transformar o dado sem perder os headers. `mapSuccess` faz isso:

```kotlin
fun <T, R> NetworkResult<T>.mapSuccess(transform: (T) -> R): NetworkResult<R>
```

Se o resultado for `Success`, aplica `transform` e preserva os headers. Qualquer outro estado passa direto sem modificação.

---

## Fluxo completo de uma requisição

```mermaid
sequenceDiagram
    participant VM as ViewModel
    participant UC as UseCase
    participant Repo as Repository
    participant DS as DataSource
    participant API as Retrofit API

    VM->>UC: invoke(id)
    UC->>Repo: getCharacterDetails(id)
    Repo->>DS: getCharacterDetails(id)
    DS->>API: GET /character/{id} → Response<T>
    API-->>DS: Response(200, body, headers)
    DS-->>Repo: Response<CharacterDetailsData>
    Note over Repo: safeApiCall + mapSuccess
    Repo-->>UC: NetworkResult.Success(envelope)
    UC-->>VM: NetworkResult.Success(envelope)
    Note over VM: when(result) { is Success, BusinessError, NetworkError, Unauthorized }
```