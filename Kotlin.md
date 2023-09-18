# Olá mundo em kotlin

Um "Olá, mundo!" é um programa simples que é exibido Hello, World!na tela. Por ser um programa muito simples, é frequentemente usado para introduzir uma nova linguagem de programação.

Antes de escrever o programa, certifique-se de que seu computador possa executar Kotlin. Para essa visita: [Como executar o Kotlin no seu computador?](https://www.programiz.com/kotlin#run-kotlin)

Vamos explorar como "Hello, World!" programa funciona em Kotlin.

Kotlin "Olá, mundo!" Programa

// Hello World Program

fun main(args : Array<String>) {
    println("Hello, World!")
}
Ao executar o programa, a saída será:

Olá Mundo!
Como funciona este programa?
// Hello World Program

Qualquer linha que comece com //é um comentário em Kotlin (semelhante ao Java). Os comentários são ignorados pelo compilador. Eles são destinados à pessoa que lê o código para entender melhor a intenção e a funcionalidade do programa. Para saber mais, visite os comentários do Kotlin .
fun main(args : Array<String>) { ... }

Esta é a mainfunção obrigatória em todos os aplicativos Kotlin. O compilador Kotlin começa a executar o código da mainfunção.

A função usa um array de strings como parâmetro e retorna Unit. Você aprenderá sobre funções e parâmetros em capítulos posteriores.

Por enquanto, lembre-se de que mainfunction é uma função obrigatória que é o ponto de entrada de todo programa Kotlin. A assinatura da mainfunção é:
fun main(args: Array<String>) {
    ... .. ...
}
println("Hello, World!")

A println()função imprime a mensagem fornecida entre aspas e nova linha no fluxo de saída padrão. Neste programa, ele imprime Hello, World!uma nova linha.
Comparação com Java "Olá, mundo!" programa
Como você sabe, Kotlin é 100% interoperável com Java. Aqui está um Java equivalente ["Hello, World!" programa](https://www.programiz.com/java-programming/hello-world) .

// Hello World Program

class HelloWorldKt {
    public static void main(String[] args) {
        System.out.println("Hello, World!"); 
    }
}
Algumas notas importantes
Ao contrário do Java, não é obrigatório criar um classem cada programa Kotlin. É porque o compilador Kotlin cria a classe para nós.

Se você estiver usando o IntelliJ IDEA, vá para Run> Edit Configurationspara visualizar esta classe. Se você nomeou seu arquivo Kotlin HelloWorld.kt , o compilador criaHelloWorldKtaula.