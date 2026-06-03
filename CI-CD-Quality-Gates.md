# CI/CD com Quality Gates

O pipeline de CI do projeto roda no GitHub Actions em cada PR e push para `master`. Cobre análise estática, testes unitários, cobertura e auto-merge — tudo com jobs paralelos para feedback rápido.

---

## Estado do pipeline

| Dimensão | Situação atual |
|---|---|
| Análise estática Kotlin | Detekt 1.23.7 + Android Lint |
| Cobertura | Gate obrigatório ≥ 60% (instruction coverage) |
| Estrutura de jobs | 4 jobs paralelos |
| Visibilidade de cobertura | Comentário automático no PR |
| Badge no README | [![Android CI](https://github.com/sabinabernardes/RickAndMorty/actions/workflows/android-ci.yml/badge.svg)](https://github.com/sabinabernardes/RickAndMorty/actions/workflows/android-ci.yml) |

---

## Arquitetura do pipeline

```
Trigger: pull_request → master
         push → master

┌─────────────────────────────┐   ┌──────────────────────────────────┐
│     static-analysis         │   │             test                 │
│                             │   │                                  │
│  ./gradlew detekt           │   │  ./gradlew testDebugUnitTest     │
│  ./gradlew lint             │   │  ./gradlew jacocoTestReport      │
│                             │   │  ./gradlew jacocoFullReport      │
│  Upload:                    │   │                                  │
│  - detekt-results/          │   │  Upload:                         │
│  - lint-results/            │   │  - test-results/                 │
│                             │   │  - jacoco-xml/                   │
└──────────────┬──────────────┘   └──────────────────┬─────────────┘
               │                                      │
               │                  ┌───────────────────▼─────────────┐
               │                  │         coverage-gate            │
               │                  │                                  │
               │                  │  madrapps/jacoco-report@v1.6.0  │
               │                  │  min-coverage-overall: 60        │
               │                  │  min-coverage-changed-files: 60  │
               │                  │                                  │
               │                  │  → Comenta no PR                 │
               │                  │  → Falha se < 60%                │
               │                  └──────────────────┬──────────────┘
               │                                      │
               └───────────────────┬──────────────────┘
                                   ▼
                    ┌──────────────────────────────┐
                    │          auto-merge           │
                    │  (só em pull_request)         │
                    │                               │
                    │  gh pr merge --auto --squash  │
                    └──────────────────────────────┘
```

`static-analysis` e `test` rodam em paralelo — não têm dependência entre si. `coverage-gate` depende de `test` (precisa do XML JaCoCo). `auto-merge` só é habilitado quando **ambos** `static-analysis` e `coverage-gate` passam.

---

## Ferramentas

### Detekt

Análise estática para código Kotlin. Detecta code smells, complexidade excessiva, violações de nomenclatura e problemas de formatação.

- **Config:** `config/detekt/detekt.yml`
- **Versão:** 1.23.7
- **Plugin adicional:** `detekt-formatting` (regras de formatação equivalentes ao KtLint)
- **Aplicado em:** todos os módulos via `subprojects {}` no `build.gradle.kts` raiz

**Ajustes para Compose:**

| Regra | Configuração | Motivo |
|---|---|---|
| `complexity.LongParameterList` | `ignoreAnnotated: ['Composable']` | Composables têm muitos parâmetros por design |
| `naming.FunctionNaming` | aceita PascalCase | Convenção obrigatória para Composables |
| `style.MagicNumber` | `ignoreAnnotated: ['Preview', 'Composable']` | Dimensões numéricas são normais em UI |

**Rodar localmente:**
```bash
./gradlew detekt                       # todos os módulos
./gradlew :feature:home:detekt         # módulo específico
open build/reports/detekt/detekt.html  # relatório visual
```

---

### Android Lint

Verifica uso correto de APIs Android, recursos, acessibilidade e possíveis crashes. Roda em paralelo com o Detekt no job `static-analysis`.

```bash
./gradlew lint
open app/build/reports/lint-results-debug.html
```

---

### JaCoCo + Coverage Gate

JaCoCo instrumenta os testes e gera relatório de cobertura por linha e instrução. O `jacocoFullReport` agrega os 5 módulos cobertos em um único XML que alimenta o gate.

**Módulos cobertos:** `:feature:home`, `:feature:chat`, `:feature:character_details`, `:core:network`, `:core:navigation`

**Threshold:** 60% de instruction coverage — global e por arquivo modificado no PR

**Exclusões de cobertura:**
- Código gerado: `R.class`, `BuildConfig.*`, `Manifest*.*`
- DI: `**/di/**` (módulos Koin — estrutura, sem lógica testável)
- Telas e Activities: `**/*Screen*`, `**/*Activity*`

```bash
./gradlew testDebugUnitTest jacocoTestReport jacocoFullReport
open build/reports/jacoco/full/html/index.html
```

---

## Gerenciamento de secrets

| Secret | Job | Motivo |
|---|---|---|
| `GEMINI_API_KEY` | `test` | Necessário para compilar `:feature:chat` (injetado via `BuildConfig`) |
| `GITHUB_TOKEN` | `coverage-gate`, `auto-merge` | Criado automaticamente pelo GitHub Actions |

O job `static-analysis` **não precisa** de `GEMINI_API_KEY` — Detekt e Lint operam no código-fonte.

**Configurar o secret:**
`Settings → Secrets and variables → Actions → New repository secret`
Nome: `GEMINI_API_KEY`

---

## Artefatos gerados

| Artefato | Job | Conteúdo |
|---|---|---|
| `detekt-results` | `static-analysis` | Relatório HTML com violações por arquivo |
| `lint-results` | `static-analysis` | Relatório HTML do Android Lint |
| `test-results` | `test` | Relatório JUnit por módulo |
| `jacoco-xml` | `test` | XML do `jacocoFullReport` (entrada para o coverage gate) |

Artefatos ficam disponíveis por 7 dias no GitHub Actions.

---

## Rodando o pipeline completo localmente

```bash
# Equivalente ao que o CI executa (exceto coverage-gate, que depende do GitHub)
./gradlew detekt lint testDebugUnitTest jacocoTestReport jacocoFullReport \
  -PGEMINI_API_KEY=sua_chave_aqui

# Abrir os relatórios
open build/reports/detekt/detekt.html
open app/build/reports/lint-results-debug.html
open build/reports/jacoco/full/html/index.html
```

---

## Decisões técnicas

| ADR | Decisão |
|---|---|
| [ADR-019](https://github.com/sabinabernardes/RickAndMorty/blob/master/.claude/adrs/ADR-019-ci-gate-obrigatorio-antes-do-auto-merge.md) | CI gate obrigatório antes do auto-merge |
| [ADR-020](https://github.com/sabinabernardes/RickAndMorty/blob/master/.claude/adrs/ADR-020-detekt-analise-estatica-kotlin.md) | Detekt vs KtLint standalone |
| [ADR-021](https://github.com/sabinabernardes/RickAndMorty/blob/master/.claude/adrs/ADR-021-coverage-gate-jacoco.md) | Coverage gate com threshold 60% |
| [ADR-022](https://github.com/sabinabernardes/RickAndMorty/blob/master/.claude/adrs/ADR-022-paralelismo-jobs-ci.md) | Paralelismo de jobs no CI |