# Welcome to_**Welcome to the M3C5--Python-Assignment wiki!**

## ¿Qué es un condicional?
Los condicionales en Python, son uno de los conceptos fundamentales para que los programas creados en este lenguaje
sean mas dinámicos. Es decir que estas se puedan cambiar o modificar según las necesidades de programación.
Los condicionales hacen que si una de las condiciones creadas ocurren, quieres que el programa realice una 
determinada acción, pero si ocurre otra situación diferente a la anterior quieres que realice otra acción distinta.
DIFERENTES ESCENARIOS PROVOCAN DIFERENTES ACCIONES


EJEMPLO   
Veamos un ejemplo. El programa siguiente pregunta la edad al usuario y almacena la respuesta en la variable "edad".
Después comprueba si la edad es inferior a 18 años. Si esta comparación es cierta, el programa escribe que es menor de edad
y si es falsa escribe que es mayor de edad. 
Finalmente el programa siempre se despide, ya que la última instrucción está fuera de cualquier bloque y por tanto se ejecuta siempre
```
edad = 17
if edad < 18:
    print("Es usted menor de edad.")
else:
    print("Es usted mayor de edad.")
print("¡Hasta la próxima!")


[Es usted menor de edad.
¡Hasta la próxima!]
```

La sintaxis para crear un condicional un ejemplo:
```
temperature = 40

if temperature > 35:
    print('Aviso por alta temperatura')

[Aviso por alta temperatura]

```
[añadimos una segunda condición]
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

[Nivel naranja]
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

[Nivel naranja]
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

Para hacer que este bucle **for-in loop** se detenga utilizaremos la sentencia **break**:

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

Las listas por comprensión establecen una técnica para crear listas de forma más compacta basándose en el concepto matemático de conjuntos definidos por comprensión.

Podríamos decir que su sintaxis sigue un modelo VLC (Value-Loop-Condition) tal y como se muestra en la siguiente figura

