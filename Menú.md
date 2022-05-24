# **Funcionamiento de menú.**

***
-El menú tiene una estructura relativamente sencilla, se trata de un de un do-while que contiene un switch-case dentro.

-En cada caso hemos puesto un while dentro para que se puedan repetir las acciones. A su vez dentro de estos hemos definido las condiciones para cuando el jugador decida si quiere jugar, saber como jugar o ver quienes son los creadores del juego.

# **Funcionamiento del ratón.**

***
-El funcionamiento del ratón se trata de un evento y como queremos que ese evento se repita hemos puesto ` while(SDL_PollEvent( &ev ) != 0)` para que funcione mientras el evento sea distinto de 0.Hay dos tipos de funcionamiento del ratón:

-El primero es el `SDL_MOUSEMOTION` ,este se encarga de las coordenadas del ratón cuando se está moviendo y para ello hemos definido unas coordenadas al ratón con `SDL_GetMouseState(&mouse_x, &mouse_y)`. Al haber definido unas coordenadas al las palabras jugar, como jugar e integrantes hemos puesto la condición de que si el ratón pasa por sus respectivas coordenadas la imagen cambiará a otra solo que con las letras de color amarillo. Mientras que si no tiene el ratón sobre esas coordenadas la imagen será la del principio.

                if(mouse_x < 700 && mouse_y >270  && mouse_x > 500&& mouse_y < 350)
                {
                    currentimage=menu3;
                }
                else if(mouse_x < 800 && mouse_y >390 && mouse_x > 400&& mouse_y < 460)
                {
                    currentimage=menu5;
                }
                else if(mouse_x < 800 && mouse_y >510  && mouse_x > 400&& mouse_y < 580)
                {
                    currentimage=menu7;
                }
                else
                {
                    currentimage=menu1;
                }

-El segundo se trata de `SDL_MOUSEBUTTONDOWN`el cual identifica si se ha hecho click con el ratón. También hemos puesto unas coordenadas dentro de condiciones para que cuando el jugador pulse jugar o otra cosa se abra el juego o cambie a otra imagen la cual estará dentro de otro caso.

            else if (ev.type==SDL_MOUSEBUTTONDOWN)
            {
               if(mouse_x < 700 && mouse_y >270  && mouse_x > 500&& mouse_y < 350)//Jugar
               {
                   stage=2;
               }
               else if(mouse_x < 800 && mouse_y >390 && mouse_x > 400&& mouse_y < 460)//Como jugar
               {
                   stage=3;
               }
               else if(mouse_x < 800 && mouse_y >510  && mouse_x > 400&& mouse_y < 580)//Integrantes
               {
                   stage=4;
               }
-Por último también hemos añadido la condición de que si el jugador quiere salir del juego en cualquier momento lo podrá hacer con el evento `SDL_QUIT`.

          if(ev.type==SDL_QUIT)
          {
                return 0;
          }

