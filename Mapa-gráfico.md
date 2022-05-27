# Creación de la versión gráfica del Mapa

## Bloques básicos

![bloque](https://user-images.githubusercontent.com/101057645/170779596-55c49380-b530-4da0-acdf-67eaec53ec84.png)
![bloque1](https://user-images.githubusercontent.com/101057645/170778951-3dcb2c5d-326f-4258-a8f0-ba84627b9fee.png)
![bloque2](https://user-images.githubusercontent.com/101057645/170779470-94c03a8e-1785-4971-be37-d55ae2778947.png)
![bloque3](https://user-images.githubusercontent.com/101057645/170779489-8da67287-d96a-4fb0-8e4d-c0c38cb46239.png)
![bloque4](https://user-images.githubusercontent.com/101057645/170779491-0ebcbb6c-6c9d-47cd-83f8-0f1cafb6907f.png)
![fin](https://user-images.githubusercontent.com/101057645/170779493-683fdbac-47df-4a2e-99f4-93b810817214.png)
![inicio](https://user-images.githubusercontent.com/101057645/170779494-023ba9c6-6775-4828-96c7-1a0a3bf74f5e.png)
![portal](https://user-images.githubusercontent.com/101057645/170779496-9d58c761-e309-410e-bff1-a7bba48df2a5.png)

Estos son todos los bloques redimensionados de 16x24 pixeles utilizados para la generación de la versión gráfica del laberinto. Estos bloques son completamente originales creados a partir del dificultoso programa paint.

## Funciones gráficas
### Cargar mapa
Una de las principales funciones gráficas es:
 `cargarmapa(SDL_Surface *smapa, int col,int fil, int mapa[N][N])`.

Esta función tiene como entrada una superficie la cual se encuentra vacía, el número de filas y columnas y el mapa en su versión matriz. 
"cargarmapa" como su nombre indica, carga en la superficie smapa una versión gráfica del mapa.

Esta función empieza cargando todas las imágenes previamente mostradas y continua haciendo un barrido por toda la matriz. En función de los diferentes valores de la matriz, se cargará en la superficie una imagen u otra. Generalmente, si un valor concreto de la matriz es 1, se imprime un trozo de camino; si es 3, un trozo de camino con una lápida indicando el inicio; si es 255, el ataud indicando el final y si es un valor entre el 4 y 255, imprime un portal.

Cabe mencionar que la versión que se imprime del camino no es siempre la misma, esta va alternando de manera aleatoria entre los diferentes prototipos para dar dinamismo al juego. 

También podemos observar que los bloques no tiene una forma cuadrada. Estos son creados específicamente para dar un efecto de profundidad en el juego.
A la hora de cargar el mapa, la función recorre e imprime de arriba a abajo, de esta forma, como si de tejas se tratara, los bloques se van solapando en los caminos verticales dejándolos así en bloques cuadrados y en los caminos horizontales lucen una especie de altura, dando la sensación de que sean baldosas flotantes. 

![image](https://user-images.githubusercontent.com/101057645/170782042-50aa14d4-b0f7-41cf-980c-004bcc6b5352.png)

Es importante el uso de la función de SDL `SDL_SetColorKey()`, que permite eliminar ciertos colores de una imagen dejando así visible el fondo. 

### Visionado del juego

Una vez cargado el mapa toca verlo combinado con todos los elementos: mapa, personajes y fondo. Para ello se utiliza la función:

`void represent(SDL_Surface *smapa,SDL_Surface *fondo, SDL_Surface *personaje,SDL_Surface *principal, casilla posicion, SDL_Window *ventana, int w, int h, int M, int dire);` 

Esta función tiene como entradas: el mapa, el fondo, el personaje, la superficie principal, la ventana, el número de bloques horizontales, el número de bloques verticales, el tamaño de la matriz y la dirección.

Más que explicar el funcionamiento concreto de esta función, trataremos de explicar que representa en pantalla. 

Para empezar, esta función es capaz de reproducir el juego con diferentes campos de visión aunque esta funcionalidad no se ve aplicada en el juego

![image](https://user-images.githubusercontent.com/101057645/170783143-ac6a8048-803b-4a48-892c-306b65743be6.png)
![image](https://user-images.githubusercontent.com/101057645/170783283-51cd323a-5919-44e0-9d5f-74d3cddb7a02.png)

Esta función trata de imprimir el personaje por encima del mapa y por encima del fondo, pero además, al movernos por el mapa nos podemos dar cuenta de que el fondo se desplaza mas lento respecto del mapa, dando la impresión de que este se encuentra más lejos. 

Este se trata de un juego completamente serial, es decir, no existe un concepto de tiempo y no ocurre ningún evento sin la participación del usuario. Aún así hemos implementado una especie de animación dentro del juego, ya que al desplazarnos entre dos casillas esta función muestra un número de fotogramas intermedios en los cuales el personaje se encuentra en transición.

### Minimapa

![image](https://user-images.githubusercontent.com/101057645/170784380-1b8efda6-0944-4b82-a4a2-98caaf86a6eb.png)

La función,

`void minimapa( SDL_Surface *smapa,SDL_Surface *fondo, SDL_Surface *principal, SDL_Window *ventana );`

reutiliza el mapa cargado anteriormente para imprimirlo completo en la superficie principal, de manera que el usuario pueda ver como es el mapa sin saber completamente donde se encuentra.

### Fondo del menú

El fondo del menú es otro ejemplo de la combinación de la generación aleatoria y su versión grafica, para ello se utiliza la función:

´void crearfondo(SDL_Surface **entrada);´

![image](https://user-images.githubusercontent.com/101057645/170788717-7f315274-d342-4a15-aea1-5075325b1801.png)

Esta función crea un mapa con las proporciones ideales para cubrir el fondo del menú. La entrada, ya transparentada, se le implanta por debajo esta generación.

 