![ListaCompresion](https://aprendepython.es/_images/list-comprehensions.png)

Un ejemplo en el que convertimos una cadena de texto con valores numéricos en una lista con los mismos valores pero convertidos a enteros. En su versión clásica haríamos algo tal que así:

```
values = '32,45,11,87,20,48'

int_values = []

for value in values.split(','):
    int_value = int(value)
    int_values.append(int_value)


int_values
[32, 45, 11, 87, 20, 48]
Ahora veamos el código utilizando una lista por comprensión:

>>>
values = '32,45,11,87,20,48'

int_values = [int(value) for value in values.split(',')]

int_values
[32, 45, 11, 87, 20, 48]
```
Condiciones en comprensiones:
También existe la posibilidad de incluir condiciones en las listas por comprensión.

Continuando con el ejemplo anterior, supongamos que sólo queremos crear la lista con aquellos valores que empiecen por el dígito 4:

```
values = '32,45,11,87,20,48'

int_values = [int(v) for v in values.split(',') if v.startswith('4')]

int_values
[45, 48]
```
También podemos configurar   varios bucles (for-in-loops) para que funcionen como una sola línea y realmente podemos generar una lista a partir de esas líneas de código.
Esto se denomina anidamiento en comprensiones
Ejemplo:
```
num_list =range (1, 11)
cubed_nums = [num**3 for num in num_list]
print (list(cubed_nums))

[1, 8, 27, 64, 125, 216, 343, 512, 729, 1000]

```
Dentro de estas líneas únicas de código podemos incluir también 
una condición.




## ¿Qué es un argumento en Python?
Los argumentos por defecto son valores que se asignan a los parámetros de una función en caso de que no se proporcionen valores para ellos al llamar a la función. Esto puede ser útil para proporcionar un valor predeterminado que la función puede usar si no se proporciona un valor específico.
Los argumentos en Python son los valores que pasamos a una función con un parámetro definido.
Los argumentos son el núcleo de una función que se establece en un programa de código según vemos en el siguiente grafico

![ImagenArgumento](https://naps.com.mx/blog/wp-content/uploads/2020/06/Funciones-en-Python.-Estructura-de-una-funci%C3%B3n.png)

En Python la asignación de argumentos se realiza por posición, esto quiere decir que el primer argumento es asignado al primer parámetro, el segundo argumento al segundo parámetro y así sucesivamente. A esta asignación la conoceremos como ‘positional argument’. Y será la forma más común de llamar a una función.

Cómo pasar un argumento en Python?
Un argumento lo puedes pasar de forma posicional o como un nombre, es decir, puedes ingresar solamente el valor del argumento en el momento de imprimir o, por el contrario, utilizar un nombre que lo defina y pasar ahí el valor que corresponde al argumento que piensas imprimir.
También tienes que ser muy explícito con el mapeo, si hay más de dos argumentos en una función deberías poner argumentos con nombre.
Ahora, cuando quieras imprimir la función con los correspondientes argumentos, deberás ingresarlo de la manera que más prefieras, teniendo en cuenta su posición o su nombre.

Un Ejemplo: 
```
def dos_parametros (uno, dos):

print (f «el valor del parámetro uno es {uno}»)

print (f «el valor del parámetro dos es {dos}»)

#para ejecutarlo

print()

dos_parametros (1, 2)

dos_parametros ( uno = 1, dos = 2)

#para la primera opción

>el valor del parámetro uno es 1

>el valor del parámetro dos es 2

#para la segunda opción

>el valor del parámetro uno es 1

>el valor del parámetro dos es 2
```
La posición es uno de los parámetros que más influyen en cómo funcionan los argumentos en Python.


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

PIP es el sistema de gestión de paquetes que se utiliza para instalar y administrar las bibliotecas externas en Python.
 Con PIP, es fácil instalar y actualizar paquetes. El sistema de gestión se asegura de que todas las dependencias se instalan correctamente y siempre mantiene todo actualizado. Además, PIP tiene una gran cantidad de paquetes disponibles, por lo que siempre puede encontrar lo que necesita.
PIP desde Python 3.4 o superior donde viene incluido por defecto con los instaladores binarios de Python. Un entorno virtual es un entorno de Python parcialmente aislado que permite instalar paquetes para que los use una aplicación en particular, en lugar de instalarlos en todo el sistema.
PIP Tambien llamado ’ the cheese shop’ or ‘Pypi’ es una herramienta clave en la administración de dependencias.

La sintaxis de PIP es muy simple. Para instalar un paquete, simplemente use el siguiente comando:
```
pip install package_name
```
Al igual que con todo en Python, Pip tiene su documentación disponible. Algunos paquetes pueden tener requisitos específicos. En los casos en los que se encuentran requisitos específicos, Pip también los maneja. La sintaxis para instalar un paquete y sus requisitos específicos es la siguiente:
```
pip install package_name[package_reqs]
```
Por ejemplo, para instalar la biblioteca pandas y sus requisitos necesarios, escribiría lo siguiente:
```
pip install pandas[all]
```
Además de permitirnos instalar y desinstalar paquetes con facilidad, PIP también nos permite actualizarlos y administrar sus versiones
Cuando instalas un paquete usando PIP, por defecto se instala la última versión disponible en PyPI (Python Package Index). Pero, ¿qué pasa si necesitas una versión específica de un paquete? Pip puede manejar esto también.

Por ejemplo, supongamos que estamos trabajando en un proyecto que requiere la versión 2.1.1 de la librería’ requests’. Podemos instalar esta versión específica usando la siguiente línea de comando:
```
pip install requests==2.1.1
```
Una vez que PiP está instalado, podemos utilizarlo para buscar y descargar paquetes de software verificados por la comunidad de Python. Por ejemplo, si queremos instalar una biblioteca popular como NumPy, todo lo que tenemos que hacer es escribir “pip install numpy” en nuestra terminal y PIP se encargará del resto. PIP descargará e instalará NumPy, con todas sus dependencias en cuestión de minutos. NumPy una biblioteca para procesar , números , cadenas  objetos.
Ejemplo de como instalar NumPy:
En el terminal o Shell 
```
Pip install numpy
```
Luego en Replit escribiremos el siguiente código para poder aplicar esta biblioteca en nuestro programa
```
Import numpy as np
num_range = np(16)
array ([0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15])
```
el array es similar a una lista, siempre llegará al número anterior al último del tramo solicitado (16), en nuestro caso del 0 al 15 



