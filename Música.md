# Inicialización
-No hacen falta ni SDL mixer ni tampoco el uso de audio.h siempre que se usen audios con extensión .wav.

-Creamos una variable de tipo Audiospec, una variable de longitud de onda y un buffer.
```
    SDL_AudioSpec wavSpec;
    Uint32 wavLength;
    Uint8 *wavBuffer;
```
-Le damos las direccciones de memoria de las variables creadas anteriormente a la funcion Load_wav y ponemos el archivo de audio asociado.
```
SDL_LoadWAV("Musica2.wav", &wavSpec, &wavBuffer, &wavLength);
```
-Iniciamos el audio.
```
SDL_Init(SDL_INIT_AUDIO); 
```
-Creamos una variable de tipo int asociada a una funcion de tipo cola para ver si ha funcionado el audio.
```
int success = SDL_QueueAudio(deviceId, wavBuffer, wavLength);
```
# Regulacion de pausas

-Para regular la musica la iremos pausando de forma periodica dependiendo de las ordenes. Para ello emplearemos la siguiente función de tipo booleana:
```
SDL_PauseAudioDevice(deviceId,1);
SDL_PauseAudioDevice(deviceId,0);
```
-A parte, hay dos variables booleanas que paran la musica controlando los PauseAudio entre el menu y el juego.
```
int pararaudio=1;
int pararaudio_menu=1;
```
-Se inicializan en 1 para permitir la reproduccion de la musica y se para la musica al dejarse en 0.
## Musica del menú

-Al abrir el menú, este tendrá estado 1 por lo que el audio funcionará y sonará la música del menú.
```
case 1:
    {
    while(stage==1)
    {
        pararaudio=1;
        currentimage=menu1;
        buttons = SDL_GetMouseState(&mouse_x, &mouse_y);
        SDL_PauseAudioDevice(deviceId,0);
        SDL_PauseAudioDevice(deviceId2,1);
``` 
-Si se pulsa el botón de pausar música se activa el estado 8 y se cambian las pausas de la siguiente forma.
```
                   stage=8;
                   SDL_PauseAudioDevice(deviceId,1);
                   pararaudio=0;
                   pararaudio_menu=0;
```
## Musica del laberinto
-Si se inicia el juego en estado 8 se para la musica del laberinto despues de activar la funcion InitGame.
-Se ha de guardar la variable pararaudio para que no se active la musica del laberinto.
-Si se está en estado 1 y se activa el laberinto se cambiará la variable pararaudio por un 0 para activar la musica.
```
            InitGame(&stage,pararaudio);
void InitGame(int *stage,int pararaudio)
...
        pararaudio=1;
        currentimage=menu1;
        buttons = SDL_GetMouseState(&mouse_x, &mouse_y);
        SDL_PauseAudioDevice(deviceId,0);
        SDL_PauseAudioDevice(deviceId2,1);
...
                if(pararaudio==0)
                    {
                        SDL_PauseAudioDevice(deviceId,1);
                    }
                    else
                    {
                        SDL_PauseAudioDevice(deviceId,0);
                    }
```
# Musica de la pantalla final.
-Al terminar el laberinto hay una pantalla de final en la cual se muestra un mensaje. Esta tambien tiene musica.
-En caso de que pararaudio sea un 1 la musica se escuchará y al cerrarse llevará al estado 1 del laberinto.
-En caso contrario la musica no se escuchará y llevará al estado 8 del laberinto.
```
        if(pararaudio==1)
        {
        SDL_PauseAudioDevice(deviceId2,0);
        SDL_PauseAudioDevice(deviceId,1);
        SDL_Delay( 8000 );
        stage=1;   //Se vuelve al menú.
        }
        if(pararaudio==0)
        {
        SDL_PauseAudioDevice(deviceId2,1);
        SDL_PauseAudioDevice(deviceId,1);
        SDL_Delay( 8000 );
        stage=8;   //Se vuelve al menú con el audio pausado.
        }
```
-Esta musica viene con un buffer, una longitud de onda y una variable de wav distinta. Tambien tiene un controlador de exito y una variable de cola distinta para dar independencia.
```
    SDL_AudioSpec wavSpec2;
    Uint32 wavLength2;
    Uint8 *wavBuffer2;
    SDL_LoadWAV("Musica_final.wav", &wavSpec2, &wavBuffer2, &wavLength2);
...
    SDL_AudioDeviceID deviceId2 = SDL_OpenAudioDevice(NULL, 0, &wavSpec2, NULL, 0);
    int success2 = SDL_QueueAudio(deviceId2, wavBuffer2, wavLength2);
    SDL_PauseAudioDevice(deviceId2,1);

``` 

## Observaciones:
-La musica se pausa, no se reinicia por lo que se continua desde donde se dejó al volver a activarla.
### Musica:
[Música en el laberinto](https://www.youtube.com/watch?v=WzQEbRAZJRE)

[Musica en el menu](https://www.youtube.com/watch?v=5l6_Hi2MNVY)

[Musica final](https://www.youtube.com/watch?v=RPpIaOYZA7M)