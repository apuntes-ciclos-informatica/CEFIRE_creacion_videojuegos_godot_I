# PREPRODUCCIÓN Y DISEÑO DE UN VIDEOJUEGO ARCADE

## 8. El alcance del proyecto  {.animate-title}

### 8.1 Qué vamos a construir

Uno de los errores más habituales al comenzar un videojuego consiste en intentar desarrollar demasiadas funcionalidades. Para evitarlo, es necesario establecer el alcance. El alcance define qué elementos formarán parte del producto final y cuáles quedarán fuera.

### 8.2. MVP: producto mínimo viable

El MVP (Minimum Viable Product, o producto mínimo viable) es un concepto central en metodologías ágiles. Se define como la versión más simple de un producto que permite:

* Entregar valor real a los usuarios (aunque sea limitado).

* Ser usado en condiciones reales.

* Obtener feedback rápido del mercado.

* Con el mínimo esfuerzo y coste posible.

No es un prototipo en papel ni una idea teórica: es algo que el cliente puede usar de verdad, aunque tenga pocas funciones. Debe permitirte quedarte con la mínima versión funcional de tu producto que te permita comprobar si tu idea resuelve un problema real y si la gente estaría dispuesta a usarlo o pagar por él.

> El MVP no es construir el 15% del producto. Es construir el 100% del 15% del producto.

En nuestro proyecto, el MVP podría incluir:

* Una nave controlable.
* Un enemigo.
* Un sistema de disparo.
* Colisiones.
* Una condición de victoria.
* Una condición de derrota.

Una vez conseguido, podemos ampliar el juego.

### 8.3. Evolución del proyecto
```mermaid
flowchart TD
    A[MVP] --> B[Movimiento y disparos]
    B --> C[Enemigos y colisiones]
    C --> D[Puntuación y vidas]
    D --> E[Oleadas y power-ups]
    E --> F[Jefe final]
    F --> G[Menús y audio]
    G --> H[Videojuego terminado]
```

### 8.4. Clasificación de funcionalidades

Podemos clasificar las funcionalidades en tres niveles:

| Prioridad	| Descripción	| Ejemplo |
| :-- | :--: | :---: |
| Imprescindible (_Must_) |	Necesaria para completar el juego |	Movimiento y disparos. |
| Deseable (_Should_) |	Mejora la experiencia |	Power-ups y jefe final. |
| Opcional (_Could_) | Se incorpora si queda tiempo |	Récords, logros o efectos especiales.  |

Esta clasificación permite tomar decisiones cuando el tiempo de desarrollo es limitado.

