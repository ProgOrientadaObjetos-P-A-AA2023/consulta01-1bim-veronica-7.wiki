## Clases:

Para crear un objeto primero debemos definir la clase que lo contiene. Podemos pensar en la clase como un molde con el que se crean nuevos objetos (instancias) de ese tipo. Cada instancia de clase puede tener atributos adjuntos para mantener su estado. Las instancias de clase también pueden tener métodos (definidos por su clase) para modificar su estado.

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-veronica-7/assets/130590540/6e827af7-f72c-4703-89d9-b207539b59cb)

Una clase es un tipo de dato definido por el usuario, y la crear instancias de una clase hace relación a la creación de objetos de ese tipo. Las clases y los objetos son considerados los principales bloques de desarrollo para Python, el cual es un lenguaje de programación orientado a objetos.

_¿Cómo crearíamos una clase en Python?_ 

La estructura de clase más simple en Python luciría de la siguiente manera:

class ClassName:
    statements

Como puedes ver, la definición de una clase comienza con la palabra clave class, y ClassName sería el nombre de la clase o identificador. Ten en cuenta que el nombre de la clase sigue las mismas reglas que los nombres de variables en Python, es decir, sólo pueden comenzar con una letra o un subrayado_ , sólo pueden contener letras, números o guiones bajos. Además, se recomienda que los nombres de las clases estén capitalizados (empiecen en letra mayúscula).

Ahora vamos a definir una clase Persona (persona), que por el momento no contendrá nada, excepto la declaración de pass. Según la documentación de Python:
La sentencia pass no hace nada. Puede ser utilizada cuando se requiere una sentencia sintácticamente, pero programa no requiere acción alguna.

class Persona()
    pass

Para crear una instancia (objeto) de esta clase, simplemente haremos lo siguiente:

andres = Persona()

Esto significa que hemos creado un nuevo objeto andres del tipo Persona. Date cuenta de que para crear un objeto solo debemos escribir el nombre de la clase, seguido de unos paréntesis. (parzibyte, 2019)

## Métodos:

Los métodos son cómo funciones en Python, ya que se definen con la palabra clave def y cuentan con el mismo formato que las funciones. En nuestra clase, vamos a definir un método que imprima el nombre (nombre) y la escuela (escuela) de una persona (Persona). La clase se verá de la siguiente manera:

class Persona:
    nombre = ‘ ’
    escuela = ‘ ’

    def print_nombre(self):
        print self.nombre

    def print_escuela(self):
        print self.escuela

adres = Persona()
andres.nombre = ‘Andres’
andres.escuela = ‘Universidad de la vida’
andres.print_nombre()
andres.print_escuela()

He mencionado anteriormente que los métodos son como funciones. Sin embargo, la principal diferencia que posee Python es que los métodos necesariamente deben tener un argumento llamado self, que se refiere al objeto del método que se está llamando (objeto =  andres). En la llamada que se le hace al método, no necesitamos pasar self como un argumento, Python se encargará de eso por nosotros pero, si no ponemos self como argumento en print_nombre(), Python arrojará un error.
Podemos pasar mas de un argumento al método, vamos a imprimir el nombre y la escuela en un solo método:

class Persona:
    nombre = ‘ ’
    escuela = ‘ ’

    def print_informacion(self, nombre, escuela):
        print self.nombre
        print self.escuela

adres = Persona()
andres.nombre = ‘Andres’
andres.escuela = ‘Universidad de la vida’
andres.print_informacion(andres.nombre, andres.escuela)

(Alvarez, 2021)

## Métodos set y get:
Los métodos son funciones que están definidas dentro de una clase y operan sobre los atributos de la misma, también permiten definir el tiempo, las funcionalidades o responsabilidades de la clase.

El objetivo de un método dentro de las clases y objetos en Python es ejecutar las actividades que tiene encomendadas la clase a la que pertenece.
Los atributos de un objeto se modifican mediante un llamado a sus métodos.
Existen dos tipos de métodos:

• Getters: en este tipo de método dentro de las clases y objetos en Python, el primer método retorna un valor. Los getters normalmente incluyen la palabra “get” en el nombre del método, a modo de cápsula informativa.

• Setters: estos métodos reciben un parámetro y este parámetro es asignado al atributo nombre. Al igual que con el anterior, se acostumbra a incluir la palabra “set” en el nombre del método. (Redacción KeepCoding, 2022)

## Bibliografía

Ali, A.-R. (25 de Febrero de 2016). envatotuts+. Obtenido de https://programacion.net/articulo/como_funcionan_las_clases_y_objetos_en_python_1505

Alvarez, M. A. (18 de Septiembre de 2021). desarrolloweb.com. Obtenido de https://desarrolloweb.com/articulos/499.php

parzibyte. (30 de Junio de 2019). Parzibyte's blog. Obtenido de https://parzibyte.me/blog/2019/06/30/clases-constructores-python-poo/

Redacción KeepCoding. (1 de Diciembre de 2022). KEEPCODING. Obtenido de https://keepcoding.io/blog/como-funcionan-las-clases-y-objetos-en-python/




