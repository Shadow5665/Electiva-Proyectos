# Diseño del videojuego: La última semilla

**Género:** aventura 2D de exploración, plataformas y rompecabezas  
**Público:** adolescentes y público general  
**Modo:** un jugador  
**Plataforma propuesta:** PC; adaptable a consolas  
**Duración estimada:** 3–5 horas

## 1. Contexto

> Esta sección sirve como marco para el equipo y no aparece literalmente dentro del juego.

La última semilla es una aventura de fantasía ecológica ambientada en un archipiélago donde la vegetación desapareció después de que una antigua máquina alterara el ciclo de las lluvias. La persona que juega explora islas, resuelve desafíos ambientales y ayuda a sus habitantes a recuperar pequeños ecosistemas.

El juego trata sobre la cooperación, la restauración y las consecuencias de nuestras decisiones. No busca simular ciencia climática real, enseñar agricultura profesional ni presentar la naturaleza como un recurso que se puede recuperar de inmediato. Su mundo, sus criaturas y su tecnología son ficticios.

## 2. Historia

Hace muchos años, las comunidades del archipiélago construyeron el **Regulador**, una máquina que distribuía agua entre las islas. Cuando dejó de funcionar, las lluvias se volvieron escasas y la mayoría de las plantas desapareció. Las comunidades se separaron y cada isla empezó a sobrevivir por su cuenta.

**Naira**, una aprendiz de guardiana, encuentra una semilla luminosa en el invernadero abandonado de su abuela. La semilla no puede hacer crecer un bosque por sí sola: necesita agua, suelo fértil y el cuidado de las comunidades. Con la ayuda de **Briz**, una pequeña criatura de viento, Naira viaja por las islas para reparar los canales del Regulador y reunir a sus habitantes.

En el camino descubre que el Regulador no se averió por accidente: fue detenido para impedir que una sola isla controlara toda el agua. Naira deberá decidir cómo reactivarlo de forma justa. Al final, las comunidades acuerdan mantenerlo entre todas y proteger las fuentes de agua. La semilla germina en un jardín común, símbolo de un comienzo, no de una solución instantánea.

## 3. Personajes

### Personajes principales

| Personaje | Descripción y personalidad | Diseño y modelado |
|---|---|---|
| **Naira** | Protagonista jugable. Curiosa, paciente y decidida; escucha a los habitantes antes de actuar. | Joven exploradora de silueta compacta, chaqueta amarilla, pantalones azul oscuro y mochila con herramientas. Animaciones claras para correr, saltar, trepar, regar y examinar objetos. |
| **Briz** | Compañero que acompaña a Naira y ayuda a detectar corrientes de aire y objetos ocultos. Expresivo y algo impaciente. | Criatura pequeña flotante, con forma de gota de nube, tonos celestes y una bufanda verde. Cambia de forma al señalar secretos o reaccionar a un peligro. No combate. |

### Personajes secundarios (NPC)

| Personaje | Función en la historia | Diseño y modelado |
|---|---|---|
| **Tala** | Mecánica de la isla del Faro. Enseña a reparar mecanismos sencillos y da acceso al taller. | Persona mayor, overol naranja, guantes grandes y herramientas colgadas al cinturón. |
| **Ivo** | Pescador de la isla de los Juncos. Conoce rutas seguras por los humedales y pide ayuda para limpiar un canal. | Joven de ropa impermeable azul, botas altas y sombrero de ala ancha. |
| **Muna** | Guardiana de semillas. Comparte información sobre plantas y solicita recuperar un banco de semillas. | Figura tranquila con capa violeta, bolso de tela y pequeños brotes decorativos. |
| **Eco** | Voz registrada del antiguo Regulador. Explica su funcionamiento, pero no conoce lo que ocurrió después de su activación. | Proyección holográfica sencilla, formada por líneas verdes; aparece solo en terminales antiguas. |

Los personajes se modelan en 2D con animación cuadro a cuadro o esqueletos 2D. Se priorizan siluetas legibles, expresiones visibles y animaciones breves que comuniquen emociones sin depender de diálogos extensos.

## 4. Ambiente

El archipiélago contiene cuatro zonas principales. Cada una tiene una paleta, música y desafío propios:

1. **Jardín del Refugio:** zona inicial con el invernadero de la abuela, controles básicos y un pequeño jardín.
2. **Isla del Faro:** acantilados, molinos detenidos y el taller de Tala. Se aprende a mover plataformas y activar mecanismos con el viento.
3. **Humedales de Juncos:** canales secos, puentes naturales y pequeñas criaturas. Se aprende a dirigir el agua sin inundar los nidos.
4. **Cráter Verde:** antigua instalación del Regulador, con salas mecánicas, plataformas móviles y la decisión final sobre la distribución del agua.

El cambio ambiental es gradual: aparecen brotes, insectos y sonidos de agua cuando se completan objetivos locales. No se transforma toda una zona por una sola acción.

## 5. Board (bocetos previos)

