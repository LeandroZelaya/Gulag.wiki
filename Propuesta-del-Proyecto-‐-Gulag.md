# Propuesta del Proyecto - Gulag

**Integrante:** Leandro Zelaya

## 1. Introducción

Gulag será un videojuego de acción y combate 1 vs 1 en 2D con perspectiva top-down, inspirado en el estilo de control y la velocidad de Hotline Miami. Dos jugadores conectados en red se enfrentarán en arenas cerradas ambientadas en instalaciones soviéticas deterioradas, comenzando cada ronda desarmados y disputando armas que aparecerán progresivamente en el escenario. La propuesta estará centrada en combates rápidos, apuntado libre con mouse, uso táctico del mapa y sincronización en tiempo real entre dos computadoras.

### 1.1 Objetivo

El objetivo del trabajo es desarrollar un videojuego en red de acción y combate 1 vs 1 para PC, inspirado en el estilo y las mecánicas del juego *Hotline Miami*. Este videojuego será programado en Java, versión 21 LTS, e integrará el framework LibGDX en su versión 1.14.2. El proyecto utilizará una arquitectura cliente-servidor, donde un servidor explícito coordinará el estado de la partida y dos clientes se conectarán para jugar en tiempo real.

El propósito del proyecto es adquirir habilidades de investigación y aprendizaje autónomo, explorando el uso de LibGDX e incorporando conceptos de programación en red mediante sockets para lograr comunicación en tiempo real entre dos jugadores.

<img width="1920" height="720" alt="02-referencia-hotline-miami" src="https://github.com/user-attachments/assets/89dbbd53-6066-466b-bf04-6ec9f6b9777c" />
*Referencia externa extraída del videojuego Hotline Miami. Utilizada como inspiración visual y de cámara para la perspectiva cenital del proyecto.*

