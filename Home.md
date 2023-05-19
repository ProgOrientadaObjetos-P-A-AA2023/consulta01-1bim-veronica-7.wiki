Welcome to the consulta01-1bim-veronica-7 wiki!
[Objetos en Python!!! Trabajo detallado en el siguiente enlace.](https://docs.google.com/document/d/1CPCL8mZlMLCNniAZYE_KbKuRPnr59cqf/edit?usp=sharing&ouid=102156846905232562832&rtpof=true&sd=true)


Introducción del trabajo.

Programación Orientada a Objetos
¿Qué es la programación orientada a objetos en Python?
La programación orientada a objetos (POO) es un paradigma de programación en el que podemos pensar en problemas complejos como objetos, cuando hablamos de POO se hace referencia a un conjunto de conceptos y patrones que utilizamos para resolver problemas con objetos.
Se puede entender la programación Orientada a objetos (POO) como una forma especial de programar, ya que esta se acerca más a cómo expresaremos las cosas en la vida real, a diferencia que en otros tipos de programación.
Un objeto en Python es una colección única de datos (atributos) y comportamiento (métodos). Puedes pensar en los objetos como cosas reales que te rodean. Por ejemplo, se puede considerar una bicicleta:


Como se puede observar, los atributos son las características individuales que diferencian un objeto de otro y determinan su apariencia, estado u otras cualidades, mientras que los métodos son acciones o procesos que permite efectuar el objeto. 
Este es el concepto central de la programación orientada a objetos. Se construyen objetos que almacenan datos y contienen tipos específicos de funcionalidad.
¿Cómo se piensa en objetos?
Pensar en términos de objetos es muy parecido a cómo lo haríamos en la vida real. Por ejemplo, vamos a pensar en un coche para tratar de orientarlo en un esquema de POO.
Diríamos que el coche es nuestro objeto principal el cual posee una serie de características, como podrían ser el color, el modelo o la marca. Además, tiene una serie de funcionalidades asociadas, como pueden ser ponerse en marcha, parar o aparcar.
Por tanto, pensar en objetos requiere analizar qué elementos vas a manejar en tus programas, tratando de identificar sus características y funcionalidades.
Clases y métodos en Python
Clases:
Para crear un objeto primero debemos definir la clase que lo contiene. Podemos pensar en la clase como un molde con el que se crean nuevos objetos (instancias) de ese tipo. Cada instancia de clase puede tener atributos adjuntos para mantener su estado. Las instancias de clase también pueden tener métodos (definidos por su clase) para modificar su estado.

Una clase es un tipo de dato definido por el usuario, y la crear instancias de una clase hace relación a la creación de objetos de ese tipo. Las clases y los objetos son considerados los principales bloques de desarrollo para Python, el cual es un lenguaje de programación orientado a objetos.
¿Cómo crearíamos una clase en Python? La estructura de clase más simple en Python luciría de la siguiente manera:


class ClassName:
    statements


Como puedes ver, la definición de una clase comienza con la palabra clave class, y ClassName sería el nombre de la clase o identificador. Ten en cuenta que el nombre de la clase sigue las mismas reglas que los nombres de variables en Python, es decir, sólo pueden comenzar con una letra o un subrayado _ , sólo pueden contener letras, números o guiones bajos. Además, se recomienda que los nombres de las clases estén capitalizados (empiezan en letra mayúscula).
Ahora vamos a definir una clase Persona (persona), que por el momento no contendrá nada, excepto la declaración de pass. Según la documentación de Python:
La sentencia pass no hace nada. Puede ser utilizada cuando se requiere una sentencia sintácticamente, pero el programa no requiere acción alguna.


class Persona()
    pass


Para crear una instancia (objeto) de esta clase, simplemente haremos lo siguiente:


andres = Persona()


Esto significa que hemos creado un nuevo objeto andres del tipo Persona. Date cuenta de que para crear un objeto solo debemos escribir el nombre de la clase, seguido de unos paréntesis.
Métodos:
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
Podemos pasar más de un argumento al método, vamos a imprimir el nombre y la escuela en un solo método:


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
