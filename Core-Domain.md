# Core: Domain — UseCase e DomainResult

O módulo `:core:domain` estabelece o contrato central da arquitetura Clean: define como os casos de uso são declarados, executados e observados, e como os resultados trafegam entre as camadas sem que a camada de domínio conheça nada sobre rede, banco de dados ou qualquer framework.

---

## Por que um módulo de domínio separado?

Antes deste módulo, os repositórios retornavam `NetworkResult<T>` diretamente para as ViewModels. Isso criava um acoplamento indesejado: a camada de apresentação precisava importar tipos de rede para lidar com erros. Qualquer mudança no cliente HTTP poderia vazar para a UI.

O `:core:domain` resolve isso em duas frentes:

1. **`DomainResult<T>`** — tipo puro que representa o resultado de qualquer operação, sem depender de Retrofit, OkHttp ou qualquer outra lib
2. **`ObservableUseCase`** — contrato de execução com hook de observabilidade embutido, sem que a feature saiba que está sendo monitorada

---

## Visão Geral

```mermaid
graph TD
    subgraph core_domain [":core:domain"]
        UC["UseCase&lt;P, T&gt;\ninterface"]
        OUC["ObservableUseCase&lt;P, T&gt;\nabstract class"]
        UO["UseCaseObserver\ninterface"]
        NOOP["NoOpUseCaseObserver\nobject"]
        DR["DomainResult&lt;T&gt;\nsealed class"]
    end

    subgraph core_network [":core:network"]
        NR["NetworkResult&lt;T&gt;"]
        TD["toDomain()\nextension fun"]
    end

    subgraph core_analytics [":core:analytics"]
        AUO["AnalyticsUseCaseObserver\nimpl de UseCaseObserver"]
    end

    subgraph feature [":feature:*"]
        REPO["Repository\ninterface"]
        REPOIMPL["RepositoryImpl\ndata layer"]
        CUC["GetXxxUseCase\nextends ObservableUseCase"]
        VM["ViewModel"]
    end

    OUC -->|implementa| UC
    NOOP -->|implementa| UO
    AUO -->|implementa| UO
    OUC -->|usa| UO
    OUC -->|retorna| DR
    NR -->|toDomain| DR
    REPOIMPL -->|retorna| DR
    CUC -->|extends| OUC
    CUC -->|chama| REPO
    VM -->|chama invoke| CUC
    VM -->|recebe| DR
```

---

## DomainResult

Sealed class que representa todos os estados possíveis de uma operação de domínio:

```kotlin
sealed class DomainResult<out T> {
    data class Success<T>(val data: T)                         : DomainResult<T>()
    data class Error(val message: String, val code: Int? = null) : DomainResult<Nothing>()
    object Unauthorized                                        : DomainResult<Nothing>()
    object Empty                                               : DomainResult<Nothing>()
    object Loading                                             : DomainResult<Nothing>()
}
```

| Subtipo | Quando usar |
|---------|-------------|
| `Success<T>` | Operação concluída com dados |
| `Error` | Falha com mensagem e código HTTP opcional |
| `Unauthorized` | Resposta 401 — sessão expirada |
| `Empty` | Operação concluída mas sem conteúdo (ex: lista vazia intencional) |
| `Loading` | Estado transitório — raramente retornado por use cases, mais usado em StateFlow da ViewModel |

### Conversão de NetworkResult → DomainResult

A conversão acontece na camada de dados, via extensão em `:core:network`:

```kotlin
fun <T> NetworkResult<T>.toDomain(): DomainResult<T> = when (this) {
    is NetworkResult.Success       -> DomainResult.Success(data)
    is NetworkResult.BusinessError -> DomainResult.Error(message, code)
    is NetworkResult.NetworkError  -> DomainResult.Error(exception.message ?: "Erro de rede")
    is NetworkResult.Unauthorized  -> DomainResult.Unauthorized
    is NetworkResult.Empty         -> DomainResult.Empty
    is NetworkResult.Loading       -> DomainResult.Loading
}
```

**Regra:** nenhum `NetworkResult` deve aparecer acima do repositório. A ViewModel só conhece `DomainResult`.

---

## UseCase e ObservableUseCase

### Contrato base

```kotlin
interface UseCase<in P, out T> {
    suspend operator fun invoke(params: P): DomainResult<T>
}
```

### Implementação abstrata com observabilidade

