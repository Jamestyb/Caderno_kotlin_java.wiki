import java.util.Scanner

fun main(args: Array<String>) {
    val scanner = Scanner(System.`in`)
    
    println("Digite um valor: ")
    val input1 = scanner.nextDouble()

    println("Digite outro valor: ")
    val input2 = scanner.nextDouble()

    val resultado = input1 + input2
    
    println("O resultado é: $resultado")
    
    scanner.close()
}


Faça a importação do 


import java.util.Scanner

assim iniciando o projeto