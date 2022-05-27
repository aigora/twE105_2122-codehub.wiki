# Generación aleatoria
## Introducción
Este es uno de los grandes pilares de nuestro laberinto y lo que nos puede diferenciar de otros laberintos. La idea inicial se basa en que cada vez que una persona inicie una partida no le recuerde a ninguna partida anterior, para esto es necesario que cada vez se genere un laberinto sea completamente aleatorio y a partir de estructuras básicas muy pequeñas de manera que no puedan ser diferenciadas de manera simple.

## Funcionamiento y funciones principales 
### Conceptos previos
#### Estructura casilla
La estructura casilla es la base de este programa, aparece numerosas veces y se utiliza al mismo nivel que otros tipos de memoria, la podemos encontrar
como retornos de funciones, entradas de funciones y vectores de casillas.
Su estructura es la siguiente:


    typedef struct {

        int x;

        int y;

    } casilla;


Al tratarse de un plano es evidente que su contenido serán dos coordenadas 'x' e 'y'. La única diferencia aparente entre estas coordenadas y las coordenadas de unos ejes cartesianos es la inversión del eje y, de esta manera a mayor valor de y, mas abajo se encuentra una casilla. La notación correcta para sacar el valor de una matriz seria `matriz[casilla.y][casilla.x]`.

#### Dirección
La dirección en este programa es un entero que puede tomar los siguientes valores: 0,1,2,3, que significan arriba, derecha, abajo, izquierda respectivamente. Este concepto también es muy utilizado en todo el programa como entrada y salida de tanto funciones auxiliares como principales.

### Explicación

La función que inicia la generación del mapa es:

`void crear ( int matriz [filas][columnas], int col, int fil);`

esta función parte de una matriz y su número de columnas y filas. Para empezar convierte la matriz en una matriz nula `matriznula(matriz, col , fil );` y selecciona una casilla inicial de manera aleatoria.

La siguiente función involucrada es:

`casilla iniciocasilla(int matriz[filas][columnas], casilla inicio, int *valor);`

Esta función se encarga de generar la primera fase del laberinto hacia una dirección aleatoria. 

![image](https://user-images.githubusercontent.com/101057645/170729691-740f85df-b81e-4b45-ba0b-f46d3ddba026.png)

Aunque en esta representación aparecen solo el símbolo `#`, realmente existe todo un código numérico:
Se utiliza el 0 para todas aquellas casillas vacías, el 1 para los caminos transitables, el 2 para las paredes, el 3 para la casilla inicial y los siguientes números se irán explicando a medida que salgan. 

Entonces, una vez ejecutada la función casilla inicial se ejecutara la función:

`void seguir( int matriz [filas][columnas],  casilla posicion, int dire);`

Esta función se utiliza como función recursiva y es la base de toda la generación aleatoria, esta función tiene como entrada la matriz, la casilla en que se quiere ejecutar y la dirección en que se va a ejecutar.   

La función seguir a partir de las entradas obtenidas construirá sobre la matriz una de las estructuras existentes de manera aleatoria, estas estructuras 
son: camino, giro o difurcacion. Después de esto se llamará a si misma en la parte de la estructura pertinente para que el bucle siga indefinidamente.
Una observación pertinete es que al difurcarse, la función se llamará a si misma en dos puntos, creando así dos ramas de creación. 

Cabe mencionar que antes que todo esto, la función seguir se encarga de comprobar `Bool comprovar ( int matriz [filas][columnas], casilla siguiente);` que tiene espacio para construir la estructura y si no es así procede a cerrar la rama `void cerrar( int matriz[filas][columnas], casilla posicion );`


Ahora podemos observar una sucesión de funciones seguir: 

![image](https://user-images.githubusercontent.com/101057645/170740001-7772009e-19a8-4011-b113-265787c1ecbf.png) Camino recto

![image](https://user-images.githubusercontent.com/101057645/170740072-09f4499f-4ff3-40de-898c-673e484b688b.png) Camino recto

![image](https://user-images.githubusercontent.com/101057645/170740225-b143caab-44fd-4357-8328-dc0f964ea032.png) Difurcación recto e izquierda

![image](https://user-images.githubusercontent.com/101057645/170740277-37cca4de-8459-4a53-b4fa-680879d4d441.png) Cierre de camino

![image](https://user-images.githubusercontent.com/101057645/170740319-5c775910-0cc7-4cbd-8737-574786eca049.png) Camino recto

![image](https://user-images.githubusercontent.com/101057645/170740351-de4c0a2e-ea41-4632-977e-1ea3926a7ccd.png) Difurcación recto e izquierda

![image](https://user-images.githubusercontent.com/101057645/170740556-00379816-5a37-4522-9270-b4e5e88b5949.png) Isla completa

La función seguir además de todo lo anteriormente mostrado también comprueba si la casilla cerrada puede ser viable para el final del laberinto (en función de la cantidad de pared que tiene alrededor) y si esta lo es, marca la casilla con el valor -1 (F).

En esta situación todas las funciones "seguir" ya han terminado y volveriamos a la función crear. En una fase inicial el generador de laberintos se terminaba en esta situación pero esto tenia un problema ya que podria darse la situación en que el mapa quedase prácticamente vacio. Ante esta situación y tendiendo una erramienta tan potente como la función seguir se nos ocurrió la idea de generar islas.

Así la función crear ahora hace un barrido por todo el mapa en busca de una superficie suficientemente grande para iniciar de nuevo el proceso. Pero antes se encarga de sustituir el valor de una casilla F (-1) por 4, de tal manera que al empezar esta isla, su casilla inicial, también tenga el valor 4, vinculado así dos casillas del mapa. 

![image](https://user-images.githubusercontent.com/101057645/170743197-bb67d09f-826c-4273-9f7f-6e81ae8355e8.png)

Una vez más, la función seguir es llamada hasta que esta termine con su recursividad 

![image](https://user-images.githubusercontent.com/101057645/170743413-66122a32-1e32-4633-a7ee-3a08b0097643.png)

Y al terminar este proceso volvemos a empezar hasta que no quede espacio libre (o suficiente espacio libre) en la matriz. 


![image](https://user-images.githubusercontent.com/101057645/170744237-eb7c8780-3a3a-40d4-9bb7-e0afa6fabed7.png)

E= Final del laberinto. 




 










