# Tokens:
-Para no hacer tan simple y predecible el laberinto hemos añadido ciertas casillas que ofrecen cambios en el juego.
## Generación:

-El laberinto se basa en una matriz aleatoria con valores de 1 o 0. Los 1 son muros y los 0 son espacios por lo que los tokens se han de generar en los espacios para no romper el laberinto teniendo así un valor también de 0 matricialmente. Se escanea la matriz del laberinto ya creada en busca de espacios y con dos bucles for anidados que van de 0 a altura y de 0 a anchura. Si se detecta un 0 se suma una unidad a un contador de espacios.

-Se generan varios valores aleatorios, uno para cada token. Estos valores van espaciados en intervalos de 30 en 30 para evitar superposiciones. Además no se pueden generar ni en el inicio ni en el final del laberinto.

-Si el contador de espacios alcanza los valores dados aleatoriamente para cada token se sacan las coordenadas del espacio que ha activado el valor y ahí se coloca el token. En caso de que el personaje pase por dichas coordenadas se activa el token.
### Escaneo, detección y extracción de coordenadas:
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
### Generación de valores aleatorios para las coordenadas:
-Los tokens están fuera de los espacios de inicio y final del laberinto.
```
    srand(time(NULL));

    T1= 1 + rand() % 31;
    T2= 30 + rand() % 31;

    T3= 60 + rand() % 31;
    T4= 90 + rand() % 31;

    TP1= 1 + rand() % 61;
    TP2= 60 + rand() % 61;
```
### Cargado de imágenes:
-La generación aleatoria del laberinto viene ligada a una función por lo que para poder extraer las coordenadas de los tokens y permitir que se activen hace falta tener varios output en la función. Por ello se han de usar punteros. Se puede hacer de varias maneras, mediante una estructura que contenga coordenada x e y o mediante varias variables tipo int. Cuando se obtienen las coordenadas tipo int de las coordenadas solo hace falta dar la orden de que si pasa el personaje se activen los token con un if.

