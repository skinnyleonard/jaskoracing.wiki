Propuesta de tema Laboratorio y Programación 6to año

# 

Tema: Videojuego de Carreras 2D “Jasko Racing”

# 

# Fecha: 21/04/2025

| Integrantes del grupo de trabajo |
| :---: |
| Nombre y apellido: |
| Leonel Ivan Cuello |
| Lautaro Griggio |
| Jesús Damián Fernández Martínez |

# 1 \- Introducción: 

## 1 \- 1 \- Objetivo: 

El objetivo es realizar un juego de carreras el cual tenga varios “estilos de carrera”, estos estilos van a variar, desde rally, F1, y estándar. Vamos a basarnos (en términos de conducción) al Dirt 3, Formula 1 98, y Gran turismo respectivamente (Más específico en la sección de Estilos). En lo que respecta a gráficos, vamos a hacerlo basándonos en juegos como Mario Kart Super Circuit, y F-Zero de la Super Nintendo utilizando el estilo gráfico “Modo-7”. También queremos implementar un Turbo para darle más variedad y pensamiento más táctico a las carreras. (Más específico en la sección de Mecánicas).

Este juego va a ser en estilo Arcade en el sentido que vas a tener todo desbloqueado desde el principio, y la selección del auto es según el que te parezca mas lindo.

El propósito del proyecto es aprobar la materia, y en el transcurso de la producción aprender y aumentar las habilidades como programadores, y por supuesto sacar adelante un proyecto decente y jugable.

## 2.2 \- Alcance: 

Alcance deseable: El alcance deseable de nuestro juego, implica un modo multijugador en línea de más de 2 personas (Hasta un máximo de 8), varios mapas para los 3 estilos de carrera, modo un solo jugador con historia, modo competición (varias carreras en el estilo de copas de los mario kart), y 8 autos para cada estilo de carrera, implementación de vida de los vehículos en caso de choques normales o entre vehículos, y estadísticas distintas para los vehículos.

Alcance Mínimo: El alcance mínimo de nuestro juego va a tener: Modo time trial, un  modo multijugador contra al menos 1 jugador más en línea, mínimo 1 estilos de carrera, 4 autos, e implementación de vida para cuando chocas el coche.

# 2 \- Temas a investigar: 

## 2.1 \- Bibliotecas y motor de juego: 

LibGDX como motor principal de desarrollo, utilizando las herramientas y sub librerías que provee que van a facilitar más el desarrollo del juego. Para el motor de físicas y hitbox se usará Box2D, Scene2D

## 2.1 \- Herramientas de desarrollo: 

Para crear los mapas 2D se utilizará el software por excelencia del 2D: Paint.net o pixel art, ya que es el más versátil y amplio para crear los assets a nuestro gusto y forma, además que utilizaremos Tiled para la creación de mapas.

## 2.3 \- Assets del proyecto: 

Lo ideal sería crear 100% nuestros assets, partiendo del 3D pero en fotogramas del movimiento que realizan los autos, los modelos salen de Sketchfab u otros sitios donde se aportan modelos gratis, y en término de los mapas los crearemos nosotros.

## 2.4 \- Música y efectos de sonido: 

Para la música se consultaron los portales como youtube para buscar canciones que queden acordes al mapa o la situación, y efectos que se adapten a los autos y los distintos eventos que pasen

## 2.5 \- Gestión del proyecto: 

La idea es almacenar y gestionar el proyecto desde la plataforma de Github, y llevar una documentación que registre los cambios hechos, assets, música, y links de investigación

# 3 \- Descripción de la propuesta: 

## 3 .1 \- Concepto y trama del juego: 

Sos un piloto llamado Jasko P. Balini fue invitado VIP a participar de unas de las carreras más prestigiosas, privilegiadas y extremadamente mortales del mundo luego de demostrar su habilidad en las carreras callejeras. La idea es que compitas por el podio contra 8 competidores en una pista y volverte de los pilotos más habilidosos que el mundo haya visto nunca. En distintas categorías como: Rally, F1 y Carrera Estándar.

## 3.2 \- Vista y aspecto gráfico: 

