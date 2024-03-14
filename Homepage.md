# Welcome to_**Welcome to the M3C5--Python-Assignment wiki!**

## ¿Qué es un condicional?
Los condicionales en Python, son uno de los conceptos fundamentales para que los programas creados en este lenguaje
sean ms dinámicos. Es decir que estas se puedan cambiar o modificar según las necesidades de programación.
Los condicionales hacen que si una de las condiciones creadas ocurren, quieres que el programa realice una 
determinada acción, pero si ocurre otra situación diferente a la anterior quieres que realice otra acción distinta.
DIFERENTES ESCENARIOS PROVOCAN DIFERENTES ACCIONES


EJEMPLO   
Se podrían utilizar para dar la entrada a un usuario en una pagina WEB.
si se cumple la condición principal, que el usuario y su contraseña sean correctas, se produce una acción
que es que te permite entrar en la pagina o provoca otra acción que  te lleva a otra pagina para registrarte:
```
If user, password = Correct 

si, **Yes** --> enter web page
si, **No** --> to Register page
```
La sintaxis para crear un condicional un ejemplo:
```
temperature = 40

if temperature > 35:
    print('Aviso por alta temperatura')

_Aviso por alta temperatura_

```
_añadimos una segunda condición_
```
else:
    print('Parámetros normales')
```
Podríamos tener incluso condiciones dentro de condiciones, lo que se viene a llamar técnicamente condiciones anidadas . 
_Un ejemplo ampliando el caso anterior:_
```
temperature = 28

if temperature < 20:
    if temperature < 10:
        print('Nivel azul')
    else:
        print('Nivel verde')
else:
    if temperature < 30:
        print('Nivel naranja')
    else:
        print('Nivel rojo')

Nivel naranja
```
Python nos ofrece una mejora en la escritura de condiciones anidadas cuando aparecen consecutivamente un **else** y un **if**. 
Podemos sustituirlos por la sentencia **elif**:
Ejemplo de sintaxis **elif**:
```
temperature = 28

if temperature < 20:
    if temperature < 10:
        print('Nivel azul')
    else:
        print('Nivel verde')
elif temperature < 30:
    print('Nivel naranja')
else:
    print('Nivel rojo')

Nivel naranja
```
## ¿Cuáles son los diferentes tipos de bucles en Python? ¿Por qué son útiles?
Cuando queremos hacer algo más de una vez, necesitamos recurrir a un bucle.
Este nos permite repetir un un bucle de código.
Existen dos tipos de bucle (loop)
* **1.-For-in loop**
Este tipo de bucle se repetirá tantas veces como objetos tengas dentro de
una lista o diccionario.
Para el for-in-loop tienes que ser definir claramente cuando quieres que empiece y 
cuando termina. Cuando el bucle repasa la lista de elementos y llega al final de esta  entonces para .
 Un Ejemplo
```
   word = 'Python'
   for letter in word:
     if letter == 't':   
       print(letter)
```
 En este caso concreto letter va tomando cada una de las letras que existen en word,
 porque una cadena de texto está formada por elementos que son caracteres.

Para hacer que este bucle **for-in loop** se detenga utilizaremos la sentencia** break**

Una sentencia break dentro de un for rompe el bucle, Veamos un ejemplo con el código anterior. 
En este caso vamos a recorrer una cadena de texto y pararemos el bucle cuando encontremos una letra t minúscula:
 ```
   word = 'Python'
   for letter in word:
     if letter == 't':
       break
       print(letter) 
```
* **2.-While** 

Este tipo de bucle repetirá el código una y otra vez sin parar. «Mientras se cumpla la condición haz algo»
hasta que le digas que pare.( si no le dices que pare)-->Creará un bucle infinito.
Este tipo de bucle a veces da problemas de ejecución por que al no parar puede hacer que nuestro programa falle y no responda.
Pero este while-loop es útil cuando quieres que tu programa vaya haciendo el bucle hasta
que encuentre una respuesta correcta.
Imaginemos que queremos escribir un programa que ayude al profesorado a introducir las notas de un examen. 
Si la nota no está en el intervalo [0,10] mostramos un mensaje de error, en otro caso seguimos pidiendo valores:
Un ejemplo:
```
while True:
    mark = float(input('Introduzca nueva nota: '))
    if not(0 <= mark <= 10):
        print('Nota fuera de rango')
        break
    print(mark)

Introduzca nueva nota: 5
5.0
Introduzca nueva nota: 3
3.0
Introduzca nueva nota: 11
Nota fuera de rango
```

## ¿Qué es una lista por comprensión en Python?
Con la Lista por compresión en Python podemos juntar un numero de for -in loops
para que funcionen en una linea única y podamos generar listas a partir de estas
líneas de código. Dentro de estas líneas únicas de código podemos incluir también 
una condición .




## ¿Qué es un argumento en Python?


## ¿Qué es una función Lambda en Python?
Las expresiones lambda en Python son una forma corta de declarar funciones pequeñas y anónimas (no es necesario proporcionar un nombre para las funciones lambda). Las funciones Lambda se comportan como funciones normales declaradas con la palabra clave def.
Es decir, es una herramienta que te permite agrupar una función, que normalmente son mas pequeñas y de forma fácil se pasan a otras funciones, de esta manera se podría tratar la función dentro de otra función como un tipo de objeto
Las funciones Lambda son funciones anónimas que solo pueden contener una expresión.

Como usar funciones lambda en Python:
Una función lambda se usa cuando necesitas una función sencilla y de rápido acceso: por ejemplo, como argumento de una función de orden mayor como los son map o filter

La sintaxis de una función lambda es **lambda args: expresión**. 
Primero escribes la palabra clave lambda, dejas un espacio, después los argumentos que necesites separados por coma, dos puntos :  
y por último la expresión que será el cuerpo de la función.

Recuerda que no puedes darle un nombre a una función lambda, ya que estas son anónimas por definición.

Una función lambda puede tener tantos argumentos como necesites, pero debe tener una sola expresión.
Ejemplo de función sin utilizar lambda:
```
         def suma (a, b, c):
   	     return a + b + c
             result = suma (a, b, c)
             print(result)
```
El mismo ejemplo, pero utilizando lambda:
```
         suma = lambda a,b,c: a+b+c
         print(suma(a,b,c))
```

Usando una función lambda el código necesita menos líneas de código y es más legible.
Las funciones lambda son una manera compacta de escribir una función si solo necesitas una expresión corta.


## ¿Qué es un paquete pip?
