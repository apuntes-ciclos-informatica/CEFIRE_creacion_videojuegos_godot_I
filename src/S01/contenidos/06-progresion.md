# PREPRODUCCIÓN Y DISEÑO DE UN VIDEOJUEGO ARCADE

## 6. Diseño de la progresión y dificultad {.animate-title}

Un videojuego arcade necesita una progresión. Si todos los enemigos tienen el mismo comportamiento y aparecen con la misma frecuencia, el juego puede resultar repetitivo. Por eso es necesario diseñar una evolución del desafío.

### 6.1. Ejemplo de progresión

| Fase | Enemigos |	Dificultad |
| :--: | :----    | :-----     |
| 1	| Cazas básicos	| Baja |
| 2	| Cazas básicos y rápidos |	Media |
| 3	| Cazas rápidos y pesados	| Alta |
| 4	| Jefe final |	Muy alta |

La dificultad puede modificarse mediante:

* Velocidad de los enemigos.
* Frecuencia de aparición.
* Cantidad de proyectiles.
* Resistencia de los adversarios.
* Complejidad de los patrones de movimiento.

### 6.2. Curva de dificultad

Una representación simplificada:

![Gráfica dificultad vs tiempo](/img/contenidos/S01/dificultad_vs_tiempo.png)

La dificultad debe aumentar progresivamente.

> [!TIP]
> No es necesario que cada fase sea siempre más difícil que la anterior. También podemos introducir pequeños momentos de descanso para que el jugador pueda recuperarse.

### 6.3. El equilibrio del juego

El equilibrio consiste en ajustar las reglas para que el desafío sea justo.

Algunas preguntas útiles:

* ¿La nave se mueve demasiado rápido?
* ¿Los enemigos tienen demasiada resistencia?
* ¿Hay suficientes oportunidades para conseguir mejoras?
* ¿Los proyectiles son fáciles de esquivar?
* ¿El jefe final es demasiado difícil?
* ¿La partida termina demasiado pronto?

Estas preguntas se resolverán mediante pruebas de usuario de juego.