[Resumen del juego Hotline Miami](https://www.youtube.com/watch?v=sOkbTx8tBfs)


## 1.2 Alcance

### 1.2.1 Alcance mínimo

El alcance mínimo del proyecto comprende:

- **Menú principal:** opciones para iniciar partida como servidor o conectarse como cliente, y salir del juego.
- **Arena de combate:** un único escenario cerrado ambientado en un gulag soviético.
- **Sistema de movimiento y apuntado:** desplazamiento con teclado y apuntado libre con mouse.
- **Sistema de combate básico:** ambos jugadores comienzan desarmados con ataque básico de puños; las armas aparecen con el tiempo.
- **Sistema de vida:** barra de vida visible que disminuye con impactos; a cero, el jugador es eliminado.
- **Detección de colisiones:** entre personajes, ataques, proyectiles y límites del escenario.
- **Sistema de rondas:** máximo cinco rondas; gana quien alcance tres.
- **Conexión en red básica:** comunicación entre dos instancias mediante sockets.
- **Pantalla de resultado:** indica el ganador, con opción de volver al menú.

### 1.2.2 Alcance deseable

Contempla todo lo del alcance mínimo, más:

- **Múltiples escenarios:** dos mapas adicionales (casa abandonada, complejo industrial).
- **Selección de mapa** previa a la partida.
- **Múltiples personajes seleccionables** con estadísticas propias.
- **Mayor variedad de armas.**
- **Efectos visuales y sonoros:** animaciones, partículas, música y sonido.
- **Pantallas de victoria y derrota** diferenciadas.
- **Ronda de desempate** en caso de empate 2-2 con muerte simultánea en la quinta ronda.
- **Estabilidad de red mejorada:** interpolación de posiciones y manejo de latencia.

El proyecto **no incluirá** en ninguno de los dos alcances: modo historia, modo un jugador, IA como oponente, servidores dedicados en línea, ni soporte para más de dos jugadores simultáneos.

## 2. Tácticas de trabajo

El proyecto será desarrollado de forma individual. Se utilizará Git y GitHub para el control de versiones, y GitHub Projects o Trello para organizar tareas por etapas.

- **Etapa 1:** Crear el proyecto base en Java con LibGDX y verificar que compila y ejecuta.
- **Etapa 2:** Implementar un mapa de prueba con Tiled Map Editor e integrarlo con LibGDX.
- **Etapa 3:** Implementar movimiento del personaje con teclado y rotación libre hacia el mouse.
- **Etapa 4:** Implementar el ataque básico de puños con hitbox y cooldown.
- **Etapa 5:** Implementar la aparición progresiva de armas en el escenario.
- **Etapa 6:** Implementar disparos, proyectiles y armas cuerpo a cuerpo con usos limitados.
- **Etapa 7:** Implementar sistema de vida, sistema de rondas y condición de ganador en modo local.
- **Etapa 8:** Crear el servidor básico capaz de aceptar conexiones de dos clientes.
- **Etapa 9:** Conectar dos instancias del juego al servidor y verificar comunicación básica.
- **Etapa 10:** Sincronizar posición y rotación de ambos personajes en tiempo real.
- **Etapa 11:** Sincronizar disparos, impactos, vida restante y aparición de armas vía servidor.
- **Etapa 12:** Implementar fin de ronda, desempate y fin de partida en modo red.
- **Etapa 13:** Pruebas de funcionamiento en red local (LAN) con dos computadoras.
- **Etapa 14:** Pulido visual, integración de sonido y corrección de errores.
- **Etapa 15:** Incorporar contenido del alcance deseable si el tiempo lo permite.

## 3. Temas a investigar

**Bibliotecas y frameworks:**
- LibGDX: arquitectura general, ciclo de vida (`ApplicationListener`), sistema de pantallas (`Screen`), `SpriteBatch`, `TextureRegion`, `Gdx.input`, `AssetManager`.

**Herramientas de desarrollo y despliegue:**
- Tiled: diseño de tilemaps, capas de colisión, integración con `TmxMapLoader` y `TiledMap`.
- GitHub / Git y Gradle como sistema de construcción.

**Assets:**
- Gráficos y sprites: itch.io, OpenGameArt, Kenney.nl; organización en sprite sheets.
- Animaciones: clase `Animation` de LibGDX.

**Música y efectos sonoros:**
- Bancos de sonido acordes a la ambientación soviética.
- Integración con las clases `Sound` y `Music` de LibGDX.

**Programación en red:**
- Sockets en Java: TCP (`Socket`/`ServerSocket`) vs UDP (`DatagramSocket`/`DatagramPacket`), uso de threads.
- Arquitectura cliente-servidor.
- Serialización de datos (`ObjectOutputStream`/`ObjectInputStream` o paquetes manuales).
- Sincronización avanzada: apuntado, rotación, disparos, proyectiles, validación de impactos, desconexiones, pruebas locales y en LAN.

**Gestión del proyecto:**
- Control de versiones con Git: ramas, resolución de conflictos, GitHub como repositorio remoto.

## 4. Descripción de la propuesta

### Concepto y trama del juego

*Gulag* es un videojuego de acción y combate 2D con vista cenital (top-down) para dos jugadores conectados en red. Es puramente arcade: sin historia, cinemáticas ni diálogos. La experiencia se centra exclusivamente en el combate directo entre dos jugadores. La ambientación está inspirada en los campos de trabajo forzado soviéticos (gulags): instalaciones carcelarias en ruinas, edificios abandonados de la era soviética y complejos industriales deteriorados. La estética cruda y oscura, junto con un ritmo de combate veloz, toma como referencia principal el estilo visual y de gameplay de *Hotline Miami*, adaptado a un formato competitivo 1 vs 1 entre jugadores humanos en red.

<img width="1920" height="720" alt="03-boceto-pantalla-inicio" src="https://github.com/user-attachments/assets/d7ddb464-11ed-43e4-9d38-6e69e9414f26" />

*Boceto generado con IA. Placeholder visual, no es un recurso final. Representa la ambientación buscada para la pantalla de inicio.*

### Mecánicas de juego

**Movimiento y apuntado:** el personaje se mueve con teclado (W, A, S, D) y apunta libremente con el mouse; la orientación del sprite sigue la dirección del cursor.

**Sistema de combate:** ambos jugadores comienzan desarmados con ataque básico de puños. Con el tiempo, distintas armas aparecen en posiciones predefinidas del escenario. 

Las armas se dividen en dos categorías: de fuego (distancia, munición limitada) y cuerpo a cuerpo (mayor daño, mayor riesgo, usos limitados). Solo se puede tener una arma equipada a la vez.

**Ataque básico:** alcance muy corto, daño bajo, cooldown reducido; disponible siempre como recurso de emergencia.

**Aparición progresiva de armas:** siguen una secuencia de tiempo predefinida, distribuidas simétricamente en el mapa.

**Sistema de vida:** cada jugador inicia la ronda con vida completa; no se regenera durante la ronda, solo al inicio de la siguiente.

**Sistema de rondas:** máximo cinco rondas; gana el primero en ganar tres. Al finalizar cada ronda se reinician posiciones, vida y armas.

### Reglas y objetivos

**Objetivo principal:** derrotar al oponente reduciendo su vida a cero; ganar tres rondas gana la partida.

**Reglas generales:**
- Ambos jugadores inician cada ronda con igual vida, armas y posiciones simétricas.
- Paredes y obstáculos bloquean movimiento y proyectiles.
- Muerte simultánea en el mismo frame anula la ronda (se repite sin sumar puntos).
- Empate 2-2 con muerte simultánea en la quinta ronda → ronda de desempate adicional.
- Desconexión de un jugador → el jugador conectado es declarado ganador automáticamente.
- Sin límite de tiempo por ronda.

### Diseño de niveles y mapas

Diseñados con Tiled Map Editor, exportados en `.tmx`. En la versión mínima solo existe un mapa: **La Celda**, sin pantalla de selección. Capas: suelo, obstáculos, objetos (spawn points) y colisiones.

- **Mapa 1 — La Celda (alcance mínimo):** bloque de celdas de un gulag ruso; pasillos estrechos y celdas laterales como cobertura; diseño simétrico.
- **Mapa 2 — La Casa Abandonada (alcance deseable):** vivienda soviética en ruinas; habitaciones asimétricas conectadas por pasillos.
- **Mapa 3 — El Complejo Industrial (alcance deseable):** fábrica/instalación industrial soviética; espacios amplios que favorecen el arma de fuego.

<img width="1920" height="720" alt="04-boceto-mapa-la-celda" src="https://github.com/user-attachments/assets/53431341-2323-44cc-aea8-82454eff9ebd" />

*Boceto generado con IA. Placeholder visual, no es un recurso final. Representa el diseño conceptual del único mapa disponible en el alcance mínimo (La Celda).*

### Personajes y elementos del juego

**Personajes (alcance mínimo):** ambos jugadores controlan personajes idénticos, diferenciados solo por color de indumentaria. Estados visuales: Idle, Walk, Punch, Melee Attack, Shoot, Hit, Death. Animaciones simples/provisorias en esta etapa.

**Personajes (alcance deseable):** múltiples personajes seleccionables con vida base, velocidad, daño y habilidad especial propios; selección previa a la partida.

<img width="1920" height="720" alt="05-boceto-sprite-personajes" src="https://github.com/user-attachments/assets/9c5e5844-6dac-446c-b3d5-63c26d1ed976" />

*Referencia generada con IA. Placeholder visual, no es un recurso final. Representa el estilo de sprite buscado para los personajes.*

**Armas:** elemento central de la dinámica; ninguna equipada al inicio de ronda; categorías de fuego y cuerpo a cuerpo, con retorno automático a puños al agotarse.

**Elementos del escenario:** paredes exteriores delimitan el área; obstáculos interiores (columnas, escombros) sirven de cobertura; posiciones de aparición de armas marcadas visualmente antes de aparecer.

**Sprites y recursos gráficos:** obtenidos de itch.io, OpenGameArt y Kenney.nl, más sprites propios diseñados con Aseprite o GIMP.

**HUD:**
- Barra de vida del Jugador 1 (esquina superior izquierda).
- Barra de vida del Jugador 2 (esquina superior derecha).
- Marcador de rondas (parte superior central).
- Icono del arma equipada por cada jugador.
- Indicador de munición restante (arma de fuego).

<img width="1920" height="720" alt="06-boceto-hud" src="https://github.com/user-attachments/assets/fb724e37-7c16-4171-aa96-d72c3b4c5f77" />

*Boceto generado con IA. Placeholder visual, no es un recurso final. Representa el diseño conceptual de la interfaz en pantalla.*

<img width="1920" height="720" alt="07-boceto-pantalla-final" src="https://github.com/user-attachments/assets/3acba20d-ede0-4225-b26c-be7e06e5b2fe" />

*Boceto generado con IA. Placeholder visual, no es un recurso final. Representa el diseño conceptual de la pantalla al finalizar la partida.*

## 5. Multijugador

**Descripción general:** el modo multijugador es el núcleo del proyecto; no existe modo un jugador. Ambos jugadores ven el mismo estado del juego en todo momento.

**Modo de juego:** competitivo 1 vs 1, en rondas; gana quien llegue primero a tres rondas ganadas.

**Arquitectura cliente-servidor:** servidor explícito que coordina el estado global; los clientes envían acciones y representan el estado recibido, sin tomar decisiones sobre el resultado.

**Servidor autoritativo:** valida impactos, daño, vida restante, fin de ronda, muerte simultánea, desempate y ganador final.

**Conexión y emparejamiento:** un equipo ejecuta el servidor; se muestra su IP en pantalla; el otro jugador se conecta como cliente ingresando esa IP. Funciona en red local (LAN); la conexión por Internet queda como alcance deseable.

**Protocolo de comunicación:**

*Por UDP (alta frecuencia, toleran pérdida):* posición X/Y, rotación, dirección de apuntado, movimiento activo, disparos, posición de proyectiles.

*Por TCP (críticos, no pueden perderse):* conexión inicial, inicio de partida/ronda, impactos y daño validado, vida restante, fin de ronda/partida, desconexión, selección de mapa o personaje (alcance deseable).

**Visualización en pantalla:** cámara fija sobre toda la arena; el personaje propio se identifica con un indicador visual.

**Manejo de desconexión:** el servidor detecta la pérdida de conexión y declara ganador automático al jugador restante.

## 6. Aportes

- **Adaptación del esquema de control al multijugador en red:** sincronización en tiempo real de posición y orientación del cursor entre instancias, mecánica poco común en juegos 1 vs 1 en red hechos en Java/LibGDX.
- **Sistema de aparición progresiva de armas:** genera una dinámica de escalada de tensión dentro de cada ronda.
- **Ambientación en gulags soviéticos:** identidad visual propia y diferenciada dentro del género.
- **Selección de mapa previa a la partida** (alcance deseable): agrega una capa de estrategia previa al combate.
- **Arquitectura extensible y escalable:** diseño modular que permite incorporar personajes, mapas y modos adicionales sin reestructurar el sistema base.

## 7. Aprobación

**Firma:**

**Aclaración:** Leandro Zelaya

**Fecha:**
