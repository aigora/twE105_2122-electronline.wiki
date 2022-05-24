# Ideas generales de generación
El laberinto se genera a partir de una matriz auxiliar de enteros que comtiene la información de los elementos del laberinto. Sin contar la generación de tokens, esta matriz contiene 0 y 1. Los 0 funcionan como información para crear caminos y los 1 para crear muros.

# Proceso de generación
La idea principal es hacer una matriz de tamaño variable (Para este proyecto hemos encontrado que lo óptimo es una matriz cuadrada 21x21), y rellenarla de 1 (muros). 
```
    for (i = 0; i < alt; i++)
    {
        for(j = 0; j < anch; j++)
            maze[i][j] = 1;
    }
```
Una vez con la matriz creada y llena de muros, le aplicamos una función que cree los caminos del laberinto.
La idea detrás de la función es empezar en un punto decidido por el usuario, desde el cual se observarán las 4 direcciones posibles de forma aleatoria. Si la dirección es válida, rellenará dos ceros en esa dirección y volverá a llamar la función desde ese nuevo punto. Si la dirección no es válida probará con otras direcciones hasta dar con una posible. Si todas las direcciones están ocupadas, volverá atrás hasta encontrar una dirección posible. La función acaba cuando no detecta ninguna dirección posible en ninguna casilla.

# Generación de direcciones aleatorias.
No queremos que el laberinto siga un patrón fijo, así que es necesario crear un vector que contenga las 4 direcciones posibles, que se rellene de forma aleatoria y sin repetición cada vez que se llama la función. 
```
for(k=0;k<4;k++)
{
    int num = 1 + rand()%4; //genera un numero aleatorio para el vector dirección
      for(p=0; p < k; p++)  // Verifica si no se ha generado antes
          if(num==direc[p])
          {
             num = 1 + rand()%4;
             p=-1;
          }
   direc[k] =num;
}
```

# Generación de caminos
Para generar los caminos, utilizaremos un bucle **switch** que según el valor de el vector dirección genere 0. Lo primero que hará es verificar el camino elegido. Si el camino es posible, cambiará los dos siguientes valores en esa dirección en 0, y volverá a llamar la función en ese nuevo punto. Por otro lado, si no es posible detiene la iteración actual y vuelve al principio del bucle para realizar otra iteración.
```
switch(direc[i]){ // crea caminos en el laberinto
   case 1: //Arriba
       if (r - 2 <= 0) // si dos celdas más arriba está ocupado o no
        continue;
       else if (maze[r - 2][c] != 0){ //ocupa las dos de arriba
        maze[r - 2][c] = 0;
        maze[r - 1][c] = 0;
        recursion(r - 2, c, anch, alt, maze);
       }
       break;

    case 2: //Derecha
       if (c + 2 >= anch - 1)  // si dos celdas a la derecha está ocupado o no
        continue;
       else if (maze[r][c + 2] != 0){ //ocupa las dos de la derecha
        maze[r][c + 2] = 0;
        maze[r][c + 1] = 0;
        recursion(r, c + 2, anch, alt, maze);
       }
       break;

    case 3: //Abajo
       if (r + 2 >= alt - 1)  // si dos celdas más abajo está ocupado o no
        continue;
       else if (maze[r + 2][c] != 0){ //ocupa las dos de abajo
        maze[r + 2][c] = 0;
        maze[r + 1][c] = 0;
        recursion(r + 2, c, anch, alt, maze);
       }
       break;

    case 4: //Izquierda
       if (c - 2 <= 0)  // si dos celdas a la izquierda está ocupado o no
        continue;
       else if (maze[r][c - 2] != 0){ //ocupa las dos de la izquierda
        maze[r][c - 2] = 0;
        maze[r][c - 1] = 0;
        recursion(r, c - 2, anch, alt, maze);
       }
       break;

    }
```
# Función final
Incorporando un bucle **for** de 4 iteraciones para variar las direcciones y juntando ambos códigos, tendríamos una función capaz de generar el laberinto.
```
void recursion(int r, int c, int anch, int alt, int maze[N][N])
{
    int i, k, p;
 int direc[4] = {0,0,0,0};

 for (i = 0; i < 4; i++){ //Elige una dirección aleatoria
// el bucle terminará cuando haya buscado entre las 4 direcciones y aún así no pueda continuar el laberinto

for(k=0;k<4;k++)
{
    int num = 1 + rand()%4; //genera un numero aleatorio para el vector dirección
      for(p=0; p < k; p++)  // Verifica si no se ha generado antes
          if(num==direc[p])
          {
             num = 1 + rand()%4;
             p=-1;
          }
   direc[k] =num;
}

    switch(direc[i]){ // crea caminos en el laberinto
   case 1: //Arriba
       if (r - 2 <= 0) // si dos celdas más arriba está ocupado o no
        continue;
       else if (maze[r - 2][c] != 0){ //ocupa las dos de arriba
        maze[r - 2][c] = 0;
        maze[r - 1][c] = 0;
        recursion(r - 2, c, anch, alt, maze);
       }
       break;

    case 2: //Derecha
       if (c + 2 >= anch - 1)  // si dos celdas a la derecha está ocupado o no
        continue;
       else if (maze[r][c + 2] != 0){ //ocupa las dos de la derecha
        maze[r][c + 2] = 0;
        maze[r][c + 1] = 0;
        recursion(r, c + 2, anch, alt, maze);
       }
       break;

    case 3: //Abajo
       if (r + 2 >= alt - 1)  // si dos celdas más abajo está ocupado o no
        continue;
       else if (maze[r + 2][c] != 0){ //ocupa las dos de abajo
        maze[r + 2][c] = 0;
        maze[r + 1][c] = 0;
        recursion(r + 2, c, anch, alt, maze);
       }
       break;

    case 4: //Izquierda
       if (c - 2 <= 0)  // si dos celdas a la izquierda está ocupado o no
        continue;
       else if (maze[r][c - 2] != 0){ //ocupa las dos de la izquierda
        maze[r][c - 2] = 0;
        maze[r][c - 1] = 0;
        recursion(r, c - 2, anch, alt, maze);
       }
       break;

    }
 }
}
```
