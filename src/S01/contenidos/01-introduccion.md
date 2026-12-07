# PREPRODUCCIÓN Y DISEÑO DE UN VIDEOJUEGO ARCADE

## 1. Introducción {.animate-title}

Crear un videojuego no consiste únicamente en escribir código y conseguir que un personaje se mueva por la pantalla. Antes de comenzar a programar es necesario definir qué videojuego queremos construir, qué experiencia queremos ofrecer al jugador y cuáles serán las reglas que gobernarán el mundo del juego.

Esta fase se conoce como preproducción.

La preproducción permite transformar una idea inicial en un proyecto concreto, con unos objetivos, unas mecánicas, unas reglas y un alcance definido.

En el desarrollo profesional de videojuegos, esta fase ayuda a evitar problemas posteriores:

* Comenzar a programar sin tener claro qué queremos conseguir.
* Incorporar demasiadas funcionalidades.
* Diseñar mecánicas que después resultan difíciles de implementar.
* No saber cuándo se considera terminado el videojuego.
* Tener que modificar continuamente el código porque las reglas no estaban definidas.

En este curso utilizaremos un proyecto común: un videojuego arcade de disparos verticales (_vertical shoot 'em up_).

El objetivo será diseñarlo primero y desarrollarlo posteriormente utilizando [Godot](https://godotengine.org/).

## 1.1. ¿Qué es un videojuego arcade?

Los videojuegos arcade se caracterizan por ofrecer una experiencia de juego directa, basada en reglas sencillas y objetivos fácilmente comprensibles. Se definen por tener partidas cortas, acción inmediata y reglas fáciles de entender que priorizan la habilidad y la puntuación frente al realismo o las historias largas.

> [!INFO] 
> Aunque el término nació en las máquinas recreativas de los salones de juego, hoy se usa para describir cualquier título con ese enfoque directo y accesible, sin importar la plataforma.

> [!TIP] Estilo no género
> El estilo arcade es un enfoque o filosofía de diseño que se aplica por encima de los géneros, no un género cerrado. Muchos juegos de diferentes géneros pueden tener estilos arcade. Hay que pensar en _arcade_ como una etiqueta que describe cómo está planteado el ritmo del juego (rápido, sin realismo, pensado para partidas cortas y puntuar), mientras que el género dice qué haces en él (conducir, disparar, saltar o pelear).

Habitualmente incluyen:

* Un objetivo principal.
* Controles simples.
* Una dificultad progresiva.
* Puntuación.
* Vidas o intentos limitados.
* Enemigos y obstáculos.
* Condiciones de victoria y derrota.

Algunos géneros arcade habituales son:

| Género	| Características |
| :---- | :-----------    |
| _Shoot 'em up_	| Disparos y enemigos que aparecen en pantalla. |
| _Plataformas_	| Saltos, obstáculos y desplazamiento. |
| _Beat 'em up_	| Combate contra grupos de enemigos. |
| _Breakout_	| Destrucción de bloques mediante una pelota. |
| _Endless runner_ | Desplazamiento continuo y obstáculos. |
| _Puzzle arcade_ |	Resolución rápida de situaciones mediante reglas sencillas. |
| _Conducción y deportes_ |	Carreras con derrapes imposibles y turbos o  o partidos rápidos  |

Ejemplos de videojuegos arcade:

| Nombre | Género	| Gameplay |
| :---- | :-----------    | :-----: |
| Space Invaders | Shoot 'em up | <iframe width="280" height="157" src="https://www.youtube.com/embed/MU4psw3ccUI?si=WDK-faPjJWuq72N0&amp;start=15" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>  |
| Donkey Kong | Plataformas | <iframe width="280" height="157" src="https://www.youtube.com/embed/KJkcNP4VkiM?si=nVQNkLkwE-26eeD8&amp;start=2" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe> |
| Double Dragon | Beat 'em up | <iframe width="280" height="157" src="https://www.youtube.com/embed/rTy6NS7Bciw?si=gg6o8SlHlALKXsVk&amp;start=2" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe> |
| Moon Patrol | Endless runner | <iframe width="280" height="157" src="https://www.youtube.com/embed/39EsNumG3Fc?si=QbtKGu5N7F4PO_dy&amp;start=2" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe> |
| Tetris | Puzzle | <iframe width="280" height="157" src="https://www.youtube.com/embed/-FAzHyXZPm0?si=fg3AdCMOfhyn6ZmR&amp;start=2" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe> |
| Arkanoid | Breakout | <iframe width="280" height="157" src="https://www.youtube.com/embed/yVf0sqqUMak?si=ToiEVS4mqnmZIywA&amp;start=2" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe> | 

Estos juegos tienen una característica común: el jugador entiende rápidamente qué debe hacer.

## 1.2. ¿Qué es un _shoot 'em up_ vertical u horizontal?

Es un videojuego de disparos en el que el escenario se desplaza verticalmente (normalmente desde la parte inferior hacia la superior de la pantalla) u horizontalmente (de izquierda a derecha)

El jugador controla una nave que debe evitar enemigos y obstáculos mientras dispara contra ellos.

El esquema habitual es:

```text
       PARTE SUPERIOR                     
   ┌─────────────────────┐                   ┌─────────────────────┐
   │                     │                   │                     │
   │      ENEMIGOS       │                   │               <- E  │
   │       ↓  ↓          │                   │            <-    N  │
   │                     │                   │                  E  │
   │        ↓            │        IZQUIERDA  │  ->              M  │  DERECHA
   │                     │                   │  NAVE            I  │
   │       NAVE          │                   │                  G  │
   │        ↑            │                   │            <-    O  │
   │                     │                   │                  S  │
   └─────────────────────┘                   └─────────────────────┘
       PARTE INFERIOR
```

Ejemplos

| Nombre | Gameplay |
| :---   | :---    |
| R-Type | <iframe width="280" height="157" src="https://www.youtube.com/embed/UFHzPfCG-DU?si=qXOfttWnlbdvcu4c" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>    |
| 1942   | <iframe width="280" height="157" src="https://www.youtube.com/embed/kdICR49vbvg?si=lea4f6tSdValeYB0" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>   |

El jugador puede desplazarse en diferentes direcciones, mientras el escenario avanza y aparecen nuevos enemigos.

El objetivo puede consistir en sobrevivir durante un tiempo determinado, conseguir una puntuación o derrotar a un jefe (_boss_) final.