Los siguientes bocetos son esquemas de distribución, no ilustraciones finales. `P` indica la posición inicial de Naira, `N` un NPC, `D` una puerta o salida, `*` un objeto importante y `~` agua.

### Boceto A: Jardín del Refugio

```text
+------------------------------------------------+
| Invernadero       * Semilla        Salida      |
|  [macetas]       P ---> --->          D        |
|                         N                      |
|____________________ plataforma _______________|
```

**Descripción:** área segura para aprender a moverse, saltar, examinar y plantar. El NPC presenta el objetivo principal y la salida se abre tras encontrar la semilla.

### Boceto B: Humedales de Juncos

```text
+------------------------------------------------+
| N       puente        nido       D             |
|     ____       ____       ____                 |
| P  |    | ~~~ |compuerta| ~~~ | --->           |
|____|____|_____|_________|_____|________________|
```

**Descripción:** el jugador cambia la posición de una compuerta para llenar el canal sin cubrir el nido. Hay una ruta opcional con una mejora escondida.

### Boceto C: Cámara del Regulador

```text
+------------------------------------------------+
|             Panel central                     |
|       [agua] [energía] [distribución]          |
| P ---> plataformas móviles ---> *              |
|             N              salida D            |
+------------------------------------------------+
```

**Descripción:** sala final que combina saltos, lectura de pistas y una elección de distribución del agua. Las plataformas conectan el panel con las tres rutas de salida.

## 6. Mecánicas

### Jugabilidad principal

El ciclo de juego consiste en explorar una zona, conversar con sus habitantes, encontrar recursos o pistas, resolver un rompecabezas y restaurar una parte pequeña del entorno. Las tareas principales están señaladas en el diario; los secretos son opcionales.

### Acciones del jugador

- **Moverse y saltar:** desplazamiento lateral y saltos entre plataformas.
- **Examinar:** observar objetos y recibir pistas breves; no hay respuestas automáticas para los rompecabezas.
- **Usar herramientas:** activar palancas, reparar mecanismos simples y mover compuertas.
- **Sembrar:** plantar en espacios preparados después de resolver el desafío local.
- **Ayudar a Briz:** revelar corrientes de aire, activar molinos pequeños o señalar elementos ocultos.
- **Conversar:** hablar con NPC para obtener contexto, encargos y pistas. El diálogo no tiene opciones que bloqueen el avance.

No hay combate ni límite de tiempo. Si Naira cae o falla un salto, reaparece en el último punto de control sin perder objetos importantes.

### Niveles, tareas y subtareas

| Nivel | Tarea principal | Subtareas y desafío |
|---|---|---|
| **1. Un brote en casa** | Encontrar la semilla y salir del invernadero. | Aprender a moverse, examinar tres pistas y plantar el primer brote. |
| **2. El Faro sin viento** | Ayudar a Tala a poner en marcha el molino. | Encontrar una rueda dentada, mover dos plataformas y activar el molino con Briz. |
| **3. Agua para los Juncos** | Llevar agua al canal comunitario. | Hablar con Ivo, desatascar una compuerta y probar una ruta que evite el nido. |
| **4. El banco de semillas** | Recuperar semillas guardadas en una estación abandonada. | Resolver un rompecabezas de luces, abrir una cámara y devolver las semillas a Muna. |
| **5. El Regulador** | Reactivar el sistema con un acuerdo de distribución. | Encontrar tres módulos, superar la cámara de plataformas y elegir cómo repartir el agua entre las islas. |

Las decisiones cambian qué isla recibe primero el agua y algunas líneas de diálogo del epílogo, pero no impiden terminar la historia. El cierre muestra las consecuencias de la elección y deja claro que el cuidado del archipiélago continúa.

## 7. Recursos

### Arte y animación

- Fondos 2D en capas para crear profundidad.
- Personajes y criaturas con animaciones de reposo, movimiento, salto e interacción.
- Efectos visuales para lluvia, brotes, agua, viento y mecanismos.
- Interfaz con diario de tareas, mapa sencillo, inventario de objetos clave y subtítulos.

### Música

- **Jardín:** melodía cálida de piano y cuerdas suaves.
- **Faro:** ritmo ligero con percusión de madera y silbidos de viento.
- **Humedales:** música pausada con sonidos acuáticos y notas largas.
- **Regulador:** tema mecánico que incorpora instrumentos orgánicos al restaurar la máquina.
- Las melodías cambian gradualmente al completar objetivos, evitando cortes bruscos.

### Sonido

- Pasos distintos para tierra, madera y metal.
- Saltos, aterrizajes e interacciones con volumen moderado.
- Agua que corre, molinos, compuertas y mecanismos con señales auditivas claras.
- Sonidos de confirmación para pistas, tareas completadas y puntos de control.
- Controles de volumen separados para música, efectos y ambiente.

### Accesibilidad y presentación

- Subtítulos configurables y diálogos que se pueden volver a leer.
- Indicadores visuales además de señales de audio para elementos importantes.
- Controles reasignables, opción de reducir el movimiento de cámara y alto contraste para objetos interactivos.
- Guardado automático al entrar en una zona o activar un punto de control.
