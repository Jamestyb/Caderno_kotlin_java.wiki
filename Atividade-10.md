# Dias da semana com kotlin

## Crie uma função:
 fun main() {

 }


## Coloque na função que será executada:
 fun main() {
  
   println("digite um número de 1 a 7")
   var txt = readLine()!!
   var dias = txt.toInt()
  
   val result = when (dias){
    1 -> "Domingo é o primerio dia da semana"
    2 -> "Segunda é o segundo dia da semana"
    3 -> "Terça é o terceiro dia da semana"
    4 -> "Quarta é o quarto dia da semana"
    5 -> "Quinta é o quinto dia da semana "
    6 -> "Sexta é o sexto dia da semana"
    7 -> "Sábado é o último dia da semana"
    else -> "Valor errado"
  }
  
 }


## Ao final da linha adicione o println() para mostrar o resultado:

 fun main() {
  
   println("digite um número de 1 a 7")
   var txt = readLine()!!
   var dias = txt.toInt()
  
   val result = when (dias){
    1 -> "Domingo é o primerio dia da semana"
    2 -> "Segunda é o segundo dia da semana"
    3 -> "Terça é o terceiro dia da semana"
    4 -> "Quarta é o quarto dia da semana"
    5 -> "Quinta é o quinto dia da semana "
    6 -> "Sexta é o sexto dia da semana"
    7 -> "Sábado é o último dia da semana"
    else -> "Valor errado"
  }
   println(result)
  
 }


## As funções

A função when() serve para aliviar o uso de muitos if() e else() no seu código, deixando-o mais limpo e facíl de ler

  var txt = readLine()!!

essa variável pega o que foi digitado pelo usuário 

var dias = txt.toInt()

transforma a variável criada pelo usuário em um número inteiro

