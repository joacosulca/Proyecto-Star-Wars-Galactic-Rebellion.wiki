# Propuesta de Tema - Star Wars: Galactic Rebellion


## 1. Introducción

### 1.1 Objetivo

El objetivo de trabajo es desarrollar un videojuego en red en 2D para PC, el juego estará inspirado en varios juegos clásicos, Galaga, Space Invaders y 1942, pero con la temática del universo de Star Wars. Tendrá un multijugador similar al juego TETR.IO, consta de dos jugadores en una pantalla dividida el cual cada jugador deberá derrotar a las naves enemigas para sobrevivir. Ganará aquel jugador que sobreviva hasta el final u obtenga mayor cantidad de puntos al finalizar el tiempo. El juego será programado en Java version 12 e integrará el framework LibGdx en su versión 1.13.1

![1](https://github.com/user-attachments/assets/a070273a-7bff-45c8-ad32-7727f869d6e2) 

Figura 1. Imagenes de ilustración a las inspiraciones (1era juego tipico de galaga, 2do “TETR.IO” para explicar la mecanica de pantalla dividida)

### 1.2 Alcance y explicaciones generales

El alcance del proyecto “**Star Wars: Galactic Rebellion**” involucra 

### Tecnologías a Utilizar: 
- **Lenguaje de programación**: Java 12
- **Framework gráfico**: LibGDX 1.13.1
- **Plataforma de ejecución**: PC (Windows/Linux/Mac)
- **Red**: Multijugador en línea para 2 jugadores (estilo TETR.IO)
- **Género**: Shooter arcade espacial (inspirado en Galaga, Space Invaders y 1942)


### Alcance Deseable
La versión ideal del proyecto busca ofrecer una experiencia de juego completa, tanto visual como funcional, con un sistema de multijugador en red y una variedad de contenidos. El alcance deseable incluye:

### Modos de juego
- Modo un jugador con oleadas de enemigos.
- Modo multijugador en línea (2 jugadores interactuando en tiempo real, en una sola pantalla).
- Modos en Multijugador:
  - Último en pie: El último jugador en seguir vivo gana
  - Tiempo Limitado: Gana el último en perder o el jugador con mayor puntaje al finalizar el contador.


## Jugabilidad y elementos del juego
- Varios tipos de enemigos (naves TIE, Destructores Estelares y Estrella de la muerte y muchos más).
- Oleadas crecientes de dificultad y jefes especiales.
- Power-ups temporales: disparos múltiples, escudos, velocidad, granadas, etc.
- Selección de naves personalizables para los jugadores.(Halcón Milenario, Caza Mandaloriano, X-Wing, etc). Con distintos tipos de ataques especiales.
- Mecánica de puntuación en tiempo real y tabla de rankings online.
- Cada jugador puede ingresar su nombre.
- Sistema de mejora de estadísticas, como una tienda con la que se usará las recompensas/monedas por partida.
- Salas/lobbys online para organizar la partida.
- Sección para crear tu propia nave. 
- Recompensas por partida como monedas, en el que se dará más por salir victorioso en el multijugador y por el número de oleadas alcanzadas.


### Visuales y Audio
- Estética inmersiva retro con elementos de Star Wars.
- Efectos especiales de disparos y explosiones.
- Música de fondo y sonidos inspirados en el universo temático.


### Alcance Mínimo
En caso de no poder alcanzar el alcance deseable, como mínimo se implementara:
- Modo un jugador con oleadas de enemigos.
- Modo multijugador en línea (2 jugadores en simultáneo en pantalla dividida).
- Modo Multijugador
  1. Último en pie: El último jugador en seguir vivo gana
- Varios tipos de enemigos (naves TIE, Destructores Estelares y Estrella de la muerte).
- Oleadas crecientes de dificultad y jefes especiales.
- Power-ups temporales: disparos múltiples, escudos, granadas, etc.
- Mecánica de puntuación en tiempo real y tabla de rankings online.
- Cada jugador puede ingresar su nombre.
- Estética retro con elementos de Star Wars.


## 2. Temas a investigar

### Música y Efectos Sonoros
- Bancos de Sonido: Identificar recursos donde se puedan obtener música y efectos sonoros libres de derechos o con las licencias adecuadas.
- Integración de Sonido en LibGdx: Investigar cómo incorporar y manejar música y efectos sonoros dentro del juego usando LibGdx.	


### Gestión del Proyecto
- Control de versiones: Aprender a usar sistemas de control de versiones como Git para gestionar el código fuente del proyecto.

### Temática
- Historia: Una investigación en profundidad del universo cinematográfico y de entretenimiento de Star Wars, para lograr una fuerte implementación en el juego.

## 3. Descripción de la propuesta

###Concepto y Trama del Juego
El nombre del juego es **"Star Wars: Galactic Rebellion"**. Este está desarrollado dentro del universo de Star Wars en el que tomaremos el mando de los rebeldes en distintas naves para luchar contra el imperio para detener su dictamen y traer la paz. Sobre la jugabilidad, nos abarcaremos en intensas batallas de naves sobre distintos escenarios que presentaran varios enemigos de muchos tipos teniendo desde los básicos hasta jefes imponentes con sus propias maneras de atacarnos que harán todo lo posible para destruirnos.

![image](https://github.com/user-attachments/assets/ebaf8855-2783-48cf-9097-b189ea993eeb)
**Figura 2**. Portada del juego

### Vista y Aspecto Gráfico
"**Star Wars: Galactic Rebellion**" se presentará con una vista desde arriba, similar a la utilizada en los juegos tipo galaga, space invaders, etc. Los jugadores podrán ver el entorno desde lo alto, lo que les permitirá tener una visión completa y clara del área circundante. Los gráficos serán en 2D, con un estilo pixel art detallado y colorido que enfatiza el entorno futurista y galáctico. Este estilo gráfico no solo crea una atmósfera inmersiva, envolvente, y atractiva, sino que también facilita la navegación y la interacción con los elementos del juego.

![image](https://github.com/user-attachments/assets/c738a964-3791-4c08-8537-28425955e640)
**Figura 3**. Aspecto gráfico del juego (concepto)

### Controles del Juego
- **Movimiento**: Las teclas de flechas (↑, ↓, ←, →) o las teclas W, A, S, D para mover al personaje en las cuatro direcciones.
- **Interacción**: El mouse se utiliza para interactuar con las opciones del menú.
- **Disparo**: Con la tecla espacio se realizará un disparo simple.
- **Menú de Pausa**: La tecla Esc abre el menú de pausa, permitiendo acceder a opciones de Menú o Reanudar la partida.
- **Cambiar armamento**: Con en la tecla [1] se encuentran los disparos normales, la tecla [2] las granadas y la tecla [3] la habilidad especial.
### Mecánicas de Juego
- **Recoger Perks**: Los jugadores pueden recoger ciertos power ups temporales al derrotar las naves enemigas.
- **Combate**: Los jugadores deben defenderse de las naves enemigas utilizando los disparos para hacerles daño.
- **Multijugador**: Los jugadores pueden competir con otros jugadores en línea.

### Objetivos
- **Supervivencia**: El principal objetivo es sobrevivir el mayor tiempo posible, ser la última nave sobreviviente o reunir la mayor cantidad de puntos
- **Construcción de una Comunidad**: Los jugadores pueden establecer y desarrollar una comunidad o competitividad, mejorando sus habilidades.

### Diseño de Niveles y Mapas
- **Planeta Tatooine**: Un planeta que su principal característica es el entorno montañoso y desértico.
- **Planeta Hoth**: Otro planeta que su característica es ser frío y muy rocoso.
- **Planeta Mando**: Este planeta en el que siempre llueve tiene la diferencia de tener la ciudad futuristica.
- **Espacio**: Un entorno negro y vacio lleno de estrellas y signos de duras batallas.

### Personajes y Elementos del Juego

**Personajes**
- Personajes Jugables: Los jugadores pueden personalizar sus avatares, eligiendo entre diferentes apariencias, que cada uno presenta diferentes habilidades especiales.

![image](https://github.com/user-attachments/assets/31ea2d8d-e469-4feb-a0bd-494d0324b465)
  **Figura 4**. Naves (concepto)

**Enemigos**
- Naves imperiales: 

**Caza TIE básica**: Esta nave solo se moverá de la derecha e izquierda para abajo así hasta llegar a la nave del jugador y destruirlo.

![image](https://github.com/user-attachments/assets/47a7c1dd-8acb-4977-a7bf-3399e27d18d9)

**Caza TIE con cañones**: Variante del caza TIE que tendrá cañones con los que podrá disparar hacia el jugador de manera vertical.

![image](https://github.com/user-attachments/assets/2cf2130e-34fc-4d45-8392-16b738bceb74)

**Caza TIE kamikaze**: Otra variante del caza TIE que irán en conjunto a la última dirección del jugador suicidándose.

![image](https://github.com/user-attachments/assets/217665e6-c1e7-4fe3-860b-049b75c2b273)

**Estrella de la muerte**: Una nave/planeta de tamaño gigantesco que disparará un rayo destructor.

![image](https://github.com/user-attachments/assets/80ebebb0-11b1-479d-8cc5-547d80ce8c4c)

**Destructor estelar**: Una nave muy grande que tiene varios cañones láser.

![image](https://github.com/user-attachments/assets/4c98421b-c759-4abb-885a-34610796ba31)


**Elementos del Juego**
**Power-Ups**
- **Doble Disparo**: En vez de disparar un rayo, dispara dos temporalmente.
- **Llave/Reparación**: Recupera una insignia (Vida).
- **Escudo**: Adquiere invulnerabilidad temporal.
- **Granada azul**: Le otorga una granada al jugador para dañar varias naves enemigas.
**Trampa**
- **Granada roja**: Granada que daña al jugador sacando dos vidas.

Videos de referencia:
```
Las mecánicas serían similares a las de Space Invader 
https://www.youtube.com/watch?v=MU4psw3ccUI (3:54 minutos)
El multijugador (pantalla dividida) similar al de TETR.IO
https://www.youtube.com/watch?v=a-VjN5fPKA8 (Minuto 2:10 en adelante)
```

## 4. Aportes 

El desarrollo del proyecto **"Star Wars: Galactic Rebellion"** representa un aporte significativo en diversos aspectos, tanto técnicos como creativos. A continuación, se detallan las principales contribuciones del equipo y del juego:
### 4.1 Aportes Técnicos


- **Conectividad en red**: El juego introduce funcionalidades multijugador online, similar a TETR.IO, permitiendo partidas entre dos jugadores conectados a través de la red, fomentando el aprendizaje en programación de redes y sincronización en tiempo real.


- **Sistema modular de juego**: El diseño del juego contempla distintos modos (un jugador, multijugador competitivo) lo que favorece una estructura escalable y adaptable.


### 4.2 Aportes Creativos
- **Ambientación temática inspirada en Star Wars**: Se hace uso del universo de Star Wars como inspiración para naves, enemigos, escenarios y efectos visuales, lo que brinda una experiencia inmersiva y reconocible para los jugadores.


- **Diseño visual tipo pixel art**: La elección del estilo retro en 2D mezcla la nostalgia de los arcades clásicos con una estética moderna, manteniendo una presentación atractiva y clara.


- **Diseño de niveles y power-ups originales**: Se incluyen escenarios variados como Tatooine, Hoth, Mando, y el espacio, y elementos únicos como perks, granadas y trampas que varían la jugabilidad.

## 5. Progresión 

El juego tendrá una curva de dificultad progresiva mediante oleadas, cada una de estas incrementará el número y la agresividad de los enemigos que tenga. Las primeras oleadas incluyen enemigos básicos en poca cantidad (como por ejemplo cazas TIE), mientras que a medida que se avance aparecerán enemigos más fuertes y mayor cantidad (como cazas tie kamikazes), por último, en oleadas más avanzadas aparecerán jefes los cuales requerirán estrategias especiales(un ejemplo de estos es la estrella de la muerte). Al finalizar el tiempo, el jugador con más puntaje resultará victorioso.

## 6. Sistema de vidas y salud

Al iniciar el juego, el jugador contará con 3 vidas representadas en forma de insignias. Cada impacto enemigo o daño recibido por trampas (por ejemplo granadas rojas) restará una vida, al perder todas las vidas el jugador será eliminado. Las insignias pueden recuperarse mediante power ups como la Llave/Reparación.
- El máximo de vidas acumulables es de 5.
- Al perder una vida, el jugador tendrá una vulnerabilidad temporal la cual durará 1,5 segundos.
- Algunos enemigos quitan más de una vida(por ejemplo, la granada roja quita 2).

## 7. Interfaz de usuario (hud)

Cada jugador tendrá su propia interfaz.
Este mostrará la siguiente información en todo momento:
- Puntuación actual del jugador (esquina izquierda).
- Vidas restantes (esquina superior derecha).
- Contador de tiempo(parte central superior).
- Tipo de arma actual y cantidad de granadas disponibles(parte inferior izquierda).
- Power up activo (parte inferior derecha).
Modo multijugador:
Este modo presenta la característica de dividir nuestra pantalla en 2 secciones, la primera sección que será la izquierda mostrará la perspectiva/gameplay en tiempo real de vos jugador, en la segunda sección que vendría a ser la derecha se presentará lo mismo pero lo que ve el rival. Al ser un juego online en otra computadora esto cambiaría de rol, siendo el que es tu rival viéndose desde su pantalla en el lado izquierdo como jugador, y del lado derecho a vos como rival. Esta mecánica se ve inspirada en varios juegos retro que implementan esta característica.

![image](https://github.com/user-attachments/assets/069d0c96-b557-4ad9-b0ed-5e76b4458eb3)
**Figura 4**. Concepto pantalla dividida (ilustrativo)
