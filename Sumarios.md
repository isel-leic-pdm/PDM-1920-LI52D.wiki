**Aulas**:
* _09-09-2019_ - [Aula 01 - Apresentação](#aula-01)
* _11-09-2019_ - [Aula 02 - Kotlin](#aula-02)
* _16-09-2019_ - Aula 03 - Kotlin - laboratório
* _16-09-2019_ - Aula 04 - Kotlin - laboratório
* _23-09-2019_ - [Aula 05 - Android Intro](#aula-05)
* _23-09-2019_ - [Aula 06 - Android LifeCycle](#aula-06)
---

## <a name="aula-01">Aula 01 - Apresentação</a>
_09-09-2019_

* Apresentação.
* Âmbito da disciplina.
* Avaliação teórica e prática (3 entregas).
***
* Introdução ao ambiente de programação em Kotlin
* [Compilador Kotlin de linha de comando (`kotlinc`)](https://kotlinlang.org/docs/tutorials/command-line.html)
* Modelo de execução sobre a JVM
* Exercícios: [Kotlin Koans](https://play.kotlinlang.org/koans/) 

## <a name="aula-02">Aula 02 - Kotlin</a>

* Caracterização geral da linguagem Kotlin:
  * Tipificação estática com inferência de tipos
  * _Object-Oriented_ com suporte para os estilos imperativo e funcional
* Funções: `fun [<parametros de tipo>] <nome> ([parametros formais]) : [tipo retorno] {...}`
* Tipo Função -- notação especial correspondente à assinatura, i.e. `(Tipo de Parametros)` `->` `Tipo Retorno`
* Tipo Função e.g. `(Int) -> String`, `() -> Unit`, entre outros.
* _Typealias_ e.g. `Predicate<T> = (T) -> Boolean`
* **lambdas**: `{ param1, param2, ... -> block }` or `{ block }`
* `it` -- _implicit lambda parameter_
* _Function references_ - `::` like Java
* SAM (_Single Abstract Method_) compatível com lambda 
* _read-only_ (e.g. `listOf()`, `setOf`) `<vs>` _mutable collections_ (e.g. `mutableListOf`, `mutableSetOf`)
***
* `?` for _Nullable_ -- `val variable: Type? = value`
* `?.` -- _safe call_ -- access member only if not `null`. Otherwise returns null.

## <a name="aula-05">Aula 05 - Android Intro</a>

* Resolução do [TPC 2](https://github.com/isel-leic-pdm/PDM-1920-LI52D/wiki/Tpc#tpc-02----kotlin)
***
* _Basic parts_: Manifest, Main Activity e Gradle build;
* `Activity`: _UI Component_ (subclasse de `Context`)
* `Activity`: 
  * **visual** + **comportamento**
  * visual (`src/main/res/layout/...xml`) + comportamento (`src/main/java`)
  * Analogia ao _front-end_ Web: visual (HTML e CSS) + comportamento (Javascript)
* `Activity` -- ciclo de vida, i.e. `Created`, `Started` (visível), `Resumed` (primeiro plano), `Paused`, `Stopped`, etc;
* `Activity` -- métodos "gancho", i.e. `onCreated()`, `onStarted()`, etc

## <a name="aula-06">Aula 06 - Android LifeCycle</a>

* _Actvities_ sao iniciadas por instâncias de `Intent`
* `Intent`: 
  * mensagem assíncrona; 
  * ligação entre componentes (e.g. _Activities_)
* _Main Activity_ `<--` `intent.action.MAIN`
* UI = _Layouts_ + _Widgets_:
  * _Layouts_ = `ViewGroup` objects = _widget containers_
  * _Widgets_ = `View objects` = UI components e.g. botões, caixas de texto, etc
* `ConstraintLayout`
* _Android Studio Layout Editor_ `--->` `activity_...xml`
* `R` - classe gerada dinamicamente com constantes dos identificadores (e.g. `R.id.buttonSend`)
* Eventos e _Listeners_
