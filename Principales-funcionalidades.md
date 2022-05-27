# Principales funcionalidades

## Elección de dificultad

En nuestro proyecto el jugador llega a elegir entre tres niveles de dificultad, los cuales están relacionados con el tamaño del laberinto. A mayor dificultad mayor es el tamaño del juego y por lo tanto mayor será el tiempo invertido en la resolución del mismo. 

Aunque solo sean tres los niveles de dificultad, con un tamaño máximo de 100x100 casillas, el generador, con unas simples modificaciones, es capaz de generar mapas superiores.

## Elección de personajes 

Otra de las funcionalidades añadidas a nuestro programa es la posibilidad de elección de personaje, el usuario podrá elegir entre dos grafismos que se exponen posteriormente.

## Minimapa

A modo de imitar funcionalidades de otros videojuegos modernos surgió la idea de que el usuario, cuando se encuentre dentro del juego, disponga de un minimapa. 

Este muestra el mapa completo sin revelar la posición del jugador dificultando la tarea de encontrar el final y obligando al jugador que se oriente dentro del mismo. 

## Generación aleatoria

Como pequeña introducción al generador se puede decir que este se basa en una función recursiva, a partir de una casilla inicio se va ramificando como si fueran las ramas de un árbol. Además de generar un mapa base, el mismo generador construye islas y portales para rellenar todos aquellos huecos que se generan en un principio.