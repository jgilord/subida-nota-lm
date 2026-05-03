# Práctica: Desarrollo de un Videojuego 2D con Phaser

## Descripción del Juego y la Practica
En esta práctica, desarrollarás un videojuego de plataformas utilizando vanilla HTML, CSS,
JavaScript y el motor Phaser. El juego consiste en controlar a un personaje en una pantalla
de 800x600 píxeles con el objetivo de recolectar estrellas para sumar puntos. El desafío
principal radica en evitar las bombas de rebote que aparecen cada vez que completas una
ronda de estrellas; si una bomba te toca, el juego termina (Game Over).

Vamos a ir realizando poco a poco la practica, capitulo a capitulo y me vas a indicar las capturas a realizar.

## Desarrollo de la Práctica
- Capítulo 1: Configuración Inicial
	- Tarea: Crear las carpetas assets y src, e integrar la versión comprimida
	phaser.min.js. Configurar el objeto config con el tipo Phaser.AUTO,
	dimensiones de 800x600 y las funciones preload, create y update.
	- Captura: Estructura de carpetas y pantalla negra inicial del juego.

- Capítulo 2: Cargando Recursos
	- Tarea: Cargar las imágenes en preload (cielo, plataforma, estrella, bomba). El
	personaje debe cargarse como un spritesheet de 288x48 píxeles, dividido en
	frames de 32x48. Centrar el fondo en las coordenadas (400, 300).
	- Captura: Código de carga y el fondo del cielo visible y centrado.

- Capítulo 3: Construyendo el Mundo
	- Tarea: Activar las físicas Arcade con una gravedad de 300. Crear un grupo estático
	(staticGroup) para las plataformas y posicionar la plataforma base en (400, 568).
	- Captura: La primera plataforma visible sobre el fondo.

- Capítulo 4: Las Plataformas (Teoría y Refuerzo)
	- Tarea: Entender la diferencia entre cuerpos dinámicos (se mueven y rebotan) y
	estáticos (tienen posición fija y no les afecta la gravedad). Escalar la plataforma
	base al doble (setScale(2)) y llamar obligatoriamente al método refreshBody()
	para notificar al sistema de físicas el cambio de tamaño.
	- Captura: Código donde se aplica setScale(2) y refreshBody().

- Capítulo 5: El Jugador
	- Tarea: Crear el sprite del jugador con físicas dinámicas y un rebote de 0.2.
	Configurar las animaciones left (frames 0-3), turn (frame 4) y right (frames 5-8)
	con una repetición constante (-1).
	- Captura: Personaje en escena y bloques de código de las animaciones.

- Capítulo 6: Cuerpos y Velocidad
	- Tarea: Utilizar la propiedad Body para ajustar la gravedad del jugador a 300.
	Implementar el collider entre el jugador y las plataformas
	(this.physics.add.collider(Player, platforms)) para que el personaje
	pueda caminar sobre ellas sin caerse.
	- Captura: El personaje de pie sobre una plataforma y el código del collider.

- Capítulo 7: Controlando el Personaje
	- Tarea: Crear el objeto cursor para captar el teclado. Programar el movimiento en
	update: velocidad -160 para la izquierda, 160 para la derecha y 0 para detenerse.
	El salto (-330) solo debe permitirse si el jugador toca el suelo.
	- Captura: Código de movimiento en update y captura del personaje saltando.

- Capítulo 8: Agregando las Estrellas
	- Tarea: Crear un grupo dinámico de 12 estrellas con un rebote aleatorio (0.4 a 0.8).
	Implementar la función collectStar para que las estrellas desaparezcan al ser
	tocadas mediante el método overlap.
	- Captura: Estrellas rebotando en las plataformas y el código de recolección.

- Capítulo 9: Puntos y Puntuación
	- Tarea: Crear una variable score (iniciada en 0) y un objeto de texto en (16, 16).
	Configurar setText dentro de la función de recolección para que cada estrella
	sume 10 puntos.
	- Captura: El marcador de score actualizándose al recoger estrellas.

- Capítulo 10: Bombas de Rebote y Game Over
	- Tarea: Al recoger todas las estrellas, deben reaparecer y lanzarse una bomba en
	una coordenada X aleatoria opuesta al jugador. Si el jugador choca con una bomba,
	activar la función hitBomb para pausar el juego, teñir al personaje de rojo y activar
	el estado de Game Over.
	- Captura: El personaje teñido de rojo tras chocar con una bomba y el código de la
	lógica de bombas.