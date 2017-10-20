## Fecha de entrega
9 de Noviembre de 2017, 14hrs.

## Requisitos de la Entrega
**NOTA:** Recuerden que subiremos nuestros **Laberintos** a la _App Store_. Presúmanle al mundo de las _Apps_ que es cierto lo de **Made in Mexico with Love**.
1. Tener al corriente el código del [Laberinto](https://github.com/ObjetosInteractivosIVCENTRO/Objetos-Interactivos-IV-F17).
2. Tener e incluir el diseño del _WelcomeCanvas_ y del laberinto en la versión de entrega.
   1. Se valorará negativamente si el arte del laberinto muestra deformaciones con respecto a la resolución del _Screen_.
3. Escoger un  _buen_ nombre para su juego. 
4. Agregar un nuevo **Canvas** llamado _WinnerCanvas_ y mostrarlo cuando el jugador llegue al final del laberinto.
   1.  Diseñar un _arte_ para el canvas.
   2.  Agregar un **Botón** para regresar al _Welcome Canvas_.
   3.  Diseñar un _arte_ para dicho **Botón**.
5. Agregar un nuevo **Canvas** llamado _LoserCanvas_ y mostrarlo cuando el jugador pierda, es decir, cuando se toque cualquier parte de la pared/muralla del laberinto.
   1.  Diseñar un _arte_ para el canvas.
   2.  Agregar un **Botón** para regresar al _Welcome Canvas_.
   3.  Diseñar un _arte_ para dicho **Botón**.
6. Terminar la lógica del juego. Por ejemplo:
   1. Ya no es necesario que se siga llamando a _":-:-: GAME OVER :-:-:"_ o _":-:-: YOU WIN !!! :-:-:"_ si ya se ha hecho una vez.
   2. No es necesario llamar a la función **TakeScreen** si el jugador se encuentra en _WinnerCanvas_ / _LoserCanvas_ / _WelcomeCanvas_
7. Agregar un **Timer** que registre el tiempo que le toma a un jugador terminar el laberinto.
   1. Mostrar el tiempo en un cuadro de texto.
   _Hint:_ Se ha agregado una función **ExampleTimer()** dentro del script _PhoneCamera.cs_ donde se muestra un ejemplo de cómo medir el tiempo entre eventos.
8. Se entregará también el código para revisión. Cuiden el nombre de sus variables y su sintaxis.
   1. Se valorará negativamente si la consola muestra _Warnings_ al correr el programa.