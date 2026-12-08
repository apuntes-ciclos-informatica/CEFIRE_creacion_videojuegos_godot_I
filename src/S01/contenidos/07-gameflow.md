# PREPRODUCCIÓN Y DISEÑO DE UN VIDEOJUEGO ARCADE

## 7. El flujo de juego (Game Flow) {.animate-title}

El flujo de juego describe las diferentes fases por las que pasa el jugador.

Nuestro videojuego tendrá los siguientes estados:

* Menú principal.
* Inicio de partida.
* Juego activo.
* Pausa.
* Victoria.
* Derrota.

### 7.1. Diagrama de flujo

Este diagrama permite visualizar las transiciones entre las diferentes situaciones del videojuego.

```mermaid
flowchart TD
    A[Menú principal] --> B[Iniciar partida]
    B --> C[Juego activo]
    C --> D{¿Pausa?}
    D -->|Sí| E[Menú de pausa]
    E -->|Continuar| C
    E -->|Salir| A
    D -->|No| F{¿Vidas agotadas?}
    F -->|Sí| G[Derrota]
    F -->|No| H{¿Jefe derrotado?}
    H -->|No| C
    H -->|Sí| I[Victoria]
    G --> J[Volver a jugar]
    I --> J
    J --> B
```

En Godot, posteriormente, podremos implementar este comportamiento mediante variables de estado, escenas y señales.

### 7.2. Estados del juego

Una forma sencilla de organizar el videojuego consiste en utilizar estados.

| Estado |	Descripción |
| :---   |  :--- |
| MENU	|  Se muestra el menú principal. | 
| PLAYING	| La partida está activa. | 
| PAUSED | 	La partida está detenida. | 
| GAME_OVER	| El jugador ha perdido. | 
| VICTORY	| El jugador ha ganado. | 

La ventaja de definir estos estados antes de programar es que evitamos mezclar comportamientos. Por ejemplo, cuando el juego está pausado, no deberían seguir moviéndose los enemigos ni avanzar los proyectiles.

