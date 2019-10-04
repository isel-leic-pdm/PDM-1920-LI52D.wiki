## <a name="tpc-01">TPC 01 - kotlinc</a> ##

1. Instalar [Compilador Kotlin de linha de comando (`kotlinc`)](https://kotlinlang.org/docs/tutorials/command-line.html)
2. Realize os exercícios [Kotlin Koans](https://play.kotlinlang.org/koans/) .

## <a name="tpc-02">TPC 02 -- Kotlin</a> ##

Implemente um avaliador de expressões aritméticas em notação prefixa baseado no esqueleto de código 
do programa [App03-tpc-expressions.kt](https://github.com/isel-leic-pdm/PDM-1920-LI52D/blob/master/aula02/App03-tpc-expressions.kt).

**Não** devem contemplar prioridades entre operadores. A prioridade é dada pela ordem de processamento das operações.

As expressões podem ser **constantes** (e.g. `73`, `9`, etc) ou **binárias** (e.g. `+ 2 3`, `* 5 12`, etc) ou **compostas** pelas expressões anteriores.

Exemplos:

* A avaliação da expressão `* + 3 4 + 7 2` tem o resultado 63 e é equivalente ao resultado de `(3 + 4) * (7 + 2)`.

* A expressão `* + 3 4 + 7 2 5` tem o mesmo resultado que o anterior porque o 5 é ignorado, já que a última expressão binária fica completa em `+ 7 2`.

* No caso  de `+ 3 4 * + 7 2 5` tem o resultado 7 porque a avaliação termina com apenas `+ 3 4`. 

* A expressão `* 3 4 + 4` dá 12. A avaliação termina com `* 3 4`. Se por outro lado tivéssemos. `+ * 3 4 4` daria 16 `<=>` `(3 x 4) + 4`.


## <a name="tpc-03">TPC 03 -- Android -- _Custom View_</a> ##

Identificar na aplicação [Sketcher App](https://github.com/isel-leic-pdm/PDM-1920-LI52D/tree/master/aula08-custom-view-sketcher/app/src/main/java/org/isel/pdm) a instrução em falta (num componente gráfico)
de modo a que a UI seja actualizada em resposta da interacção com utilizador.

## <a name="tpc-04">TPC 04 -- `Parcelable`</a> ##

Completar a implementação de `Parcelable` em `Line`. 

1. Substituir `Serializable` por `Parcelable` em `on<Save|Restores>InstanceState`.

2. Fazer uma implementação que não faça uso de _type arrays_ (i.e. `Array<>`) intermédios
na parcelização e vice-versa.