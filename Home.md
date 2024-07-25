# Herencia y Polimorfismo en Python

***
La programación orientada a objetos en Python permite la creación de clases que pueden heredar propiedades, métodos y comportamientos de otras clases existentes. La herencia es una característica fundamental que facilita la creación de clases derivadas a partir de una clase base.

En Python, la herencia se implementa de manera sencilla mediante la creación de una nueva clase que incluye el nombre de la clase base entre paréntesis después del nombre de la nueva clase. Esto permite que la clase derivada herede los atributos y métodos de la clase base.

El polimorfismo, por su parte, permite el uso intercambiable de objetos de diferentes clases, permitiendo que el mismo método o función opere sobre distintos tipos de objetos sin necesidad de conocer sus detalles internos. Este concepto está estrechamente ligado a la herencia y a la sobrescritura de métodos.

La sobrescritura de métodos es una técnica que permite a una clase derivada modificar el comportamiento de los métodos heredados de la clase base. Esto se logra definiendo un método con el mismo nombre en la clase derivada. Cuando se invoca el método en un objeto de la clase derivada, Python buscará primero la definición en esa clase; si no la encuentra, buscará en la clase base.

Además, en Python es posible acceder a los métodos heredados de la clase base usando la función 'super()'. Esto permite invocar métodos de la clase base directamente desde la clase derivada, facilitando la reutilización de código y la personalización de funcionalidades.

***
## Herencia
En Python, la herencia se implementa creando una clase que hereda las propiedades y métodos de otra clase, usando la palabra clave super para referirse a la clase padre. Por ejemplo, una clase Perro puede heredar de una clase Animal, obteniendo sus propiedades y métodos, y añadiendo características adicionales específicas de Perro.

![Captura de pantalla 2024-07-25](https://github.com/user-attachments/assets/c14a6ccb-f58b-430c-9929-03e5945078f6)

En este ejemplo, la clase Perro hereda las propiedades de la clase Animal al declarar (Animal) en su definición. Además, sobrescribe el método 'hacer_sonido', haciendo que este método muestre 'El perro hace guau guau' en lugar de 'Este animal hace algún sonido'.

Esto implica que, al instanciar un objeto de la clase Perro, podemos utilizar tanto las propiedades y métodos heredados de la clase Animal como las nuevas propiedades y métodos específicos de la clase Perro.

![Captura de pantalla 2024-07-25 172707](https://github.com/user-attachments/assets/e3726503-c3d1-4ef5-bd91-b78bd6c3858b)

La herencia permite modificar o agregar nuevos métodos y atributos en la clase hija sin alterar la clase padre. En el ejemplo anterior, la clase 'Perro' sobrescribió el método 'hacer_sonido' e introdujo una propiedad adicional llamada 'raza', que no existe en la clase Animal.

***

## Polimorfismo
El polimorfismo en la programación orientada a objetos permite que diferentes objetos respondan de manera distinta a la misma llamada de método, lo que aumenta la flexibilidad del código. En Python, esto se logra mediante clases y funciones. Una ventaja del polimorfismo es que facilita la escritura de código genérico y reutilizable. Por ejemplo, si tenemos una clase 'Mascota' con un método 'saludar()', y varias clases como 'Perro' y 'Gato' que heredan de 'Mascota', cada una puede implementar saludar() a su manera. Así, al llamar a saludar() en un objeto Perro o Gato, se ejecutará la versión correspondiente de cada clase. Este enfoque permite trabajar con objetos de diferentes tipos sin conocer sus detalles específicos.

Como ejemplo, consideremos una clase abstracta Figura con un método 'area()'. Podemos crear subclases como Cuadrado, Círculo, y Triángulo, cada una implementando el método 'area()' para calcular su propia área, demostrando cómo el polimorfismo permite manejar diferentes formas de manera uniforme.

![Captura](https://github.com/user-attachments/assets/b5141024-8434-4be5-8283-eeb05eccbbff)

Una vez que hemos definido nuestras clases, podemos crear un método que acepte cualquier objeto del tipo 'igura' y utilizar el método 'area()' para calcular el área de esa figura específica.

![Captura de pantalla 2024-07-25 174107](https://github.com/user-attachments/assets/5a745015-40c3-47f5-a21a-f090472e5d0a)

Ahora, podemos crear cualquier objeto de tipo Figura y pasarlo a nuestro método calcular_area().

![Captura de pantalla 2024-07-25 174202](https://github.com/user-attachments/assets/17297af1-bac6-4213-b2ad-bb5679d24e8a)

Esto proporcionará los resultados específicos, calculando el área para cada una de nuestras figuras.

***

## Referencias
1. Lutz, Mark. Learning Python. O'Reilly Media, 2013.
2. Zelle, John M. Python Programming: An Introduction to Computer Science. Franklin, Beedle & Associates Inc., 2017.
3. Beazley, David, y Brian K. Jones. Python Cookbook. O'Reilly Media, 2013.


