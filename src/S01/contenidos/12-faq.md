# PREPRODUCCIÓN Y DISEÑO DE UN VIDEOJUEGO ARCADE

## 12. FAQ: preguntas frecuentes  {.animate-title}

### Sobre el diseño del videojuego

**1. ¿Es obligatorio crear una historia para un videojuego arcade?**

  > No. Un videojuego arcade puede funcionar perfectamente sin una historia elaborada. Es suficiente con una premisa que explique el contexto y el objetivo.
  > La historia debe estar al servicio de la experiencia de juego, no convertirse en un obstáculo para el desarrollo.

**2. ¿Qué diferencia hay entre una idea y un GDD?**

> La idea es una descripción general del videojuego.
> El GDD transforma esa idea en un documento organizado que define sus mecánicas, reglas, personajes, objetivos y alcance.

> [!TIP] Ejemplo
> **Idea**: una nave espacial que destruye enemigos.
<br>
> **GDD**: especifica cómo se mueve, cómo dispara, qué enemigos existen, cómo se puntúa y cuándo termina la partida.

**3. ¿Es necesario que el GDD tenga muchas páginas?**

> No. Para un proyecto pequeño resulta suficiente un documento de una página o unas pocas páginas. Lo importante es que permita comprender qué vamos a construir. Un GDD demasiado extenso puede convertirse en una carga documental innecesaria.

**4. ¿Podemos modificar el GDD durante el desarrollo?**

> Sí. El diseño de un videojuego es un proceso iterativo. Es normal descubrir problemas o nuevas posibilidades durante la programación. El GDD debe actualizarse cuando se produzcan cambios importantes.

**5. ¿Todos los videojuegos necesitan un protagonista?**

 > No necesariamente. Hay videojuegos en los que el jugador controla una nave, una pelota, un cursor o incluso un conjunto de unidades. Lo importante es definir qué controla el jugador y cómo interactúa con el mundo.

**6. ¿Qué diferencia hay entre género y mecánica?**

> El género clasifica el tipo de experiencia de juego. La mecánica describe las acciones y reglas que permiten jugar.

> [!TIP]
> **Género**: _shoot 'em up_.<br>
> **Mecánica**: disparar proyectiles mientras se esquivan enemigos.

**7. ¿Qué es un MVP?**

> Es la versión mínima que permite comprobar si la mecánica principal funciona. En nuestro proyecto, sería una nave que puede moverse, disparar y destruir un enemigo. No necesitamos tener todos los niveles ni el jefe final para conseguirlo.

**8. ¿Qué ocurre si queremos añadir muchas funcionalidades?**

