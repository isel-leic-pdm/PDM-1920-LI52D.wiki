**Aulas**:
* _09-09-2019_ - [Aula 01 - Apresentação](#aula-01)
* _11-09-2019_ - [Aula 02 - Kotlin](#aula-02)
* _16-09-2019_ - Aula 03 - Kotlin - laboratório
* _16-09-2019_ - Aula 04 - Kotlin - laboratório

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
