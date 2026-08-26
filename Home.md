# Propuesta del Proyecto - ManBot Survivor 🤖🎮

* **Materia:** Laboratorio y Programación
* **Curso:** 6to año
* **Fecha de Presentación:** 29/06/2026

### 👥 Integrantes del Grupo
* **Sebastian Iuliano**
* **Thomas Nielsen**
* **Fernando Troncoso**

---

## 📌 Tabla de Contenidos
1. [1. Introducción](#1-introducción)
   * [1.1. Objetivo](#11-objetivo)
   * [1.2. Alcance](#12-alcance)
     * [1.2.1. Alcance mínimo](#121-alcance-mínimo)
     * [1.2.2. Alcance deseable](#122-alcance-deseable)
2. [2. Temas a Investigar](#2-temas-a-investigar)
   * [2.1. Tácticas de trabajo](#21-tácticas-de-trabajo)
   * [2.2. Gráficos o bocetos ilustrativos](#22-gráficos-o-bocetos-ilustrativos)
3. [3. Descripción de la Propuesta](#3-descripción-de-la-propuesta)
4. [4. Modalidad en Red](#4-modalidad-en-red)
5. [5. Multijugador](#5-multijugador)
6. [6. Aportes](#6-aportes)
7. [7. Aprobación](#7-aprobación)

---

# 1. INTRODUCCIÓN

**ManBot Survivor** es un videojuego roguelite de supervivencia en 2D con vista cenital (top-down). En él, el jugador controla un robot dentro de una fábrica o instalación robótica y deberá sobrevivir a oleadas de enemigos mecánicos. A medida que se eliminan enemigos, se obtiene experiencia (XP), se sube de nivel y se eligen mejoras aleatorias de armas o habilidades pasivas. 

El juego toma inspiración del videojuego *Vampire Survivors*, pero presenta una temática robótico-industrial propia. Además, contará con una modalidad multijugador en red que permite a dos jugadores cooperar dentro de una misma partida. El personaje ataca de manera automática a los enemigos más cercanos; el jugador únicamente controla el movimiento. Al eliminar enemigos, se obtienen chips de energía (XP) compartidos: cuando cualquiera de los dos jugadores recoge un chip, la experiencia se suma al nivel de ambos simultáneamente. La variedad de armas y enemigos, sumada a la naturaleza aleatoria de las mejoras ofrecidas, otorga una experiencia diferente en cada partida.

### 1.1 Objetivo
El objetivo del trabajo es desarrollar un videojuego roguelite de supervivencia en 2D para PC, denominado “ManBot Survivor”, programado en Java 21 con la integración del framework LibGDX versión 1.14.2. 

* **Desde el punto de vista técnico:** El proyecto busca aplicar e integrar los contenidos de Programación sobre Redes mediante una arquitectura cliente-servidor que permita sincronizar a dos jugadores dentro de una misma partida en red local LAN.
* **Desde el punto de vista académico:** El proyecto tiene como propósito desarrollar habilidades de programación orientada a objetos, diseño de videojuegos, trabajo colaborativo con control de versiones (GitHub) y resolución de problemas de concurrencia y sincronización en red.

Este videojuego proporcionará una plataforma de entretenimiento interactivo entre jugadores con una temática original científico-robótica. Entre las virtudes del proyecto, destaca la integración de elementos gráficos atractivos en estilo pixel art, una jugabilidad intuitiva, la implementación de un sistema de escalado de dificultad progresivo y un modo cooperativo en red local.

> **Referencia de Inspiración:** [Ver resumen de Vampire Survivors en YouTube](https://www.youtube.com/watch?v=j10g3qvSSYY)

---!

## 1.2 Alcance
El alcance del proyecto “ManBot Survivor” se basa en desarrollarlo utilizando el lenguaje y los softwares mencionados previamente, incluyendo tanto la versión de un jugador como la de multijugador (en red).


### 1.2.1 Alcance mínimo
En caso de no llegar al alcance deseable, se tendrán como requerimientos mínimos las siguientes funcionalidades, con el fin de lograr una experiencia completa con menos contenido:

* **Personaje:** Un único personaje jugable: ManBot.
* **Mapa:** Un único mapa de juego estático.
* **Armas:** Dos tipos de armas automáticas (Láser simple y Granada de área), cada una con al menos dos niveles de mejora.
* **Enemigos:** Tres tipos de enemigos (Drone básico, Robot tanque y Nano-bot en enjambre).
* **Progreso:** Sistema de subida de nivel con selección de al menos tres mejoras posibles.
* **Dificultad:** Escalado de dificultad cada 5 minutos.
* **Fin de partida:** Pantalla de fin de partida con tiempo sobrevivido y cantidad de enemigos eliminados, con opción de volver al menú principal.
* **Condición de Victoria:** La partida se considerará completada si el jugador sobrevive durante 15 minutos. Al finalizar ese tiempo, aparecerá un jefe mecánico simplificado; si el jugador lo derrota, la partida se considera ganada y se mostrará una pantalla de victoria.
* **Multijugador básico:** Dos jugadores podrán conectarse a través de una red local LAN, compartir el mismo mapa y ver el movimiento del compañero en tiempo real, con sincronización básica de posiciones, vida, XP compartida y resultado final de la partida.

### 1.2.2 Alcance deseable
* **Personajes elegibles:** El jugador podrá elegir entre tres personajes al inicio: ManBot (equilibrado), ShieldBot (alta defensa y vida, movimiento lento) y SpeedBot (muy rápido, menor vida). Cada uno tendrá una habilidad pasiva inicial diferente.
* **Variedad de enemigos:** Cinco tipos de enemigos mecánicos con comportamiento diferenciado, cuyos atributos (daño, velocidad y vida) escalan automáticamente con el tiempo.
* **Armas expandidas:** Seis tipos de armas automáticas: Láser simple, Láser doble, Misil teledirigido, Escudo giratorio, Rayo eléctrico en cadena y Granada de área. Cada arma puede mejorarse hasta tres niveles.
* **Habilidades Pasivas:** Aumento de velocidad de movimiento, reducción de daño recibido, atracción de chips de energía y regeneración de vida.
* **Condición de Victoria Expandida:** Aparición de un jefe final completo al cabo de 30 minutos de juego. Si el jugador lo derrota, gana la partida.
* **Estadísticas finales:** Pantalla detallada con tiempo sobrevivido, enemigos eliminados, nivel alcanzado y mejoras obtenidas.

---

# 2. TEMAS A INVESTIGAR

### 🎮 Motores y Frameworks para Desarrollo de Videojuegos
* **LibGDX:** Investigación sobre sus características, instalación del entorno con Gradle, manejo del game loop, renderizado, cámaras y colisiones 2D.
* **Software Tiled:** Diseño de mapas 2D, integración en LibGDX mediante `gdx-tiled` y definición de capas de colisiones.
* **Aseprite:** Creación y animación de sprites en 2D con técnicas de pixel art, y exportación de sprite sheets.

### 🎨 Assets (Gráficos, Música y Sonido)
* **Gráficos:** Diseño propio de sprites para personajes (ManBot, ShieldBot, SpeedBot), enemigos mecánicos y el entorno industrial.
* **Música:** Selección de pistas musicales de fondo de temática científico-robótica libres de derechos de autor o creación de música original.
* **Efectos de Sonido:** Creación y edición de efectos de sonido (disparos láser, explosiones e impactos mecánicos).

### ⚙️ Sistemas de Juego
* **Sistema de Oleadas:** Algoritmos para el spawn progresivo de enemigos y escalado de atributos según el tiempo.
* **Sistema de XP:** Lógica de recolección de chips, cálculo de experiencia y la pantalla interactiva de selección de mejoras.
* **Inteligencia Artificial (IA):** Algoritmos de seguimiento (pathfinding simple) y comportamientos diferenciados (movimiento en enjambre, ataque a distancia).

### 🌐 Red y Multijugador (Sockets en Java)
* **Arquitectura:** Cliente-servidor explícito sobre una red local LAN.
* **Protocolos:** TCP para eventos críticos (conexión, subida de nivel, selección de mejoras, muerte, fin de partida) y UDP para actualizaciones rápidas (posiciones de jugadores, enemigos y proyectiles).
* **Sincronización:** Serialización de paquetes, control de concurrencia mediante hilos y manejo de desconexiones inesperadas.

---

## 2.1 Tácticas de trabajo
El equipo organizará el desarrollo del proyecto utilizando **GitHub** como control de versiones, con ramas separadas para cada funcionalidad, y una herramienta de gestión de tareas (como Trello, GitHub Projects o Notion) para hacer seguimiento del avance por etapas.

### 📅 Etapas de desarrollo planificadas:
* **Etapa 1:** Proyecto base en LibGDX, pantalla principal y mapa simple.
* **Etapa 2:** Movimiento del jugador, cámara y colisiones.
* **Etapa 3:** Enemigo básico y sistema de oleadas.
* **Etapa 4:** Armas automáticas y daño.
* **Etapa 5:** Prueba temprana de red (conexión básica de dos clientes en LAN sincronizando movimiento en mapa vacío).
* **Etapa 6:** XP, chips de energía y subida de nivel.
* **Etapa 7:** Mejoras aleatorias al subir de nivel.
* **Etapa 8:** Integración de más enemigos y armas.
* **Etapa 9:** Prueba cliente-servidor en LAN con dos jugadores completa (sincronizando entidades, proyectiles y XP).
* **Etapa 10:** Pruebas de rendimiento, balance y corrección de errores.

### 🔀 División inicial de responsabilidades:
* **Sebastián Iuliano:** Movimiento, cámara, mapa y colisiones.
* **Thomas Nielsen:** Enemigos, oleadas, IA y balance de dificultad.
* **Fernando Troncoso:** Armas, mejoras, XP y sistema multijugador.

---

## 2.2 Gráficos o bocetos ilustrativos

<img width="990" height="557" alt="va" src="https://github.com/user-attachments/assets/598410fa-786a-407e-be15-1d1d4bca1328" />

* **Figura 1:** Referencia externa visual: Vampire Survivors (Inspiración del proyecto).


<img width="700" height="400" alt="pixilart-drawing" src="https://github.com/user-attachments/assets/aacd72bc-d925-4b7c-9304-58cf0877f728" />

* **Figura 2:** Imagen ilustrativa del juego "ManBot Survivor" (Alcance mínimo).


<img width="222" height="222" alt="manbo" src="https://github.com/user-attachments/assets/83334ba6-c4bc-4808-87de-3ce4952ead1c" />

* **Figura 3:** Sprite propio - **ManBot** (Robot equilibrado, alcance mínimo).


<img width="304" height="225" alt="manbo2" src="https://github.com/user-attachments/assets/74b1ab84-b99e-4216-9ad0-6f794184f520" />

* **Figura 4:** Sprite propio - **ShieldBot** (Robot de defensa, alcance deseable).


<img width="304" height="225" alt="manbo3" src="https://github.com/user-attachments/assets/1657ec0a-75ac-4cf6-aee8-5d954b904207" />

* **Figura 5:** Sprite propio - **SpeedBot** (Robot veloz, alcance deseable).


<img width="304" height="225" alt="Enemigo 1" src="https://github.com/user-attachments/assets/01f7cd04-2d04-4702-8f68-05abe6d22368" />

* **Figura 6:** Sprite propio - **Drone básico** (Enemigo estándar, alcance mínimo).


<img width="377" height="330" alt="Enemigo 2" src="https://github.com/user-attachments/assets/f3ab899d-6b4b-4aa5-b8bf-9e422b14fd91" />

* **Figura 7:** Sprite propio - **Robot tanque** (Enemigo lento de alta vida, alcance mínimo).


<img width="377" height="330" alt="Enemigo 3" src="https://github.com/user-attachments/assets/776b0a0a-d2f4-4fc1-9ce3-05872fa87ca6" />

* **Figura 8:** Sprite propio - **Nano-bot** (Enemigo en enjambre, alcance mínimo).


<img width="377" height="416" alt="Enemigo 4" src="https://github.com/user-attachments/assets/438b0065-379f-46d8-af5b-acc676c2d0e7" />

* **Figura 9:** Sprite propio - **Turret** (Robot estático de ataque a distancia, alcance deseable).


<img width="360" height="489" alt="Enemigo 5" src="https://github.com/user-attachments/assets/12c6124d-df8f-4c7f-996e-d7c97170955d" />

* **Figura 10:** Sprite propio - **Jefe Mecánico** (Enemigo final, alcance deseable/mínimo).


---

# 3. DESCRIPCIÓN DE LA PROPUESTA

### 🔌 Concepto y trama del juego
El jugador controla a un robot llamado **ManBot** que se encuentra atrapado en una fábrica abandonada invadida por hordas de robots enemigos defectuosos. Su objetivo es sobrevivir el mayor tiempo posible destruyendo oleadas que aumentan en cantidad y dificultad con el paso de los minutos. A los 30 minutos aparece el jefe final mecánico; derrotarlo significa ganar la partida (15 minutos en el alcance mínimo con un jefe simplificado).

### 🖼️ Vista y aspecto gráfico
Videojuego 2D con vista cenital (top-down). Gráficos en estilo pixel art creados con **Aseprite**. El mapa se diseñará utilizando **Software Tiled** con una estética de fábrica o instalación robótica industrial.

### ⌨️ Controles
* **W / A / S / D:** Movimiento del robot (Arriba, Izquierda, Abajo, Derecha).
* **ESC:** Pausar el juego.
* **ENTER:** Seleccionar opciones en los menús.
* **Ataque:** Completamente automático hacia el enemigo más cercano (sin intervención del usuario).
* **Recolección:** Automática al pasar por encima de los chips de energía.
* **Selección de mejoras:** Se puede realizar tanto con el mouse como con el teclado (teclas `1`, `2`, `3`).

### ⚙️ Mecánicas del juego
* **Combate automático:** El personaje ataca solo a los enemigos dentro del rango de sus armas activas.
* **Recolección de XP:** Los enemigos derrotados sueltan chips de energía. Al juntar los necesarios, se sube de nivel.
* **Selección de mejoras:** Al subir de nivel, el tiempo se detiene y se eligen entre tres opciones aleatorias de armas o pasivas.
* **Escalado de dificultad:** Cada 5 minutos la cantidad de spawns y los atributos enemigos (vida, velocidad, daño) aumentan proporcionalmente.

### 🗺️ Diseño del mapa
Un escenario de tipo fábrica/instalación industrial robótica creado en Tiled con paredes y obstáculos que bloquean el paso, sirviendo como herramientas tácticas para contener a las hordas de enemigos. La cámara seguirá la posición del jugador mediante un scroll fluido.

### 🤖 Personajes jugables
1. **ManBot (Equilibrado):** Estadísticas balanceadas. Arma inicial: *Láser simple* (Disparo frontal automático) - **[Alcance mínimo]**.
2. **ShieldBot (Defensa):** Alta vida y resistencia, pero lento. Arma inicial: *Escudo giratorio* - **[Alcance deseable]**.
3. **SpeedBot (Veloz):** Muy rápido pero frágil. Arma inicial: *Proyectil de rebote* - **[Alcance deseable]**.

### 👾 PNJs (Enemigos)
* **Drone básico:** Enemigo estándar, baja vida y velocidad media. Persigue en línea recta - **[Alcance mínimo]**.
* **Robot tanque:** Lento pero muy resistente y con alto daño de contacto - **[Alcance mínimo]**.
* **Nano-bot (Enjambre):** Unidades pequeñas de baja vida pero muy veloces que atacan en grupo - **[Alcance mínimo]**.
* **Turret:** Enemigo estático que dispara proyectiles a distancia - **[Alcance deseable]**.
* **Jefe Mecánico:** Gran jefe que reúne todas las mecánicas anteriores: persecución, disparos a distancia y convocación de nano-bots - **[Alcance deseable/mínimo simplificado]**.

### ⚔️ Armas y mejoras
* **Láser simple:** Disparo directo al enemigo más cercano. Mejoras: daño, velocidad y disparo doble - **[Alcance mínimo]**.
* **Láser doble:** Dispara proyectiles en direcciones opuestas - **[Alcance deseable]**.
* **Misil teledirigido:** Proyectil de seguimiento inteligente lento - **[Alcance deseable]**.
* **Escudo giratorio:** Orbes protectores que orbitan al jugador - **[Alcance deseable]**.
* **Rayo eléctrico en cadena:** Impacta a un enemigo y salta a los adyacentes - **[Alcance deseable]**.
* **Granada de área:** Daño explosivo en zona con cooldown lento - **[Alcance mínimo]**.

### 🛡️ Habilidades pasivas
* **Imán de chips:** Aumenta el radio de atracción de XP.
* **Blindaje reforzado:** Reduce el daño recibido en un porcentaje.
* **Turbo motor:** Aumenta la velocidad de movimiento.
* **Nanorreparación:** Regenera vida de forma pasiva por segundo.
* **Procesador XP:** Multiplica la experiencia obtenida de los chips.

---

# 4. MODALIDAD DE RED

El modo multijugador se implementará mediante una arquitectura **cliente-servidor** dedicada. El servidor coordinará la lógica de la partida y controlará los estados principales del juego en red local LAN.

### 🔄 Información sincronizada en tiempo real:
* Posición (X/Y) y dirección de movimiento de ambos jugadores.
* Vida compartida del equipo (barra de vida única).
* XP compartida y nivel unificado.
* Mejoras seleccionadas por cada uno.
* Posición, vida y estado de los enemigos y proyectiles.
* Eventos del mapa: inicio de oleadas, spawn de chips de energía y aparición del jefe final.

### 🆙 Subida de nivel en multijugador:
La XP se comparte equitativamente: al agarrar un chip, se añade al pozo común. Al subir de nivel, **el juego se pausa para ambos jugadores simultáneamente**. Cada cliente elegirá de forma independiente su propia mejora entre 3 tarjetas aleatorias de su propia pantalla. Las mejoras seleccionadas aplican únicamente al jugador que las eligió.

---

# 5. MULTIJUGADOR

* **Cooperación Activa:** Los jugadores combinan sus "builds" de armas y habilidades para hacer frente a las oleadas, incentivando la división de roles tácticos.
* **Inicio de Partida:** El servidor se abre primero; luego, ambos clientes se conectan al host en la red LAN para dar comienzo a la partida conjunta.
* **Vida Compartida:** Si un jugador muere, el otro también lo hace, ya que comparten la misma barra de salud. La partida termina en derrota conjunta o victoria si vencen al jefe final.
* **Desconexión tolerante:** Si un jugador se desconecta de forma inesperada, el servidor lo detecta y el jugador restante puede continuar la sesión en modo solitario.

---

# 6. APORTES

### 🎮 Jugabilidad
* **Temática Robótica Original:** Se diferencia de la estética gótica tradicional del género mediante una ambientación industrial e innovadora.
* **Enemigos dinámicos:** La presencia de enemigos de movimiento de enjambre (Nano-bots) y enemigos de rango fijo (Turrets) obliga al jugador a variar constantemente su posicionamiento en el mapa.
* **Cooperativo Sincronizado:** Añade estrategia compartida a un género que suele ser estrictamente monojugador.

### 🎓 Valor educativo y técnico
* **Uso de Frameworks Profesionales:** Aplicación práctica de LibGDX (manejo del game loop, renderizado, cámaras y colisiones complejas).
* **Gráficos e Identidad de Autor:** Creación de todo el apartado visual desde cero con Aseprite.
* **Programación de Red Avanzada:** Implementación de arquitecturas cliente-servidor concurrentes con sincronización híbrida TCP/UDP en Java.
* **Gestión de Proyectos Real:** Aplicación del flujo de trabajo Git y GitHub utilizando metodologías organizadas de branching y control de versiones.

---
