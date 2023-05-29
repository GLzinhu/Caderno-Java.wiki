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

# 4 Condições
`_`_`fun main(args: Array<String>) {`_`_`
  `_`_`println("Qual seu nome:")`_`_`
  `_`_`val nome = readLine()!!`_`_`
  `_`_`println("Olá "+nome )`_`_`
  `_`_`println("Qual sua idade:")`_`_`
  `_`_`//`_`_`
  `_`_`print("Qual sua idade:")`_`_`
  `_`_`var idade = readLine()!!`_`_`
  `_`_`println("Sua idade é: "+idade)`_`_`

  `_`_`val num = idade.toInt(`_`_`
    
  `_`_`)`_`_`

  `_`_`if (num >=18) {`_`_`
    `_`_`println("Você é maior de idade")`_`_`
  `_`_`}else{`_`_`
    `_`_`println("Você é menor de idade")`_`_`
  `_`_`}`_`_`
  
`_`_`}`_`_`