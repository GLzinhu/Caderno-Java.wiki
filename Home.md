### CADERNO JAVA 


# 1-Ola mundo
     `public class Ola { public static void main(String[] args) { System.out.println("ola mundo"); System.out.println("Segunda linha de texto"); } }`

# 2-variaveis
     `class Main` `{ public static void main(String[] args) {` `System.out.println("Olá Mundo!");` `int num = 5;` `System.out.println(num);` `int myNum = -2;`      `float myFloatNum = 7.34f;` `char myLetter = 'R';` `boolean myBool = false;` `String myText = "Olá como é legal ser eu";` 
     `System.out.println(myNum);` `System.out.println(myFloatNum);` `System.out.println(myLetter);` `System.out.println(myBool);` 
     `System.out.println(myText);`
      `//parte dois do codigo`
      `System.out.println(myText + myBool);`
      `int x = 5;`
      `float y = x;`
     `System.out.println(x);`
     `System.out.println(y);`
     `double myDouble = 9.78d;`
     `int myInt = (int) myDouble;`
     `System.out.println(myDouble);`
     `System.out.println(myInt);`
     `}`
     `}`

# 3 Olá mundo kotlin

     `fun main() {`
     `println("Olá mundo")`
     `var nome: String = "GLzinho"`
     `val nascimento: Int = 2005`

     `println(nome)          // exibe o nome`
     `println(nascimento)  // exibe o nascimento`
 
     `val myNum = 5             // Int`
     `val myDoubleNum = 5.99    // Double`
     `val myLetter = 'D'        // Char`
     `val myBoolean = true      // Boolean`
     `val myText = "Olá"      // String`

     `println(myNum)`
     `println(myDoubleNum)`
     `println(myLetter)`
     `println(myBoolean)`
     `println(myText)`
     `}`

# 4 Operadores Matemáticos
     `fun main() { `
     `var x = 13`
     `var y = 3`
     `var soma=x+y`
     `println("A soma é:"+soma) `
     `var sub=x-y`
     `println("A subtração é:"+sub)`
     `var mult=x*y`
     `println("A multiplicação é:"+mult)`
     `var div=x/y`
     `println("A divisão é:"+div)`
     `//`
     `var rest=x%y`
     `println("O resto da divisão é:"+rest)`
     `println("O x é:"+x)`
     `++x`
     `println("Agora o x é:"+x)`
     `--x`
     `println("Agora a soma é o x menos 1:"+x)`
     `} `

# 5 Condições
     `fun main(args: Array<String>) {`
     `println("Qual seu nome:")`
     `val nome = readLine()!!`
     `println("Olá "+nome )`
     `println("Qual sua idade:")`
      `//`
     `print("Qual sua idade:")`
     `var idade = readLine()!!`
     `println("Sua idade é: "+idade)`

     `val num = idade.toInt(`
    
     `)`

     `if (num >=18) {`
     `println("Você é maior de idade")`
     `}else{`
     `println("Você é menor de idade")`
     `}`
  
     `}`

# 6 Classes Kotlin
https://github.com/GLzinhu/Caderno-Java/blob/main/classekotlin.txt

# 7 Classes java
https://github.com/GLzinhu/Caderno-Java/blob/main/classesjava.txt

# 8 Método Java
https://github.com/GLzinhu/Caderno-Java/blob/main/metodojava.txt

# 9 Variáveis

     `fun main(args: Array<String>) {`
     `//criar uma variavel tipo  boolean false e true`
     `var y: Boolean=false`
     `println(y)`
     `var x: Boolean= false`
     `println(x)`
     `// if faz teste e retorna boolean`
  
     `if (x){`
     `println("verdadeiro")`
     `}`
     `else{`
     `println("falso")`
     `}`
  
     `}`

# 10 Funções

    `//cria uma função(metodo)que escreve ma tela`
    `fun MinhaFuncao(){`
    `println("minha função escreve na tela")`
    `}`
    `fun main(args: Array<String>) {`
    `MinhaFuncao()`
    `MinhaFuncao()`
    `}`

# 11 Funções 3
https://github.com/GLzinhu/Caderno-Java/blob/main/fun%C3%A7%C3%A3o3

# 12 Classes kotlin
https://github.com/GLzinhu/Caderno-Java/blob/main/classesk2