Welcome to the primary_test wiki!

Los tests se realizaron con Cucumber y un modulo de PageObject llamado PageFactory todo con el lenguaje de Ruby.

Para la ejecución de los test se creo dos features para frontend y backend donde, para el primer caso, podemos ver los escenarios para el Ejercicio 1 y 2.
Para ejecutar los mismos se debe ejecutar la siguiente linea de código en consola: 
1. cucumber -t @frontend
1. cucumber -t @backend

Cada perfil sabe que feature ejecutar para poder ver lo pedido de forma separada.

Se creo un transform, dentro de support llamado parameter_types.rb, para los menú, las categorías, subtegorías y ubicación para que el step pueda reconocer de forma fácil y sencilla cualquiera de estas opciones con solo escribirla en el feature de cucumber. 
Dentro de cada feature esta todo lo pedido en el archivo "Ejercicio Automation Remoto.pdf" que se brindó.
Dentro de step_definitions están separados por frontend y backend para su fácil reconocimiento.

Enjoy!
Magali