```kotlin
abstract class ObservableUseCase<in P, out T>(
    private val observer: UseCaseObserver = NoOpUseCaseObserver
) : UseCase<P, T> {

    protected abstract suspend fun execute(params: P): DomainResult<T>

    final override suspend operator fun invoke(params: P): DomainResult<T> {
        val name = this::class.simpleName ?: "UnknownUseCase"
        val mark = TimeSource.Monotonic.markNow()
        observer.onStart(name)
        return execute(params).also { result ->
            observer.onComplete(name, result, mark.elapsedNow().inWholeMilliseconds)
        }
    }
}
```

O `invoke` é `final`: **nenhuma subclasse pode sobrescrever o fluxo de observabilidade**. A feature só implementa `execute()`.

O `NoOpUseCaseObserver` é o default — sem overhead quando o observer não é injetado:

```kotlin
object NoOpUseCaseObserver : UseCaseObserver {
    override fun onStart(useCaseName: String) = Unit
    override fun onComplete(useCaseName: String, outcome: DomainResult<*>, durationMs: Long) = Unit
}
```

---

## Criando um UseCase passo a passo

### 1. Interface do repositório (camada de domínio)

```kotlin
// feature/xxx/domain/repository/CharacterDetailsRepository.kt
interface CharacterDetailsRepository {
    suspend fun getCharacterDetails(id: Int): DomainResult<CharacterDetailsDomain>
}
```

### 2. Implementação do repositório (camada de dados)

```kotlin
// feature/xxx/data/repository/CharacterDetailsRepositoryImpl.kt
class CharacterDetailsRepositoryImpl(
    private val dataSource: CharacterDetailsDataSource
) : CharacterDetailsRepository {

    override suspend fun getCharacterDetails(id: Int): DomainResult<CharacterDetailsDomain> =
        safeApiCall { dataSource.getCharacterDetails(id) }
            .mapSuccess { CharacterDetailsMapper.toDomain(it) }
            .toDomain()
}
```

### 3. UseCase

```kotlin
// feature/xxx/domain/usecase/GetCharacterDetailsUseCase.kt
class GetCharacterDetailsUseCase(
    private val repository: CharacterDetailsRepository,
    observer: UseCaseObserver = NoOpUseCaseObserver
) : ObservableUseCase<Int, CharacterDetailsDomain>(observer) {

    override suspend fun execute(params: Int): DomainResult<CharacterDetailsDomain> =
        repository.getCharacterDetails(params)
}
```

### 4. ViewModel

```kotlin
class CharacterDetailsViewModel(
    private val getCharacterDetailsUseCase: GetCharacterDetailsUseCase,
    private val performance: PerformanceTracker,
    // ...
) : ViewModel() {

    fun load(id: Int) {
        viewModelScope.launch {
            when (val result = getCharacterDetailsUseCase(id)) {
                is DomainResult.Success      -> showCharacter(result.data)
                is DomainResult.Error        -> showError(result.message)
                is DomainResult.Unauthorized -> navigateToLogin()
                else                         -> showGenericError()
            }
        }
    }
}
```

### 5. Módulo Koin

```kotlin
val characterDetailsModule = module {
    factory<CharacterDetailsRepository> { CharacterDetailsRepositoryImpl(get()) }
    factory { GetCharacterDetailsUseCase(get(), get()) }  // get() injeta UseCaseObserver
    viewModel { CharacterDetailsViewModel(get(), get(), /* ... */) }
}
```

O segundo `get()` em `GetCharacterDetailsUseCase(get(), get())` resolve o `UseCaseObserver` registrado no `analyticsModule` — automaticamente, sem configuração extra na feature.

---

## Observabilidade automática

O `AnalyticsUseCaseObserver` em `:core:analytics` implementa `UseCaseObserver` e é registrado como `single` no Koin:

```kotlin
// analyticsModule
single<UseCaseObserver> { AnalyticsUseCaseObserver(get(), get()) }
```

Para cada invocação ele:
1. Chama `performance.startTrace(useCaseName)` — inicia trace com o nome da classe
2. Chama `performance.stopTrace(useCaseName)` ao finalizar
3. Envia um `UseCaseEvent` para `AnalyticsTracker` com `outcome` e `durationMs`

| outcome | condição |
|---------|----------|
| `success` | `DomainResult.Success` |
| `error` | `DomainResult.Error` (inclui `error_code` se `code != null`) |
| `unauthorized` | `DomainResult.Unauthorized` |
| `empty` | `DomainResult.Empty` |
| — | `DomainResult.Loading` — ignorado, sem evento |