-Para que los tokens aparezcan se deben cargar las imagenes después de iniciar el video y la pantalla por lo que se han de declarar las superficies.
```
    SDL_Surface *camino = SDL_LoadBMP("Path.bmp"); //Cargamos tanto el sprite del camino como el del muro.
    SDL_Surface *muro = SDL_LoadBMP("GenWall.bmp");
    SDL_Surface *Inicio = SDL_LoadBMP("Inicio.bmp");
    SDL_Surface *Salida = SDL_LoadBMP("Salida.bmp");
    SDL_Surface *Token1 = SDL_LoadBMP("TK3.bmp");
    SDL_Surface *Token2 = SDL_LoadBMP("TK3.bmp");
    SDL_Surface *Token3 = SDL_LoadBMP("TK1.bmp");
    SDL_Surface *Token4 = SDL_LoadBMP("TK1.bmp");
    SDL_Surface *Teleportador1 = SDL_LoadBMP("TP.bmp");
    SDL_Surface *Teleportador2 = SDL_LoadBMP("TP.bmp");
...
    int *sal_i,*sal_j,*Tk1_i,*Tk1_j,*Tk2_i,*Tk2_j,*Tk3_i,*Tk3_j,*Tk4_i,*Tk4_j,*TP1_i,*TP1_j,*TP2_i,*TP2_j;
    int t1_i,t1_j,t2_i,t2_j,t3_i,t3_j,t4_i,t4_j,tp1_i,tp1_j,tp2_i,tp2_j;
    int coordx=1,coordy=1;
...
void InitMaze(SDL_Window* window, SDL_Surface* screenSurface, SDL_Renderer* rend, int maze[N][N],int coordx,int coordy,int *sal_i,int *sal_j,int *Tk1_i,int *Tk1_j,int *Tk2_i,int *Tk2_j,int *Tk3_i,int *Tk3_j,int *Tk4_i,int *Tk4_j,int *TP1_i,int *TP1_j,int *TP2_i,int *TP2_j)
...
    int T1,T2,T3,T4,TP1,TP2,T1_i,T1_j,T2_i,T2_j,T3_i,T3_j,T4_i,T4_j,tp1_i,tp1_j,tp2_i,tp2_j;
...
                pos.x = 32*tp2_i;
                pos.y = 32*tp2_j;
                SDL_BlitSurface(Teleportador2,0,screenSurface,&pos);
                pos.x = 32*tp1_i;
                pos.y = 32*tp1_j;
                SDL_BlitSurface(Teleportador1,0,screenSurface,&pos);
                pos.x = 32*T4_i;
                pos.y = 32*T4_j;
                SDL_BlitSurface(Token4,0,screenSurface,&pos);
                pos.x = 32*T3_i;
                pos.y = 32*T3_j;
                SDL_BlitSurface(Token3,0,screenSurface,&pos);
                pos.x = 32*T2_i;
                pos.y = 32*T2_j;
                SDL_BlitSurface(Token2,0,screenSurface,&pos);
                pos.x = 32*T1_i;
                pos.y = 32*T1_j;
                SDL_BlitSurface(Token1,0,screenSurface,&pos);
                pos.x = 32;
                pos.y = 32;
                SDL_BlitSurface(Inicio,0,screenSurface,&pos);
                pos.x = 32*salida_i;
                pos.y = 32*salida_j;
                SDL_BlitSurface(Salida,0,screenSurface,&pos);
```
## Soles y lunas:
![05bc863e-8111-4c55-a5b7-e7c3039db0ba](https://user-images.githubusercontent.com/99480966/169622321-d62b554e-00c8-4f68-9c5b-61aa9b2df7b4.jpg)
![Salida](https://user-images.githubusercontent.com/99480966/169622331-628c00c5-0c11-425f-b2e9-57a632fb21e7.jpg)


-Hay dos soles y dos lunas desperdigadas por el laberinto. Al pisar las lunas se cambia el sentido de las flechas para moverse de forma aleatoria simétricamente según el modelo de laberinto. Al tocar los soles se restablecen los controles originales.
### Cambio de controles:
-Esto se regula mediante un un if y una variable llamada inversión que dependiendo del laberinto puede tener números aleatorios o ser un 1 o un 0.
```
int inversion=0;
                if(((t1_i==coordx)&&(t1_j==coordy))||((t2_i==coordx)&&(t2_j==coordy))||((t3_i==coordx)&&(t3_j==coordy)))
                {
                    inversion=1;
                }
                if(((t3_i==coordx)&&(t3_j==coordy))||((t4_i==coordx)&&(t4_j==coordy)))
                {
                    inversion=0;
                }
```
## Quetzalcoatl:
![a4cc505f-f5ed-4289-8bdc-57dce92f22f6](https://user-images.githubusercontent.com/99480966/169622637-f428ec37-046e-494c-b2e1-3edc475cabb6.jpg)

-Hay dos caras del dios Quetzalcoatl en el laberinto. Estas permiten teletransportar al usuario cuando se pisan. No obstante cuando se pisan se desactiva la propiedad del teletransporte. la única forma de reactivarla es perder de vista al Quetzalcoatl, es decir, hay que dar un rodeo. Si solo hay movimiento vertical u horizontal el teletransporte permanece desactivado.
### Teletransporte:
-Esto se maneja con una variable auxiliar. Para que se mueva el personaje hay que darle un desfase de coordenadas que viene dado por:

coord(f.x)=coord(o.x)+coord(t2.x)-coord(t1.x).

coord(f.y)=coord(o.y)+coord(t2.y)-coord(t1.y).

-Se cambia el personaje con su respectivo desfase.
```
                    if(tp1_i==coordx && tp1_j==coordy && teletransportar==1)
                    {
                        coordx=tp2_i;
                        coordy=tp2_j;
                        x_pos=x_pos+76*(tp1_i-tp2_i);
                        y_pos=y_pos+96*(tp1_j-tp2_j);
                        teletransportar=0;
                    }
                    if((coordx!=tp1_i && coordy!=tp1_j)&&(coordx!=tp2_i && coordy!=tp2_j))
                    {
                        teletransportar=1;
                    }
                    if(tp2_i==coordx && tp2_j==coordy && teletransportar==1)
                    {
                        coordx=tp1_i;
                        coordy=tp1_j;
                        x_pos=x_pos+76*(tp2_i-tp1_i);
                        y_pos=y_pos+96*(tp2_j-tp1_j);
                        teletransportar=0;
                    }
                    if((coordx!=tp1_i && coordy!=tp1_j)&&(coordx!=tp2_i && coordy!=tp2_j))
                    {
                        teletransportar=1;
                    }
```
# Entrada y Salida:
![d13af8b9-d808-41d8-b8f2-d048ad0e455d](https://user-images.githubusercontent.com/99480966/169625760-458e4e25-ede2-4e20-9ba8-a518e9f68349.jpg) 
![End](https://user-images.githubusercontent.com/99480966/169625837-5a54c504-9d1f-412a-8cc9-aaa6ba4d7f5c.jpg)


-El personaje empieza en el punto (0,0) en coordenadas del laberinto (1,1) que es donde se sitúa la entrada. La entrada siempre se genera ahí puesto que el laberinto parte del punto (1,1) de la matriz.

-Mediante el contador de espacios previamente mencionado tomamos el espacio final para la salida y extraemos las coordenadas para el contacto con el personaje. Una vez se alcanza se da un evento que cierra el laberinto.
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
```
La salida emplea una función en la que si se pasa por la salida se devuelve un 1, si no un 0. Al recibir un 1 se cierra el laberinto.
```
int salir(int coordx,int coordy,int sal_i,int sal_j)
{
if((coordx==sal_i)&&(coordy==sal_j))
{
    return 1;
}
else
{
    return 0;
}
}
```
