### CADERNO JAVA 


# 1-Ola mundo
`public class Ola { public static void main(String[] args) { System.out.println("ola mundo"); System.out.println("Segunda linha de texto"); } }`

# 2-variaveis
`class Main` `{ public static void main(String[] args) {` `System.out.println("Olá Mundo!");` `int num = 5;` `System.out.println(num);` `int myNum = -2;` `float myFloatNum = 7.34f;` `char myLetter = 'R';` `boolean myBool = false;` `String myText = "Olá como é legal ser eu";` `System.out.println(myNum);` `System.out.println(myFloatNum);` `System.out.println(myLetter);` `System.out.println(myBool);` `System.out.println(myText);`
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