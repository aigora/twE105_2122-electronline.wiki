# Inicialización
-No hacen falta ni SDL mixer ni tampoco el uso de audio.h siempre que se usen audios con extensión .wav.
-Creamos una variable de tipo Audiospec, una variable de longitud de onda o un buffer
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
## Musica del menú

-Al abrir el menú, este tendrá estado 1 por lo que el audio funcionará y sonará la música del menú.
-Si se abre el laberinto se cambiará a ...
