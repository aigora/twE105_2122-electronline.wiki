# Introducción:
-El laberinto se genera mediante una matriz que puede tener dos tipos de valores (1 y 0). Cada numero corresponde a una casilla.

-La matriz se genera de forma aleatoria creando caminos de valores 1 y 0.

-Si se genera un 1, la casilla asociada es un muro, si se genera un 0 la casilla asociada es un camino.
# Generación de los tokens:
## Antes:
-Para generar los tokens, en un principio se barría la matriz en busca de caminos y se generaban números aleatorios para estos.

-Si los caminos corresponden a los números aleatorios asociados se sacan las coordenadas correspondientes a dichos caminos y se colocan los tokens ahí.
### Inconvenientes:
-Había que separar los espacios aleatorios mediante un rango concreto por lo que a cada token le correspondía un área del laberinto
## Después:
-Se crea un bucle while para colocar los tokens cubriendo toda la superficie del laberinto. Si se alcanza un muro se ignora y no se coloca el token.

-En caso de detectar el primer espacio se coloca el token ahí.

-Mediante una serie de condiciones se evita que los tokens se superpongan.
### Mejora:
-A diferencia del algoritmo de generación anterior este permite que los tokens se repartan por toda la pantalla evitando que se aislen en áreas concretas.
## Ejemplo:
```
            do{
        r1 =  1 + rand() % 10;
        r2 = 10 + rand() % 10;
              }while(maze[r1][r2] == 1 || maze[r1][r2] == 2 || maze[r1][r2] == 3 || (r1 == 1 && r2 == 1));
        maze[r1][r2] = 4; //4 para los tps
```
-Para el uso de vectores de estructuras  se emplea además un bucle for:
```
    for (i = 0; i < 2; i ++){
```
## Apertura de generación:
-Se debe iniciar una función llamada InitTokens para comenzar con la generación:
``` 
 void InitTokens(int maze[N][N])   
```
#Identificadores y tipos de tokens:

-Hay tokens de varios tipos y cada uno tiene un identificador dentro del laberinto distinto de 1 o 0.
## Lunas:
-Hay dos tokens de este tipo.

