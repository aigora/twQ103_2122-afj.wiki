Bienvenido a la UPM's SCAPE ROOM, en este juego se pretende obtener la mejor puntuación a través de preguntas de diferentes tipos para así conseguir sacar adelante la carrera(con la intención de resolver todos los objetivos impuestos para este programa).

Para  comenzar, establecidos los include necesarios para poder desarrollar el programa.

![include ](https://user-images.githubusercontent.com/60856311/170730996-a992f340-2c3d-4225-8fb8-e9aa72e9a87d.jpg)

En relación al vector de estructuras, desarrollo el mismo de la forma:

![Cap struct valores](https://user-images.githubusercontent.com/60856311/176920060-5ae9f652-7a77-42ce-b575-ba28e6f7116b.jpg)

Para continuar, decidimos desarrollar dos estructuras que nos permitan por un lado emplear el nombre y apellidos del usuario, y por otro, los contadores y la aleatoriedad de la partida.

![Estructuras](https://user-images.githubusercontent.com/60856311/170731665-3d6d8e3b-d1a3-409c-a885-8d0642f41c58.jpg)

A partir de las estructuras comenzamos a desarrollar varias funciones. La primera de ellas, será la correspondiente al menú, donde veremos diferentes opciones que tendremos en cuenta  posteriormente.

![Funciones](https://user-images.githubusercontent.com/60856311/170732353-deb91190-ed76-4619-9adf-27d025f63afd.jpg)

Tras dichas funciones, comenzamos declarando las variables, respuestas a pedir... que van a ser empleadas a continuación en el int main.

![Int main](https://user-images.githubusercontent.com/60856311/170737496-ba2fb67b-5849-4e0d-9572-cc1bf2410a76.jpg)

En relación al vector de estructuras, se desarrolla en base a dos bucles y imprimiendo el mismo:

![Cap  expectativa](https://user-images.githubusercontent.com/60856311/176920669-00de8d59-7f65-455b-a66a-52b674136029.jpg)

Para que este int main funcione, es necesario explicar previamente la función menú, empleada para desarrollar el mismo a partir de 3 opciones concretas.

 ![Menú](https://user-images.githubusercontent.com/60856311/170739036-5a4495fd-b64f-4502-b6dd-1d0623bf4aea.jpg)

Para emplear dichas opciones, emplearemos el siguiente método:

![Opciones](https://user-images.githubusercontent.com/60856311/170739666-e870b9e0-fc95-433d-8f4c-4499f91a9a75.jpg)

En la primera opción, tendrá lugar el fichero, el cual considerará como 'nulo' en caso de que la condición inicial sea igual a cero, regresando al inicio del programa. En caso de que dicho valor sea de 1, entrará en valor la función aleatorio(la cual permitirá que aparezcan salas de forma aleatoria al realizar el juego desde  la sala 1 a la 41). Esta función aleatoria es la siguiente:

![Aleatorio](https://user-images.githubusercontent.com/60856311/170740582-ff3eb1ae-c726-4352-a2f9-6b2a225eaab5.jpg)

Finalmente, una vez desarrollada la aleatoriedad de las salas, cabe mencionar la posibilidad de encontrarnos antes dos tipos de salas, las cuales son las siguientes:

1- Salas de elección/opción:

![Elección](https://user-images.githubusercontent.com/60856311/170741157-9faf4f76-7240-465e-a342-cc4049e3a0b6.jpg)

2- Salas de respuesta:

![Respuesta](https://user-images.githubusercontent.com/60856311/170741352-459ae45c-1b7a-4f82-8914-466340ffb868.jpg)

De esta forma habremos acabado el programa una vez se han dejado hechas las 41 salas a jugar para este juego.

                                        





