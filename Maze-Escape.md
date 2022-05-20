# Tokens:
-Para no hacer tan simple y predecible el laberinto hemos añadido ciertas casillas que ofrecen cambios en el juego.
## Generación:

-El laberinto se basa en una matriz aleatoria con valores de 1 o 0. Los 1 son muros y los 0 son espacios por lo que los tokens se han de generar en los espacios para no romper el laberinto teniendo así un valor también de 0 matricialmente. Se escanea la matriz del laberinto ya creada en busca de espacios y con dos bucles for anidados que van de 0 a altura y de 0 a anchura. Si se detecta un 0 se suma una unidad a un contador de espacios.

-Se generan varios valores aleatorios, uno para cada token. Estos valores van espaciados en intervalos de 20 en 20 para evitar superposiciones. Además no se pueden generar ni en el inicio ni en el final del laberinto.
Escaneo y detección:
```
    for(i = 1; i < alt; i++)
    {
        for(j = 1; j < anch; j++)
        {
            if(maze[i][j]==0)
            {
              esp++;
              salida_i=i;
              salida_j=j;
            }
            if(esp==T1)
            {
                *Tk1_i=i;
                *Tk1_j=j;
                maze[i][j]=0;
            }
            if(esp==T2)
            {
                *Tk2_i=i;
                *Tk2_j=j;
                maze[i][j]=0;
            }
            if(esp==T3)
            {
                *Tk3_i=i;
                *Tk3_j=j;
                maze[i][j]=0;
            }
            if(esp==T4)
            {
                *Tk4_i=i;
                *Tk4_j=j;
                maze[i][j]=0;
            }
            if(esp==TP1)
            {
                *TP1_i=i;
                *TP1_j=j;
                maze[i][j]=0;
            }
            if(esp==TP2)
            {
                *TP2_i=i;
                *TP2_j=j;
                maze[i][j]=0;
            }
        }
    }
```
-Si el contador de espacios alcanza los valores dados aleatoriamente para cada token se sacan las coordenadas del espacio que ha activado el valor y ahí se coloca el token. En caso de que el personaje pase por dichas coordenadas se activa el token.

Los tokens están fuera de los espacios de inicio y final del laberinto.



