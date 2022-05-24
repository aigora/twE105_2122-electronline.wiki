# Ideas generales de generación.
El laberinto se genera a partir de una matriz auxiliar de enteros que comtiene la información de los elementos del laberinto. Sin contar la generación de tokens, esta matriz contiene 0 y 1. Los 0 funcionan como información para crear caminos y los 1 para crear muros.

# Proceso de generación
La idea principal es hacer una matriz de tamaño variable (Para este proyecto hemos encontrado que lo óptimo es una matriz cuadrada 21x21), y rellenarla de 1 (muros). Esta matriz posteriormente se rellenara de caminos para crear el laberinto.
´´´
  for (i = 0; i < alt; i++)
    {
        for(j = 0; j < anch; j++)
            maze[i][j] = 1;
    }
´´´