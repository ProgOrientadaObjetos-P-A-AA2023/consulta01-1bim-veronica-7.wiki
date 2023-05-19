## Constructores en Python

Los constructores se utilizan para poder crear instancias sobre los objetos de una clase. La función de los constructores es asignar valores a los elementos de clase cuando se crea un objeto de esa misma clase. Cuando un objeto se crea en Python, se inicializa el constructor con la siguiente instrucción: 

def __init__(self):

Existen dos tipos de constructores: uno es el constructor por defecto, al cual no se puede agregar ningún argumento; mientras que el segundo constructor, es el constructor parametrizado, cuando ingresa su primer parámetro siempre va a ser del propio objeto, es decir, self. El resto de los parámetros los ingresa el usuario o programador.
(Redacción KeepCoding, KEEPCODING, 2022)

_¿Cómo definir un constructor Parametrizado¬?_

Ahora conocemos que existen dos tipos de constructores, es muy fácil definir un constructor en Python. Para ello utilizamos la instrucción anteriormente señalada y, siguiendo la información brindada sobre el segundo tipo de constructor, lo construimos de la siguiente forma:

def __init_(self, numero, id):

Podemos ver que el constructor posee tres parámetros.
Nos encontramos con el método init, que define el constructor de la clase; los dos parámetros, que son el self y el número.

Ejemplo:

class Mascota:
    nombre = ‘ ’
    edad = 0

    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad
        # Constructor.

    def saludar(self):
          print(“¡Hola! Me llamo {} y tengo {} años de edad”.format(
              self.nombre, self.edad))

mascota = Mascota(“Bolita”, 3)
mascota.saludar()
otra_mascota = Mascota(“Pelusa”, 1) 
otra_mascota.saludar()

(parzibyte, 2019)



## Bibliografía

parzibyte. (30 de Junio de 2019). Parzibyte's blog. Obtenido de https://parzibyte.me/blog/2019/06/30/clases-constructores-python-poo/

Redacción KeepCoding. (27 de Junio de 2022). KEEPCODING. Obtenido de https://keepcoding.io/blog/como-definir-un-constructor-en-python/



