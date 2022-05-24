# Funcionamiento general del laberinto y el personaje.

-El laberinto funciona mediante una matriz en la que solo puede haber 2 estados, 1 o 0. Un 1 es un muro y un 0 es un camino, un token, la entrada o la salida.

-El personaje empieza siempre en la casilla inicial con coordenadas (1,1).

# Colisiones:
Como el movimiento no es continuo sino que va según un sistema de movimiento por una matriz nos basamos en el siguiente sistema:

Si se presiona una tecla que mueva al personaje en una dirección concreta pueden pasar dos cosas:

-Si hay un muro el personaje queda inmóvil y las coordenadas intactas.

-Si hay un espacio el personaje se mueve y las coordenadas cambian.
# Detecciones:
-Esto funciona mediante el sistema del laberinto previamente visto, es decir, si el personaje detecta un 0 en la casilla siguiente permite el paso y si detecta un 1 no. Esto va ligado al sistema de imágenes que hay en el laberinto generado.

# Funcionamiento:
```
                            if(event.key.keysym.scancode==SDL_SCANCODE_LEFT)
                            {
                                if(maze[coordx-1][coordy]==0)
                                {
                                    x_pos=x_pos+76;
                                    coordx--;
                                    dcha = 0, izq = 1, arriba = 0, abajo = 0;
                                }
                                if(maze[coordx-1][coordy]==1)
                                {
                                    x_pos=x_pos;
                                }
                            }

                            if(event.key.keysym.scancode==SDL_SCANCODE_RIGHT)
                            {
                                if(maze[coordx+1][coordy]==0)
                                {
                                    x_pos=x_pos-76;
                                    coordx++;
                                    dcha = 1, izq = 0, arriba = 0, abajo = 0;
                                }
                                if(maze[coordx+1][coordy]==1)
                                {
                                    x_pos=x_pos;
                                }
                            }

                            if(event.key.keysym.scancode==SDL_SCANCODE_UP)
                            {
                                if(maze[coordx][coordy-1]==0 )
                                {
                                    y_pos=y_pos+96;
                                    coordy--;
                                    dcha = 0, izq = 0, arriba = 1, abajo = 0;
                                }
                                if(maze[coordx][coordy-1]==1 )
                                {
                                    y_pos=y_pos;
                                }
                            }

                            if(event.key.keysym.scancode==SDL_SCANCODE_DOWN)
                            {
                                if(maze[coordx][coordy+1]==0 && coordy+1 !=20)
                                {
                                    y_pos=y_pos-96;
                                    coordy++;
                                    dcha = 0, izq = 0, arriba = 0, abajo = 1;
                                }
                                if(maze[coordx][coordy+1]==1 || coordy+1 ==20)
                                {
                                    y_pos=y_pos;
                                }
                            }
``` 