![Salida](https://user-images.githubusercontent.com/99480966/170550209-5b414b0f-8e7e-47e3-a262-642f0c48165d.jpg)

-Vienen con el identificador 2.
### Funcion:
-Las lunas tienen como finalidad cambiar los controles al pasar sobre ellas. Esto hace el juego más complicado y más interesante.
### Funcionamiento:
-Para activar las lunas se emplea una función que emplea un vector de estructuras.
```
void TLuna(int coordx, int coordy, Tokenn Luna[2], int *inversion);
```
-Esta función tiene como finalidad devolver un valor que active el cambio de controles.

-Recibe como argumentos las coordenadas del personaje en el laberinto, el vector de estructuras de los tokens y una variable de tipo puntero que viene así para el paso por referencia.
```
void TLuna(int coordx, int coordy, Tokenn Luna[2], int *inversion)
{
    if(((Luna[0].x==coordx)&&(Luna[0].y==coordy))||((Luna[1].x==coordx)&&(Luna[1].y==coordy)))
                    *inversion=1;
}
```
-Mediante un bucle while que controla el movimiento se va llamando la función continuamente.

-En caso de que las coordenadas de un sol coincidan con las coordenadas del personaje se desactiva el cambio de controles.

## Soles:
-Hay dos tokens de este tipo.

![05bc863e-8111-4c55-a5b7-e7c3039db0ba](https://user-images.githubusercontent.com/99480966/170548280-461f504f-33cb-475b-89dc-0de60e19e13c.jpg)

-Vienen con el identificador 3.
### Funcion:
-Los soles tienen como finalidad restablecer los controles que se cambian al pisar una luna.
### Funcionamiento:
-Para activar los soles se emplea una función que emplea una vector de estructuras.
```
void TSol(int coordx, int coordy, Tokenn Sol[2], int *inversion);
```
-Esta función tiene como finalidad devolver un valor que desactive el cambio de controles.

-Recibe como argumentos las coordenadas del personaje en el laberinto, el vector de estructuras de los tokens y una variable de tipo puntero que viene así para el paso por referencia.
```
void TSol(int coordx, int coordy, Tokenn Sol[2], int *inversion)
{
      if(((Sol[0].x==coordx)&&(Sol[0].y==coordy))||((Sol[1].x==coordx)&&(Sol[1].y==coordy)))
                    *inversion=0;
}
```
-Mediante un bucle while que controla el movimiento se va llamando la función continuamente.

-En caso de que las coordenadas de un sol coincidan con las coordenadas del personaje se desactiva el cambio de controles.
## Quetzalcoatl:
![a4cc505f-f5ed-4289-8bdc-57dce92f22f6](https://user-images.githubusercontent.com/99480966/170551813-6c1ccc90-dc6e-407b-8fd0-a06ef59bc06e.jpg)

-Le corresponde un identificador 4 en el laberinto y solo hay 2 por laberinto.

-A diferencia del sol y la luna este token es más complejo debido a su función. Solo hay dos tokens de este tipo.
### Función:
-Este token tiene como función teletransportar al personaje alrededor del laberinto. Lo que hace el token es tomar la diferencia de coordenadas x e y entre los 2 únicos tokens que hay de este tipo. 

-Si se pasa por encima de estos se mueve el laberinto sumando la diferencia a la posición del token correspondiente del inicio, tanto al conjunto del laberinto como a las coordenadas del personaje en sí.

-Para no sobrecargar el teletransporte y quedarse atascado se emplea una variable booleana la cual se activa al iniciar la partida.

-En caso de teletransportarse una vez el personaje la variable se desactiva y no se permite el teletransporte.

-La única forma de restablecer el teletransporte es perdiendo el teletransportador, es decir, dando un rodeo. Para más precisión, las coordenadas x e y tienen que ser sí o sí distintas de las del teletransportador.

-Si solo hay movimiento horizontal respecto al teletransportador no se activa, lo mismo con movimiento vertical.

-La razón de que esto sea así es evitar el abuso del teletransporte.
```
                    //Funcionamiento del TP
                    if(Teleport[0].x==coordx && Teleport[0].y==coordy && teletransportar==1)//Si se pasa por el teletransportador 1
                    {
                        coordx=Teleport[1].x;//cambio de coordenada x a la del otro teleportador
                        coordy=Teleport[1].y;//cambio de coordenada y a la del otro teleportador
                        x_pos=x_pos + 76*(Teleport[0].x-Teleport[1].x);//Movimiento del personaje al teletransportador opuesto(x)
                        y_pos=y_pos + 85*(Teleport[0].y-Teleport[1].y);//Movimiento del personaje al teletransportador opuesto(y)
                        teletransportar=0;//Se desactiva la teletransportacion
                    }
                    if((coordx!=Teleport[0].x && coordy!=Teleport[0].y)&&(coordx!=Teleport[1].x && coordy!=Teleport[1].y))
                    {//Si la coordenada x e y del personaje son distintas de las del teletransportador 1
                        teletransportar=1;//Teletransporte activado
                    }
                    if(Teleport[1].x==coordx && Teleport[1].y==coordy && teletransportar==1)//Si se pasa por el teletransportador 2
                    {
                        coordx=Teleport[0].x;//cambio de coordenada x a la del otro teleportador
                        coordy=Teleport[0].y;//cambio de coordenada y a la del otro teleportador
                        x_pos=x_pos+76*(Teleport[1].x-Teleport[0].x);//Movimiento del personaje al teletransportador opuesto(x)
                        y_pos=y_pos+85*(Teleport[1].y-Teleport[0].y);//Movimiento del personaje al teletransportador opuesto(y)
                        teletransportar=0;//Se desactiva la teletransportacion
                    }
                    if((coordx!=Teleport[0].x && coordy!=Teleport[0].y)&&(coordx!=Teleport[1].x && coordy!=Teleport[1].y))
                    {//Si la coordenada x e y del personaje son distintas de las del teletransportador 2
                        teletransportar=1;//Teletransporte activado
                    }

```
-Esta orden funciona mediante el vector de estructuras que alberga las posiciones de los tokens.

-Se probó a hacer el prototipo de teletransportadores con una función pero daba problemas en la generación y en el teletransporte.
```
void TP(int coordx, int coordy, Tokenn Teleport[2], int *teletransportar, int *x_pos, int *y_pos);
```
## Salida e ídolo:
![End](https://user-images.githubusercontent.com/99480966/170565335-d453db38-f6f2-4e52-add0-5ebf46dd8a1c.jpg)
![Treasure](https://user-images.githubusercontent.com/99480966/170565501-00caff9c-2127-4bc7-a011-96b969fd9f31.jpg)
![Stolen](https://user-images.githubusercontent.com/99480966/170565574-da4317ee-0b3b-4ef4-9072-97683b7c32a5.jpg)

-Como es obvio salida solo hay una y tiene identificador 0 en el laberinto.

-Para la salida se ha de tener en cuenta que hay que coger primero el ídolo, en caso contrario no se permitirá el paso.

-Se emplea la función siguiente para poder salir:
```
int salir(int coordx,int coordy, Token Final, int robar)//Se reciben las coordenadas del personaje y el booleano robar
{
if((coordx==Final.x)&&(coordy==Final.y)&&(robar == 1))
{//En caso de coincidir con las coordenadas de la salida y que robar sea verdadero se permite la salida
    return 1;
}
else
{//En caso de que falte algún requisito el laberinto continúa
    return 0;
}
}
``` 
-La llamada se dará de la siguiente forma continuamente:
```
salir(coordx,coordy, Final, robar)
```
-La variable que varia si se ha cogido el ídolo o no es la variable robar.

-Una vez esta variable es 1 el sprite del ídolo cambia al sprite del ídolo robado.

-El ídolo no tiene una función asociada por problemas en la generación, no obstante la componente se activa de la siguiente forma:
```
                if(((Idolo.x==coordx)&&(Idolo.y==coordy)))//Si se toca el idolo se activa la opcion de salir
                {
                    robar=1;//booleano de salir activado
                }
```
-La salida tiene asociada la generación.
```
do{
                srandx = 1 + rand()%20;
                srandy = 1 + rand()%20;
                    numwalls = 0;
                if(maze[srandx - 1][srandy] == 1)
                    numwalls ++;
                      if(maze[srandx + 1][srandy] == 1)
                    numwalls ++;
                            if(maze[srandx][srandy - 1] == 1)
                        numwalls ++;
                            if(maze[srandx][srandy + 1] == 1)
                        numwalls ++;
                } while (numwalls != 3 || maze[srandx][srandy] == 1);


                            Final->x = srandx;
                            Final->y = srandy;
                pos.x = 32*Final->x;
                pos.y = 32*Final->y;
                SDL_BlitSurface(Salida,0,screenSurface,&pos);
```
-La razón del uso de punteros es obtener las coordenadas de la salida mediante paso por referencia.

-La generación del ídolo viene dada por:
```
          do{
               r1 = 1 + rand()%18;
               r2 = 1 + rand()%18;
                    numwalls = 0;
                if(maze[r1 - 1][r2] == 1)
                    numwalls ++;
                      if(maze[r1+ 1][r2] == 1)
                    numwalls ++;
                            if(maze[r1][r2 - 1] == 1)
                        numwalls ++;
                            if(maze[r1][r2 + 1] == 1)
                        numwalls ++;
                } while (numwalls != 3 || maze[r1][r2] == 1|| maze[r1][r2] == 2 || maze[r1][r2] == 3 || maze[r1][r2] == 4);
    maze[r1][r2] = 5;
``` 
## Entrada:
![d13af8b9-d808-41d8-b8f2-d048ad0e455d](https://user-images.githubusercontent.com/99480966/170565713-f73865c3-8e20-4b2a-abfa-355f91499a87.jpg)

-La entrada viene exactamente en las mismas coordenadas que en las coordenadas iniciales del personaje y las coordenadas de generación inicial del 
laberinto (desde donde se ramifica).

-La entrada tendrá identificador 9.
```
            if (maze[i][j] == 9)
            {
                pos.x = 32*i;
                pos.y = 32*j;
                SDL_BlitSurface(Inicio,0,screenSurface,&pos);
}
```
### Animación del ídolo:
-Para entender cómo funciona la animación del ídolo robado hay que hablar de la funcion InitMaze:
```
void InitMaze(SDL_Window* window, SDL_Surface* screenSurface, SDL_Renderer* rend, int maze[N][N],int coordx,int coordy,Token Luna[2], Token Sol[2], Token Teleport[2], Token *Final, int alt, int anch, Token *Idolo)
```
-Esta enorme función se encarga de generar los sprites de todo el laberinto incluidos los de los tokens.

-Dada la carga inicial del laberinto y la dificultad de crear una imagen variables se genera una función igual a la la anterior con pequeñas modificaciones que vuelve a generar el laberinto pero esta vez con el sprite del ídolo cambiado si y solo si la variable robar es igual a 0.
```
void InitMaze2(SDL_Window* window, SDL_Surface* screenSurface, SDL_Renderer* rend, int maze[N][N],int coordx,int coordy, Token Luna[2], Token Sol[2], Token Teleport[2], Token *Final, int xo, int yo, Token *Idolo);
```
