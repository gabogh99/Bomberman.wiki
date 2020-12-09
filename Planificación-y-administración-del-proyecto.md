## Historias de usuario

* El usuario desea que el programa genera un mapa de juego

* El usuario desea controlar el movimiento del jugador con el teclado

* El usuario desea colocar bombas en las zonas transitables del mapa de juego

* El usuario desea destruir los bloques destruibles con bombas

* El usuario desea matar a sus enemigos y otros jugadores con bomba

* El usuario desea obtener mejoras a medida que destruye los bloques

* El usuario desea ser seguido por los enemigos para aumentar la dificultad del mismo

* El usuario desea tener 3 modos de juego diferentes funcionales 

* El usuario desea que los jugadores posean habilidades especiales propias

 

## Distribución de historias de usuario por criticalidad 

![](https://github.com/gabogh99/Bomberman/blob/main/Documentacion/distribucion.png)

* Guiándose por la distribución se puede observar que los componentes básicos del juego como el movimiento, creación del mapa, jugadores, bombas y demás elementos fundamentales que se encuentran ubicados dentro de la primera iteración del proyecto tienen una importancia alta, ya que sin estos el programa no cumple las funciones mínimas que este debe poseer. Además de esto, el funcionamiento del jugador tiene un uso alto ya que en todo momento se tiene el control de este. La utilización de bombas tiene un uso medio, así como la destrucción de los bloques y enemigos, ya que el usuario lo realiza cuando guste, no es un proceso continuo.
Por último, la creación de mapa, a pesar de ser una de las partes más importantes del juego, solamente se crea al iniciar una partida nueva, razón por la cual tiene un uso bajo.

* La obtención de mejores a medida que se destruyen bloques tiene una importancia baja ya que el programa funciona óptimamente sin este y además posee un uso bajo ya que no se obtienen mejoras a menudo.

* Como siguiente user story comprende el seguimiento del jugador por parte de los jugadores. Esta tiene un uso alto porque es realizada de manera constante, sin embargo tiene una importancia media ya que si estos no lo siguen y simplemente realizan movimientos aleatorios el programa cumple su funcionamiento

* La incorporación de tres modos de juegos tiene un uso bajo ya que solo puede ser utilizado uno a la vez, sin embargo tiene una importancia media debido a que en cada uno hay implementaciones que hacen atractivo el juego para el usuario.

* Como última historia de usuario, el poseer habilidades especiales propias tiene una importancia baja porque aporta poco al funcionamiento del juego, sin embargo tiene un uso alto ya que los jugadores hacen uso de sus habilidades durante todo el tiempo de juego.

## Plan de iteraciones

![](https://github.com/gabogh99/Bomberman/blob/main/Documentacion/Iteraciones.png)

* Para la primera iteración del programa se realizarán los componentes principales del juego como la creación del mapa, los bloques fijo, destruibles y transitables, el jugador y su funcionamiento, y  la creación de las bombas y su funcionamiento para matar enemigos y destruir los bloques que lo permitan.

* En la segunda iteración se procederá a realizar la implementación de las mejoras al destruir bloques y el algoritmo A* mediante el cual sea posible que los enemigos sigan al jugador al cambiar su posición.

* Para la tercera iteración se le agregará a los jugadores habilidades especiales, las cuales podrán ser utilizadas y renovadas según la partida en cuestión; además se replicará lo realizado en un modo de juego para crear dos más de estos.

## Descomposición de historias de usuario y asignación de tareas

**Asignación de Tareas**
![](https://github.com/gabogh99/Bomberman/blob/main/Documentacion/userStories.png)

**Descomposición historias de usuario en tareas**

El usuario desea que el programa genera un mapa de juego
* Crear la matriz principal
* Ambientación del mapa (imágenes)

El usuario desea controlar el movimiento del jugador con el teclado
* Set de teclas para el jugador 1
* Set de teclas para el jugador 2
* Set de teclas para el jugador 3
* Set de teclas para el jugador 4
* Manipulación del personaje con su respectivo set de teclas

El usuario desea colocar bombas en las zonas transitables del mapa de juego
* Crear clase bomba
* Implementar explosión de la bomba
* Funcionamiento para que el personaje pueda colocar la bomba

El usuario desea destruir los bloques destruibles con bombas
* Crear bloques destruibles
* Función destruir bloques

El usuario desea matar a sus enemigos y otros jugadores con bomba
* Implementar enemigos
* Implementación modo multijugador
* Método matar a los otros personajes mediante bomba
* Animación de la muerte

El usuario desea obtener mejoras a medida que destruye los bloques
* Inventar mejoras de acuerdo al nivel
* Hacer que las mejoras se encuentras distribuidas al azar en el mapa
* Crear función obtener y aplicar mejora

El usuario desea ser seguido por los enemigos para aumentar la dificultad del mismo
* Implementación algoritmo A*
* Método para ejecutar algoritmo cada cierto tiempo

El usuario desea tener 3 modos de juego diferentes funcionales
* Modo Jugador vs IA
* Modo Multijugador local 4 jugadores
* Modo Multijugador online hasta 8 jugadores

El usuario desea que los jugadores posean habilidades especiales propias
* Diseñar habilidades especiales
* Implementar habilidades especiales