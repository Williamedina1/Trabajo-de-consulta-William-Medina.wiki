### 1. Cree una función con nombre (integración) que use el método de Simpson para calcular el valor aproximado de cualquier función f(x). Se recomienda analizar lo siguiente:

Se realizó una funcion definida con el nombre de integracion que recibe 3 parametros (f: Double => Double, a:Int, b: Int), la implementacion del codigo en scala sería el siguiente:

def Integracion (f:Double => Double, a: Int, b:Int): Double = (b-a) * ((f(a) + 4*(f((a+b)/2)) + f(b)) / 6)

**a. El tipo de dato que devolverá la función integración**

El tipo de Dato que se devolvera será de tipo Double

**b. ¿Cuáles son los parámetros que recibe la función?**

Son 3 parámetros que recibe, f(La funcion que recibe un Double y devuelve un Double), a(El primer límite de la integral de tipo Int) y b(El segundo límite de la integral de tipo Int)

## 2. Aproxima el valor de las siguientes integrales definidas usando la función integración creada en el paso 1.

Para los 7 ejercicios se implementó en scala de la siguiente manera:

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/e3ac6783-8384-43db-ad6f-33f9334889e4)

val f1 = (x:Double) => (-Math.pow(x,2) + 8*x - 12)

val resultadoF1 = Integracion(f1, 3, 5)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/66a4589e-8488-407d-926b-5c028a1098fe)

val f2 = (x:Double) => (3*Math.pow(x,2))

val resultadoF2 = Integracion(f2, 0, 2)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/6f3ab763-f8f0-40f3-8732-4678ae510f75)

val f3 = (x:Double) => (x + 2*Math.pow(x,2) - Math.pow(x,3) + 5*Math.pow(x,4))

val resultadoF3 = Integracion(f3, -1, 1)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/13649755-051d-4d13-ac44-fce45ecfa901)

val f4 = (x:Double) => ((2*x + 1) / (Math.pow(x,2) + x))

val resultadoF4 = Integracion(f4, 1, 2)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/2a021e66-5700-4b95-a143-17946433d16e)

val f5 = (x:Double) => Math.pow(2.7182818284, x)

val resultadoF5 = Integracion(f5, 0, 1)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/b0a6fc8b-b8ea-432a-92ac-0e7543e51a77)

val f6 = (x:Double) => (1 / Math.pow((x - 1), 1/2))

val resultadoF6 = Integracion(f6, 2, 3)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/f8b625d3-4631-4fa4-83c3-21521b31381a)

val f7 = (x:Double) => (1 / (1 + Math.pow(x,2)))

val resultadoF7 = Integracion(f7, 0, 1)

Básicamente, lo que realiza cada implementación es escribir cada función, la cual recibe el parámetro de x de tipo Double, y va a devolver un Double, y para dar la respuesta se llama a la función Integracion, en la cual se ingresan los 3 parámetros, los cuales serían (la funcion, limite a, limite b)

### 3. Calcula el error que se presenta en cada aproximación. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido:

Se crea una función definida, que recibe dos parámetros de tipo Double (valE y valO)y devuelve un Double, y se utiliza el comando math.abs para calcular el valor absoluto de la resta de valE - ValO, su implementacion en Scala sería la siguiente:

def valorAbsoluto (valE: Double, valO: Double): Double = math.abs(valE - valO)

Luego se llama a la función de valorAbsoluto en la cual se ingresa el valor esperado, que es la respuesta de los ejercicios de la descripción, y el valor obtenido es la respuesta que se obtuvo de la implementación de la función Integracion, la implemetacion en Scala seria la siguiente:

val CalcularError1 = valorAbsoluto(7.33, resultadoF1)

val CalcularError2 = valorAbsoluto(8, resultadoF2)

val CalcularError3 = valorAbsoluto(3.333, resultadoF3)

val CalcularError4 = valorAbsoluto(1.09861, resultadoF4)

val CalcularError5 = valorAbsoluto(1.71828, resultadoF5)

val CalcularError6 = valorAbsoluto(0.828427, resultadoF6)

val CalcularError7 = valorAbsoluto(0.785398, resultadoF7)

