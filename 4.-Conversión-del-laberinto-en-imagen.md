# Ideas generales
Una vez con el laberinto almacenado en una matriz, hay que convertir esa matriz en un laberinto y ponerlo en la pantalla.
# Cargar las imagenes
Cargamos las imagenes para que cada una forme su propia surface, que posteriormente convertiremos en una sola surface
```
SDL_Surface *camino = SDL_LoadBMP("Path.bmp"); //Cargamos tanto el sprite del camino como el del muro.

    SDL_Surface *muroG = SDL_LoadBMP("GenWall.bmp");
    SDL_Surface *muroB = SDL_LoadBMP("BasicWall.bmp");
    SDL_Surface *muroD = SDL_LoadBMP("DogWall.bmp");
    SDL_Surface *muroX = SDL_LoadBMP("XatuWall.bmp");
    SDL_Surface *muroF = SDL_LoadBMP("FWall.bmp");

    SDL_Surface *Inicio = SDL_LoadBMP("Inicio.bmp");
    SDL_Surface *Salida = SDL_LoadBMP("End.bmp");

    SDL_Surface *Token1 = SDL_LoadBMP("TK3.bmp"); //luna
    SDL_Surface *Token3 = SDL_LoadBMP("TK1.bmp"); //sol
    SDL_Surface *Teleportador1 = SDL_LoadBMP("TP.bmp");

```
# Conversión a textura
 Una vez teniendo las texturas separadas, queremos juntarlas en una textura más grande (Aquí la hemos llamado screenSurface) con forma de laberinto. 
Como cada sprite tiene un tamaño de 32x32, para calcular la posición que tiene que ocupar en screenSurface solo hay que multiplicar sus coordenadas en la matriz por 32. 
De esta manera recorremos la matriz y según el valor de la casilla "pegamos" el sprite correspondiente en una posición adecuada. 
Este bucle además permite almacenar en un vector de estructuras la posición de cada uno de los tokens para el posterior funcionamiento de estos.
```
  for(i = 0; i < alt; i++)
    {
        for(j = 0; j < anch; j++)
        {
            if(maze[i][j]==0)
            {
                pos.x = 32*i; //Cada vez que tengamos que poner una imagen, tenemos que ponerlo en la posición adecuada
                pos.y = 32*j; //Como cada imagen es 32x32, al multiplicar la posición en la matriz por su tamaño te la posiciona en la ventana
                SDL_BlitSurface(camino,0,screenSurface,&pos);
            }
            if(maze[i][j]==1)
            {
              pos.x = 32*i;
              pos.y = 32*j;

                  randw= 1 + rand()%10;
             switch(randw){
         case 1:
         case 2:
         case 3:
         case 4:
              SDL_BlitSurface(muroB,0,screenSurface,&pos);
            break;
         case 5:
         case 6:
         case 7:
             SDL_BlitSurface(muroG,0,screenSurface,&pos);
            break;
         case 8:
             SDL_BlitSurface(muroF,0,screenSurface,&pos);
             break;
         case 9:
             SDL_BlitSurface(muroX,0,screenSurface,&pos);
             break;
         case 10:
               SDL_BlitSurface(muroD,0,screenSurface,&pos);
             break;
             }

            }
            if(maze[i][j]==2)
            {
                pos.x = 32*i;
                pos.y = 32*j;
                Luna[l].x = i;
                Luna[l].y = j;

                SDL_BlitSurface(Token1,0,screenSurface,&pos);
                l++;
            }
             if(maze[i][j]==3)
            {
                pos.x = 32*i;
                pos.y = 32*j;
                Sol[s].x = i;
                Sol[s].y = j;
                SDL_BlitSurface(Token3,0,screenSurface,&pos);
                s++;
            }

            if(maze[i][j]==4)
            {
                pos.x = 32*i;
                pos.y = 32*j;
                Teleport[t].x = i;
                Teleport[t].y = j;
                SDL_BlitSurface(Teleportador1,0,screenSurface,&pos);
                t++;
            }
            if (maze[i][j] == 9)
            {
                pos.x = 32*i;
                pos.y = 32*j;
                SDL_BlitSurface(Inicio,0,screenSurface,&pos);
            }
        }
    }
```

# Imprimir en pantalla
Una vez tengamos el laberinto en un surface particular, podemos imprimirlo en pantalla de manera idéntica al personaje
```
   SDL_RenderClear(rend);
   SDL_RenderCopy(rend,texmaze, NULL, &dest);
   SDL_RenderPresent(rend);
```
Ademas se añade el RenderClear que trabaja en la animación evitando que se superpongan las imagenes.