La idea de la vista y aspecto gráfico en nuestro proyecto, es la de una vista desde detrás del vehículo, y unos gráficos pixel art, estas dos cosas al estilo Super Mario Kart  o F-Zero (Mode-7). Ejemplos abajo.

![](https://i.ibb.co/rf391bvC/jh.png)
##
![](https://i.ibb.co/gb76fQL5/sdfsaf.png)

## 

## 3.3 \- Controles del Juego: 

Acelerar: W  
Frenar / Reversa: S  
Izquierda A, Derecha D  
Reiniciar auto: R  
Freno de mano: Espacio  
Pausa: Esc  
Empezar: Enter  
Usar Turbo: Shift

## 3.4 \- Mecánicas: 

Multijugador: El juego va a permitir que puedas competir con otros jugadores en línea  
(Un máximo de 8), cuando juegues multijugador vas a tener que competir con tus amigos para ver quien es el más rápido, quien hace mejores curvas, y quien se lleva ese turbo que está en el camino.

Estado del vehículo (salud): Una mecánica a tener en cuenta es el estado del vehículo, ya que este al chocar se va a ir deteriorando mediante una barra de salud, al quedarte sin esta, el vehículo se destruirá y quedarás descalificado de la carrera.

Tiempo Récord: Otra mecánica a tomar en cuenta es la de los tiempos récords, al terminar una carrera, se guardará cuanto tiempo tardaste en completarla, esto para que la próxima vez que juegues, puedas saber si rompiste tu récord o no.

Turbo: Otra mecánica que vamos a implementar va a ser la de poder utilizar turbo para acelerar más rápido. En la pista habrán Turbo Blocks,  que al chocar con ellos, te van a dar un objeto usable con la tecla Shift, el cual al presionar la tecla, podes realizar el turbo (El cual aumenta tu velocidad), aunque este se gasta al utilizarlo. Cabe aclarar que no vas a poder tener más de un Turbo a la vez. Y que en carreras que se trate de dar varias vueltas (Estándar) el TurboBlock reaparece en la pista luego de 5 segundos.

Checkpoints: En el caso del estilo de carrera de rally la idea es poner (dependiendo de la longitud de la pista) de 3 a 5 checkpoints dividiendo la pista, y al cruzar los jugadores cada checkpoint se pueden ver las posiciones, al finalizar la carrera cada auto hará una suma del tiempo que hizo al cruzar cada checkpoint y se sabrá en qué puesto quedó cada jugador

Reglas y objetivos:  
Ganar: La idea es avanzar más puestos posibles y llegar al podio, cualquier tipo de choque contra los demás vehículos es legal, mientras tengas cuidado de no quedarte sin vida en el proceso.

### 3.4.1 \- Estilos de Carrera

Acá vamos a amplificar sobre los estilos de carrera.

En todos los estilos de carrera la salud del auto será siempre la misma. y esta no es una estadística individual por cada auto distinto o estilo. Otra aclaración es que vas a tener todos los autos desbloqueados y no se diferencian en mejoras o estadísticas de fabrica (velocidad, peso, grip, etc) ya que va a ser un juego estilo Arcade.

Estándar: En este estilo vas a conducir con autos de carreras variados (Habiendo autos un poco mejores en algunos aspectos y peores en otros), va a ser como el punto medio entre la conducción con derrapes del modo Rally, y la conducción con mucho agarre del F1.

Velocidad	\[••••-\] (4/5)  
Agarre             \[••••-\] (4/5)  
Aceleración     \[•••–\] (3/5)

F1: En este estilo vas a conducir con autos de la F1, las estadísticas de estos van a ser iguales, siendo iguales entre sí fuera de su diferencia en diseño, estos autos van a ser muy rápidos, y con mucho agarre.

Velocidad	\[•••••\] (5/5)  
Agarre             \[•••••\] (5/5)  
Aceleración     \[•••••\] (5/5)

Rally: En este estilo vas a conducir autos variados utilizados en Rally, estos se especializan en los derrapes y su buena aceleración, con poco agarre, al igual que en el estándar, habrán coches con mejores en algunos aspectos y peores en otros, cabe aclarar que en este modo no habrán Turbo Blocks, los cuales te dan el objeto de turbo, esto ya que los mapas serán menos anchos, y por razones de balanceo los desactivamos.

Velocidad	\[•••–\] (3/5)  
Agarre             \[••—\] (2/5)  
Aceleración     \[••••-\] (4/5)

(Cabe aclarar que estos puntos representan una idea de que tan buenos son en estos aspectos en una escala de 5, pero puede que los cambiemos con el cambio del tiempo y no son finales, ya que al querer realizar variación de vehículos en el modo Estándar y Rally, probablemente hagamos una escala mayor para no desbalancear las estadísticas de los autos.)

## 3.5 \- Diseño de mapas: 

Los mapas van a estar variados en 2 tipos: Estándar y de Punto A, hasta punto B.

## 

### 

### 3.5.1 \-  Estándar:

Los mapas estándar se van a basar en dar cierta cantidad de vueltas a la pista, estos tipos de mapas se van a utilizar en el “Estilo de carrera” Estándar y F1, la cantidad de vueltas que se tenga que dar en cada pista va a variar según su longitud, aunque generalmente serán de 3 vueltas, en el caso de pistas más cortas y repetitivas, podrán ser de hasta 6 vueltas. Estos mapas tendrán Objetos de Turbo por la pista, los cuales podrán ser utilizados por los corredores cuando chocas contra ellos, poniéndolos en un tiempo de espera.

Estos mapas van a estar estilizados en ambientes de pistas de carreras, o circuitos callejeros

### 3.5.2 \-  Punto A, hasta B:

Los mapas de Punto A hasta B, se van a basar en, como dice el nombre, llegar de punto A hasta el B, sin dar vueltas, estos tipos de mapas se van a utilizar en el “Estilo de carrera” Rally, en estas carreras, además, podrás ver tu diferencia de tiempo contra tus contrincantes al pasar por ciertos checkpoints. Cabe aclarar que los tipos de carrera Rally no tendrán los objetos de turbo.

Estos mapas van a estar estilizados en ambientes más salvajes, en el sentido que van a realizarse por lugares como montañas, bosques, etc.

## 3.6 \- Elementos del juego: 

Autos: Los autos son los elementos principales del juego, de estos van a haber una variedad por cada estilo de carrera.

Meta: La meta principal es a la que uno busca llegar antes que nadie, esta se determina como tanto el punto de salida de los vehículos, como el de llegada al finalizar la carrera.

Turbo Blocks: Son objetos que estarán por los mapas, los cuales al agarrarlos te dan el objeto de Turbo.

CheckPoints: Son puntos del mapa los cuales determinan tu posición, y en el caso de rally, además, una comparación de tiempo.

### 3.6.1 \- HUD

Se refiere a la Interfaz del juego, la cual tendrá lo siguiente:

Velocímetro: Te muestra qué tan rápido estás yendo

Posición: Tu posición actual en la carrera, basado en checkpoints

Tiempo: Tu tiempo actual

Tiempo de comparación: En el caso de rally, cuando alguien pase por un checkpoint, se mostrará el tiempo de cada uno y una comparación en base a ello.

Vuelta: En que vuelta estas y cuantas te falta.

Salud del Auto: En todos los estilos de carrera, una de las mecánicas es cuidar de la salud de tu auto, cada que chocas contra un muro o auto la salud baja, representada en porcentajes, siendo 100% que el auto está perfecto, y 0% la destrucción del auto que te elimina de la carrera. 

# 4 \- Aportes: 

Si bien el juego es un juego de carreras como cualquier otro del cual nos basamos, la diferencia que tiene es que en vez de estar especializado en 1 solo estilo de carrera, este incluye 3 distintos (Rally, F1, y Carrera Estándar)

Algo que diferencia nuestro juego a los demás, es que vamos a tener mapas que no terminan donde empiezan, a lo que se refiere esto, es que no es un recorrido donde das vueltas una cantidad de veces, sino que llegar del punto A al punto B lo más rápido posible, esto amplía las posibilidades para crear mapas con temáticas interesantes.

No solo los mapas van a ser la única diferencia, sino que también nuestro juego va a tener un sistema de salud de vehículo, lo cual va a hacer que tengas que ir con más cuidado al querer ir rápido para terminar primero, ya que si te quedas sin salud vas a perder el juego y quedarás descalificado.