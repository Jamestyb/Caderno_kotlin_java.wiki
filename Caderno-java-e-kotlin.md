# Olá mundo em java
class HelloWorld {
  static public void main( String args[] ) {
    System.out.println( "Hello World!" );
  }
}

# Compilar em java:
## Compile o programa.

Após chegar ao diretório correto, você poderá compilar o arquivo digitando javac arquivo. java na linha de comando e pressionando ↵ Enter . Se houver algum erro ou problema na compilação, o "Prompt de Comando" irá notificá-lo.

## Variaveis em java:
Na linguagem Java, declaramos uma variável informando o tipo de dados que ela poderá receber e seu nome.

Exemplos de declaração de variáveis:

int numero;
String nome;
Neste código informamos que a variável numero é do tipo inteiro e, por isso, só poderá receber valores desse tipo. O mesmo comportamento é válido para a variável nome do tipo String.

O tipo de dado pode ser qualquer um dos tipos primitivos (como int, float, boolean), assim como qualquer outra classe/interface, seja ela nativa do Java (como String, ArrayList) ou criada por você ou por terceiros (como Produto, ProdutoDAO).

Veja exemplos de declaração de variáveis dentro do método main:

package br.com.devmedia;

public class Main {
    public static void main(String[] args) {
        int numero = 20;
        String nome = "Silvana";

        System.out.println(numero); // vai imprimir "20"
        System.out.println(nome);// vai imprimir "Silvana"
    }
}
Nomeação de variáveis
A nomeação de variáveis precisa ser feita respeitando algumas regras e convenções:

Pode conter letras, números e o caractere sublinhado (_), mas não pode começar com um número;
Devem ser declaradas em minúsculo. Caso sejam nomes compostos, a primeira letra de todas as palavras, menos da primeira, deve ser maiúscula (Camel Case);
Java é uma linguagem case sensitive. Assim, numeroUm é diferente de numeroum.
Exemplos de declaração de variáveis:

int nome123;
float _salarioBase;
String 1erro; // Erro de compilação por iniciar com caractere numérico.
Variáveis de classe
Ao declarar uma variável dentro de uma classe, antes do tipo também podemos especificar o modificador de acesso.

Exemplo de declaração de variável:

class Funcionario {

    private int matricula;
    private String nome;

}
A palavra private é um modificador de acesso. Em Java, também temos as opções public e protected. Não se preocupe com os modificadores de acesso neste momento, eles serão abordados mais a frente quando falarmos sobre orientação a objetos.


## Constantes
As constantes são melhor entendidas junto com o conceito de orientação a objetos e classes, porém vamos apresentar a sua definição mas não se preocupe, pois elas serão melhor abordadas mais a frente.

Assim como uma variável final, uma constante é declarada quando precisamos lidar com dados que não devem ser alterados durante a execução do programa. No Java declaramos uma constante utilizando as palavras-chave static final antes do tipo da variável. Veja abaixo um exemplo de declaração de uma constante:

package br.com.devmedia;

public class Main {
    public static final float PI = 3.1416F;

    public static void main(String[] args) {
      System.out.println(PI);
    }
}
Uma observação é que uma constante é criada na classe, ou seja, fora do método. Por esse motivo utilizamos o modificador de acesso 'public' (linha 4) que veremos mais a frente quando estudarmos sobre classes.

Diferente de uma variável final, uma constante precisa receber o seu valor no momento em que ela for declarada.

