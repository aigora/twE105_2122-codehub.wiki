# Registro

Para la implementación del uso de archivos, RandoMaze cuenta con la función:

`void semilla();`

esta función se encarga de generar una semilla a partir de una función del tiempo para la generación de números aleatorios. Además va escribiendo en un archivo de registro la semilla utilizada en cada partida así como la fecha y hora de la misma.

    FILE *pf;
    pf = fopen("registro.txt", "a");

    fprintf(pf, "%i --> %s \n" , tiempo, ctime(&t));

    fclose(pf);  

Registro:

    1653502944 --> Wed May 25 20:22:24 2022
 
    1653502973 --> Wed May 25 20:22:53 2022
 
    1653503043 --> Wed May 25 20:24:03 2022
 
    1653503064 --> Wed May 25 20:24:24 2022
 
    1653503138 --> Wed May 25 20:25:38 2022