# PREPRODUCCIÓN Y DISEÑO DE UN VIDEOJUEGO ARCADE

## 3. El Game Design Document (GDD) {.animate-title}

Un GDD (_Game Design Document_) es un documento que describe cómo será un videojuego.

No existe un único formato obligatorio. Puede ser un documento extenso, una presentación, una wiki o incluso una ficha de una sola página. En proyectos pequeños y educativos resulta especialmente útil utilizar un GDD de una página.

Su objetivo es concretar las características principales del videojuego sin dedicar demasiado tiempo a documentación.

### 3.1. ¿Qué debe incluir un GDD?

Para nuestro proyecto utilizaremos los siguientes apartados:

| Apartado | Descripción |
| :---  | :--- | 
| Título | Nombre del videojuego |
| Género  | Tipo de videojuego |
| Premisa	 | Resumen de la historia o situación |
| Objetivo |	Qué debe conseguir el jugador |
| Protagonista  |	Personaje controlado |
| Controles | Acciones disponibles |
| Mecánicas | Acciones y sistemas principales |
| Enemigos | Tipos de adversarios |
| Progresión | Cómo evoluciona la dificultad |
| Puntuación |Cómo se consiguen puntos |
| Victoria | Qué significa ganar |
| Derrota | Qué significa perder |
| Alcance | Qué funcionalidades tendrá el proyecto |


### 3.2. Ejemplo de GDD completo

::: tip **GALAXY DEFENDER** 

**Género**: Shoot 'em up vertical (Arcade).

**Plataforma**: Ordenador.

**Perspectiva**: Vista cenital 2D.

**Duración estimada**: Entre 5 y 10 minutos por partida.

**Premisa**

Una invasión alienígena amenaza la Tierra. El jugador controla una nave de combate que debe atravesar tres oleadas de enemigos y destruir la nave nodriza.

**Objetivo**

Destruir al jefe final sin perder todas las vidas.

**Protagonista:** Una nave espacial controlada por el jugador.

**Controles**

| Tecla |	Acción |
| :---  | :--- | 
| Flechas / WASD |	Movimiento |
| Espacio |	Disparar |
| Escape |	Pausar |

**Mecánicas principales**

* Movimiento libre en ocho direcciones.
* Disparo continuo mientras se mantiene pulsada la tecla.
* Colisiones con enemigos y proyectiles.
* Sistema de vidas.
* Recogida de mejoras.
* Combate contra un jefe final.

**Enemigos**

| Enemigo |	Comportamiento | Puntuación |
| :---  | :--- | :---  |  
| Caza ligero |	Avanza en línea recta |100 |
| Caza rápido |	Se desplaza lateralmente |	200 |
| Nave pesada |	Resiste varios  impactos |	500 |
| Nave nodriza |Jefe final |	2000 |

**Power-ups**

* Disparo doble.
* Escudo temporal.
* Aumento de velocidad.

**Progresión**

1. _Oleada 1_: enemigos sencillos.
2. _Oleada 2_: mayor cantidad y velocidad.
3. _Oleada 3_: enemigos combinados.
4. _Fase final_: jefe con varios patrones de ataque.

**Victoria**: Destruir la nave nodriza.

**Derrota:** Perder todas las vidas.

**Alcance del proyecto**

El videojuego tendrá:

* Una pantalla principal.
* Un escenario con desplazamiento vertical.
* Una nave controlable.
* Tres tipos de enemigos.
* Tres oleadas.
* Un jefe final.
* Tres mejoras.
* Un sistema de puntuación.
* Un HUD.
* Música y efectos sonoros.
* Pantallas de inicio, pausa y derrota.

:::