Saída no Logcat durante uma sessão real:

```
I/Performance: [PERF] GetCharacterDetailsUseCase: 75ms
I/Analytics:  [EVENT] use_case_completed | use_case=GetCharacterDetailsUseCase | outcome=success | duration_ms=75
I/Performance: [PERF] GetEpisodesUseCase: 177ms
I/Analytics:  [EVENT] use_case_completed | use_case=GetEpisodesUseCase | outcome=success | duration_ms=177
```

### Traces adicionais na ViewModel

Para operações que orquestram múltiplos use cases ou têm semântica de negócio específica, injete `PerformanceTracker` na ViewModel e nomeie a trace com `feature_operação`:

```kotlin
performance.startTrace("episodes_fetch")
when (val result = getEpisodesUseCase(ids)) {
    is DomainResult.Success -> {
        performance.stopTrace("episodes_fetch")
        // atualiza UI
    }
    is DomainResult.Error -> {
        performance.stopTrace("episodes_fetch")
        // mostra erro
    }
    else -> {
        performance.stopTrace("episodes_fetch")
    }
}
```

> Chame sempre `stopTrace` em **todos** os branches — incluindo `else` — para evitar traces que nunca fecham.

---

## Testando

### UseCase

Mocka o repositório, verifica que o resultado passa sem transformação:

```kotlin
class GetCharacterDetailsUseCaseTest {

    private val repository: CharacterDetailsRepository = mockk()
    private val useCase = GetCharacterDetailsUseCase(repository) // NoOp observer

    @Test
    fun `GIVEN id WHEN invoke THEN returns Success`() = runTest {
        coEvery { repository.getCharacterDetails(1) } returns DomainResult.Success(fakeCharacter)

        val result = useCase(1)

        assertTrue(result is DomainResult.Success)
        assertEquals(fakeCharacter, (result as DomainResult.Success).data)
    }
}
```

O `UseCaseObserver` **não é testado aqui** — tem cobertura própria em `AnalyticsUseCaseObserverTest`.

### ViewModel

Mocka o use case diretamente com `DomainResult` — nunca com `NetworkResult`:

```kotlin
coEvery { getCharacterDetailsUseCase(id) } returns DomainResult.Success(fakeCharacter)
coEvery { getCharacterDetailsUseCase(id) } returns DomainResult.Error("not found", 404)
coEvery { getCharacterDetailsUseCase(id) } returns DomainResult.Unauthorized
```

### Repositório

Testa a conversão `NetworkResult → DomainResult`:

```kotlin
@Test
fun `GIVEN 404 WHEN getCharacterDetails THEN returns Error with code`() = runTest {
    coEvery { dataSource.getCharacterDetails(any()) } returns Response.error(404, ...)

    val result = repository.getCharacterDetails(99)

    assertTrue(result is DomainResult.Error)
    assertEquals(404, (result as DomainResult.Error).code)
}
```

---

## Checklist para um novo UseCase

- [ ] Interface do repositório retorna `DomainResult<T>` (não `NetworkResult`)
- [ ] `RepositoryImpl` termina com `.toDomain()`
- [ ] UseCase estende `ObservableUseCase` com `observer: UseCaseObserver = NoOpUseCaseObserver`
- [ ] DI passa `get()` para o `observer` no módulo Koin
- [ ] ViewModel usa `when (val result = useCase(params))` com todos os subtipos cobertos
- [ ] `stopTrace` chamado em todos os branches se usar `PerformanceTracker` manualmente
- [ ] Testes do repositório usam `DomainResult` nas asserções
- [ ] Testes do use case usam `DomainResult` nos mocks do repositório
- [ ] Testes da ViewModel usam `DomainResult` nos mocks do use case

---

## Decisões Arquiteturais

| ADR | Decisão |
|-----|---------|
| [ADR-025](./../blob/master/.claude/adrs/ADR-025-response-monad-network.md) | `NetworkResult.toDomain()` em `:core:network` — conversão na camada de dados |
| [ADR-026](./../blob/master/.claude/adrs/ADR-026-domain-result-separation.md) | `DomainResult` separado do network — domínio puro sem deps de rede |
| [ADR-027](./../blob/master/.claude/adrs/ADR-027-observable-use-case.md) | `ObservableUseCase` com `UseCaseObserver` agnóstico — observabilidade sem acoplamento |