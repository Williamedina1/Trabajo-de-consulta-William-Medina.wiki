### 1. Cree una función con nombre (integración) que use el método de Simpson para calcular el valor aproximado de cualquier función f(x). Se recomienda analizar lo siguiente:

Se realizó una funcion definida con el nombre de integracion que recibe 3 parametros (f: Double => Double, a:Int, b: Int), la implementacion del codigo en scala sería el siguiente:

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/aaef5222-e63b-4d15-8310-2096da157062)

**a. El tipo de dato que devolverá la función integración**

El tipo de Dato que se devolvera será de tipo Double

**b. ¿Cuáles son los parámetros que recibe la función?**

Son 3 parámetros que recibe, f(La funcion que recibe un Double y devuelve un Double), a(El primer límite de la integral de tipo Int) y b(El segundo límite de la integral de tipo Int)

## 2. Aproxima el valor de las siguientes integrales definidas usando la función integración creada en el paso 1.

Para los 7 ejercicios se implementó en scala de la siguiente manera:

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/e3ac6783-8384-43db-ad6f-33f9334889e4)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/b7055c48-0895-4c5f-bf71-6ca5400eb1a5)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/66a4589e-8488-407d-926b-5c028a1098fe)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/709177e9-d72f-48bc-b002-21601ae0fa37)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/6f3ab763-f8f0-40f3-8732-4678ae510f75)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/d0244dc5-654c-4094-9779-188a529b8c77)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/13649755-051d-4d13-ac44-fce45ecfa901)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/81b70be8-3a62-4215-a24d-5cd70a4ca970)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/2a021e66-5700-4b95-a143-17946433d16e)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/a2d816eb-4ca9-4f74-9c8c-adf3b0d18059)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/b0a6fc8b-b8ea-432a-92ac-0e7543e51a77)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/0379f045-7f08-48d1-9d06-9e157112ee99)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/f8b625d3-4631-4fa4-83c3-21521b31381a)

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/52bcac54-cbf0-49d0-bdc6-5819aef97223)

Básicamente, lo que realiza cada implementación es escribir cada función, la cual recibe el parámetro de x de tipo Double, y va a devolver un Double, y para dar la respuesta se llama a la función Integracion, en la cual se ingresan los 3 parámetros, los cuales serían (la funcion, limite a, limite b)

### 3. Calcula el error que se presenta en cada aproximación. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido:

Se crea una función definida, que recibe dos parámetros de tipo Double (valE y valO)y devuelve un Double, y se utiliza el comando math.abs para calcular el valor absoluto de la resta de valE - ValO, su implementacion en Scala sería la siguiente:

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/5ff061bf-42b1-4e37-8757-8ff519c15396)

Luego se llama a la función de valorAbsoluto en la cual se ingresa el valor esperado, que es la respuesta de los ejercicios de la descripción, y el valor obtenido es la respuesta que se obtuvo de la implementación de la función Integracion, la implemetacion en Scala seria la siguiente:

![image](https://github.com/Williamedina1/Trabajo-de-consulta-William-Medina/assets/116178988/0dbd8310-d440-4ba3-8f4a-5a6bd1ea4be0)


