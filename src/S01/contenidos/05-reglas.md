# PREPRODUCCIÓN Y DISEÑO DE UN VIDEOJUEGO ARCADE

## 5. Las reglas del videojuego {.animate-title}

Las reglas definen qué puede suceder y qué no puede suceder. Un videojuego debe tener reglas claras y coherentes.

Para nuestro proyecto estableceremos algunas reglas.

#### Reglas del jugador
1. La nave puede moverse en ocho direcciones.
2. No puede abandonar los límites de la pantalla.
3. Puede disparar mientras tenga capacidad de hacerlo.
4. Tiene tres vidas iniciales.
5. Recibe daño al entrar en contacto con determinados enemigos o proyectiles.

#### Reglas de los enemigos
1. Aparecen en zonas determinadas.
2. Siguen patrones de movimiento.
3. Pueden disparar contra el jugador.
4. Desaparecen cuando pierden toda su vida.
5. Otorgan puntos al ser destruidos.

#### Reglas de las mejoras
1. Aparecen en determinadas condiciones.
2. Pueden recogerse mediante contacto.
3. Tienen una duración limitada.
4. Modifican temporalmente alguna característica de la nave.

### 5.1. Tabla de reglas

Conviene documentar las reglas más importantes.

| Elemento |	Regla |	Resultado |
| :----    | :----  | :----- |
| Nave | Sale de los límites | Se limita su movimiento. | 
| Proyectil | Impacta en un enemigo	| El enemigo recibe daño. |
| Enemigo	| Pierde toda su vida |	Se destruye y suma puntos. |
| Jugador	| Recibe un impacto	| Pierde una vida. |
| Jugador	| Pierde todas las vidas |	Termina la partida. |
| Power-up | Entra en contacto con la nave | Se activa una mejora. |

Estas reglas servirán posteriormente para definir el comportamiento de los objetos y las condiciones de los scripts.

