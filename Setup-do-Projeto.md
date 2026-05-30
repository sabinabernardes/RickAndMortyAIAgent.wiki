# Setup do Projeto

## Pré-requisitos

- Android Studio Hedgehog ou superior
- JDK 11+
- Android SDK com `compileSdk 35` e `minSdk 28`
- Conta Google AI Studio para gerar a Gemini API Key

## Clonar e abrir

```bash
git clone https://github.com/sabinabernardes/RickAndMorty.git
cd RickAndMorty
```

Abra a pasta no Android Studio e aguarde o sync do Gradle.

## Configurar a Gemini API Key

A chave da API não é commitada no repositório. Crie o arquivo `local.properties` na raiz do projeto (mesmo nível do `settings.gradle.kts`) com:

```properties
GEMINI_API_KEY=sua_chave_aqui
```

> Obtenha sua chave em [aistudio.google.com](https://aistudio.google.com/app/apikey).

O `app/build.gradle.kts` lê essa propriedade e a injeta como `BuildConfig.GEMINI_API_KEY`, que o módulo de DI (`keysModule`) distribui via Koin.

## Rodar o app

1. Conecte um dispositivo físico ou inicie um emulador (API 28+)
2. Selecione o run configuration `app`
3. Clique em Run

## Módulos Gradle

| Módulo | Tipo | Descrição |
|--------|------|-----------|
| `:app` | application | Entry point, DI global, navegação |
| `:core:designsystem` | library | Tokens, componentes e tema |
| `:core:navigation` | library | `NavDestination` sealed class |
| `:core:network` | library | `NetworkClient` (Retrofit + OkHttp) |
| `:core:playground` | library | Preview isolado do design system |
| `:feature:home` | library | Lista de personagens com paginação |
| `:feature:character_details` | library | Detalhes e episódios do personagem |
| `:feature:chat` | library | Chat agêntico com Gemini |

## Rodar os testes unitários

```bash
./gradlew test
```

Para relatório de cobertura (JaCoCo):

```bash
./gradlew jacocoTestReport
# output em: app/build/reports/jacoco/jacocoTestReport/html/index.html
```