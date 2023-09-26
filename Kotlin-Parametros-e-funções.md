
# Parametros e funções 

## Criação de funções 

fun olaMundo(name: String, idade: Int){
  println(name + " tem " + idade + " anos")
}

### Passando parametro

fun incremento(x: Int): Int {
  return (x + 1)
}


fun dividir(x: Double, y: Double): Double {
  return (x / y)
}


fun soma(number1: Int, number2: Int){
  println(number1 + number2)
}


fun sub(number1: Int, number2: Int){
  println(number1 - number2)
}


fun divide(number1: Int, number2: Int){
  println(number1 / number2)
}


fun multi(number1: Int, number2: Int){
  println(number1 * number2)
}


fun soma2(num1:Int, num2:Int): Int{
  return(num1 + num2)
}


## Função principal que executa outras funções

fun main(){
  olaMundo("felps", 16)
  soma(20, 20)

  sub(20,15)

  multi(20,20)

  divide(20,20)

  ### Variavel para armazenar retorno 
  var resultado = incremento(2)
  println(resultado)
   

  ### Retorna a soma feita
  var result = soma2(5,5)
  println(result)
  

  ### Retorna a divisão
  var result2 = dividir(26.0, 52.0)
  println(result2)
}