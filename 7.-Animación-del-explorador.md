# Funcionamiento general de la animación
La nimación consistirá en 5 sprites con 6 frames cada uno, que representarán el movimiento hacia las 4 direcciones y cuando esté parado.

# Cargar los sprites
Empezamos cargando cada sprite en una textura que posteriormente pondremos en la pantalla mediante el renderer.
Cada sprite contiene varios frames de 32x32 en fila. Para justar la velocidad de animación, estos sprites tienen 6 frames aunque solo representan 2 imagenes.
```
 Pers = SDL_LoadBMP("MovRight.bmp");
    SDL_Texture*texd = SDL_CreateTextureFromSurface(rend, Pers);
    SDL_FreeSurface(Pers);

    Pers = SDL_LoadBMP("MovLeft.bmp");
    SDL_Texture*texi = SDL_CreateTextureFromSurface(rend, Pers);
    SDL_FreeSurface(Pers);

    Pers = SDL_LoadBMP("MovUp.bmp");
    SDL_Texture*texar = SDL_CreateTextureFromSurface(rend, Pers);
    SDL_FreeSurface(Pers);

    Pers = SDL_LoadBMP("MovDown.bmp");
    SDL_Texture*texab = SDL_CreateTextureFromSurface(rend, Pers);
    SDL_FreeSurface(Pers);

    Pers = SDL_LoadBMP("Idle.bmp");
    SDL_Texture*texid = SDL_CreateTextureFromSurface(rend, Pers);
    SDL_FreeSurface(Pers);
```
# Elegir el frame de la pantalla
Como nuestros sprites son más largos de lo que nosotros queremos enseñar, variamos la zona que queremos poner en pantalla mediante una función que calcule el tiempo y un SDL_Rect que varie la zona del sprite que queremos mostrar.
Un SDL_Rect es una estructura que tiene parámetros x, y, width, y height, de manera que defina un rectangulo.
En este SDL_Rect en concreto ponemos la altura y la anchura en 32 (cada uno de nuestros sprites individuales), y variamos la posición x para elegir entre los 6 frames
```
  Uint32 ticks = SDL_GetTicks(); //GetTicks nos da el numero de milisegundos desde que el programa ha empezado
                Uint32 sprite = (ticks/50) % 6; //Los dividimos por el numero de sprites de nuestra animación
                SDL_Rect srcrect = {sprite*32, 0, 32, 32};
```
# Mostrarlo por pantalla

Para poner los sprites en la pantalla, solo hace falta copiar la textura en el renderizador (SDL_RenderCopy) y ponerla en la pantalla (SDL_RenderPresent).
Para saber que sprite hay que poner de los 5, se utiliza un booleano que depende del movimiento. Si no detecta ningún movimiento, pone la animación de parado.
```
                SDL_RenderCopy(rend, texid, &srcrect, &personaje);
                SDL_RenderPresent(rend);

                if (dcha && !izq)
                {
                    SDL_RenderCopy(rend, texd, &srcrect, &personaje);
                    SDL_RenderPresent(rend);
                }
                if (izq && !dcha)
                {
                    SDL_RenderCopy(rend, texi, &srcrect, &personaje);
                    SDL_RenderPresent(rend);
                }
                if (abajo && !arriba)
                {
                    SDL_RenderCopy(rend, texar, &srcrect, &personaje);
                    SDL_RenderPresent(rend);

                }
                if (arriba && !abajo)
                {
                    SDL_RenderCopy(rend, texab, &srcrect, &personaje);
                    SDL_RenderPresent(rend);
                }
```