> Debemos priorizar. Primero desarrollaremos las imprescindibles (_Must_). Después añadiremos las deseables (_Should_) y, si queda tiempo, las opcionales (_Cloud_). Es preferible terminar un videojuego sencillo que dejar sin terminar uno demasiado ambicioso. Puedes encontrar más información sobre el método [MoSoCoW](https://soka.gitlab.io/blog/post/2019-06-05-tecnicas-metodologias-priorizacion/).

### Sobre las mecánicas y las reglas

**9. ¿Cuántas mecánicas debería tener un arcade?**

> No existe una cantidad obligatoria. Para este proyecto bastan una mecánica principal y varias secundarias. Lo importante es que las mecánicas sean coherentes y aporten algo a la experiencia.

**10. ¿Cuál es la diferencia entre una mecánica y una regla?**

> La mecánica es una acción o sistema de juego. La regla establece las condiciones bajo las que funciona.

> [!TIP] Ejemplo
> **Mecánica**: disparar.<br>
> **Regla**: la nave puede disparar mientras no exista una restricción de cadencia.

**11. ¿Todos los enemigos deben comportarse de forma diferente?**

> No. Podemos reutilizar comportamientos. Sin embargo, introducir algunas diferencias ayuda a generar variedad.<br>
> Por ejemplo, un enemigo puede avanzar en línea recta, otro moverse lateralmente y otro disparar.

**12. ¿Cómo sabemos si la dificultad está bien ajustada?**

> La mejor forma es probar el videojuego. <br>
> Debemos comprobar si el jugador puede aprender las mecánicas, si los desafíos son razonables y si la partida resulta interesante.

> [!TIP]
> No debemos confundir dificultad con frustración.

**13. ¿Es obligatorio incluir un jefe final?**

> No, pero es una buena oportunidad para aplicar lo aprendido. Un jefe final permite combinar diferentes sistemas: movimiento, disparos, colisiones, vidas y patrones de comportamiento.

### Sobre el desarrollo y la organización

**14. ¿Por qué diseñamos el juego antes de programar?**

> Porque necesitamos saber qué queremos construir. Sin un diseño inicial podemos terminar programando funcionalidades que después no encajan entre sí.<br>
> La preproducción reduce modificaciones innecesarias.

**15. ¿El diseño debe contemplar todos los detalles técnicos?**

> No. En esta fase debemos definir principalmente qué debe suceder en el videojuego. La implementación técnica se desarrollará posteriormente en Godot.<br>
> Por ejemplo, en el GDD indicaremos que la nave puede disparar, pero todavía no necesitamos decidir si utilizaremos un Timer o alguna otra solución.

**16. ¿Por qué es importante definir las condiciones de victoria y derrota?**

> Porque determinan cuándo termina la partida. También permiten programar posteriormente los estados del videojuego.<br>
> Si no sabemos cuándo se gana o se pierde, será difícil implementar correctamente el flujo de juego.

**17. ¿Qué es el flujo de juego?**

> Es la secuencia de estados y situaciones por las que pasa el jugador.

> [!TIP] Ejemplo:
> Menú → Partida → Pausa → Partida → Victoria.

> El flujo permite organizar las pantallas y las transiciones.

**18. ¿Qué es una curva de dificultad?**

> Es la representación de cómo evoluciona el desafío a lo largo de la partida. Normalmente comienza con situaciones sencillas y va introduciendo nuevos retos.

**19. ¿Es necesario diseñar todos los niveles antes de programar?**

> No. Para este curso basta con definir las fases principales, los tipos de enemigos y la progresión. Los detalles podrán ajustarse durante el desarrollo.

**20. ¿Qué pasa si una mecánica resulta demasiado complicada de programar?**

> Podemos simplificarla o sustituirla. El diseño debe tener en cuenta el tiempo disponible y el nivel técnico de los participantes. Es importante mantener el objetivo principal del juego sin comprometer su finalización.

### Sobre la aplicación educativa

**21. ¿Se puede utilizar este método con alumnos de Secundaria?**

> Sí. El GDD puede adaptarse a diferentes edades y niveles.<br>
> Para alumnos principiantes podemos utilizar una ficha simplificada con título, objetivo, protagonista, controles y reglas.

**22. ¿Qué competencias se trabajan al diseñar un videojuego?**

> Entre otras: <br>
> * Pensamiento computacional.
> * Resolución de problemas.
> * Creatividad.
> * Planificación.
> * Comunicación.
> * Trabajo en equipo.
> * Diseño y evaluación de productos digitales.

**23. ¿Podemos utilizar proyectos de videojuegos como actividad interdisciplinar?**

> Sí. Por ejemplo:
> * Tecnología: desarrollo y programación.
> * Educación Plástica: diseño visual.
> * Lengua: narrativa y diálogos.
> * Matemáticas: coordenadas, velocidades y puntuaciones.
> * Música: composición y efectos sonoros.

**24. ¿Es mejor trabajar individualmente o en grupos?**

> Depende de los objetivos.<br>
> * El trabajo individual permite que cada alumno experimente todas las fases del desarrollo.<br>
> * El trabajo en grupo permite repartir responsabilidades y trabajar metodologías de proyectos.<br>