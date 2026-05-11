# GDD — Game Design Document
# RUNTIME
### Videojuego educativo en Realidad Virtual

> **Estado del documento:** Borrador inicial — v0.1  
> **Proyecto:** Semillero de Investigación "Tecnologías Inmersivas y Sociedad"  
> **Institución:** Fundación Universitaria Konrad Lorenz  
> **Autor:** Juan Camilo Prieto Mestizo  
> **Director:** Jorge Luis Bacca Acosta  
> **Fecha:** Mayo 2026  

---

## Tabla de contenido

1. [Concepto del juego](#1-concepto-del-juego)
2. [Narrativa y ambientación](#2-narrativa-y-ambientación)
3. [Personajes](#3-personajes)
4. [Mecánicas de juego](#4-mecánicas-de-juego)
5. [Estructuras de datos implementadas](#5-estructuras-de-datos-implementadas)
6. [Diseño de niveles](#6-diseño-de-niveles)
7. [Interfaz de usuario (UI/UX en VR)](#7-interfaz-de-usuario-uiux-en-vr)
8. [Diseño de audio](#8-diseño-de-audio)
9. [Estética visual](#9-estética-visual)
10. [Progresión y retroalimentación](#10-progresión-y-retroalimentación)
11. [Plataforma y tecnología](#11-plataforma-y-tecnología)
12. [Objetivos pedagógicos](#12-objetivos-pedagógicos)
13. [Pendientes por definir](#13-pendientes-por-definir)

---

## 1. Concepto del juego

| Campo | Descripción |
|---|---|
| **Nombre provisional** | RUNTIME |
| **Género** | Aventura narrativa / Puzzle educativo |
| **Plataforma** | Meta Quest 2 / 3 (Realidad Virtual) |
| **Motor** | Unity 2022.3 LTS |
| **Público objetivo** | Estudiantes de primeros semestres de Ingeniería de Sistemas |
| **Tema educativo** | Estructuras de datos: Arrays, Pilas (Stack), Colas (Queue) |
| **Duración estimada** | Por definir |

### Premisa

RUNTIME es un videojuego educativo en Realidad Virtual ambientado en una nave militar espacial del futuro. El jugador asume el rol de un **cadete** que se enfrenta a una crisis inesperada a bordo: los sistemas de la nave han sufrido una falla crítica y los demás miembros de la tripulación están ocupados conteniendo otros problemas. Solo el jugador puede resolver la situación.

Guiado por la voz de un **supervisor** a través del intercomunicador, el cadete debe reparar los sistemas dañados resolviendo acertijos interactivos basados en **estructuras de datos**. Cada acertijo representa un sistema real de la nave (almacenamiento de carga, gestión de suministros, comunicaciones) que funciona internamente como una estructura de datos.

### Propuesta de valor educativa

El juego transforma conceptos abstractos de programación en **objetos físicos manipulables en VR**. En lugar de leer sobre cómo funciona un Array, el jugador lo construye con sus manos. En lugar de memorizar las reglas de una Pila, las descubre resolviendo un problema real dentro de la narrativa.

---

## 2. Narrativa y ambientación

### Contexto

La historia ocurre a bordo de una nave militar espacial perteneciente a una organización del orden y la exploración. El tono es **futurista y serio**, pero no oscuro ni violento — la nave es una instalación funcional y ordenada, con estética de tecnología avanzada limpia y futurista.

El jugador acaba de ingresar a la organización como cadete. No tiene experiencia en campo, pero tiene potencial — y hoy, sin haberlo buscado, se convierte en la única persona disponible para evitar que la nave colapse.

### Incidente desencadenante

Una falla en los sistemas centrales de la nave provoca que múltiples subsistemas queden desorganizados o corruptos. Los sistemas afectados son, en términos narrativos, los mismos que en términos técnicos representan estructuras de datos:

- El **sistema de almacenamiento de carga** (Array)
- El **sistema de gestión de suministros médicos** (Stack / Pila)
- El **sistema de comunicaciones y turnos de tripulación** (Queue / Cola)
- *(Otras estructuras por definir)*

### Tono narrativo

- **Serio pero accesible:** hay urgencia real, pero nunca pánico paralizante.
- **Sin violencia ni gore:** la amenaza es técnica, no física.
- **El supervisor humaniza la experiencia:** su humor sarcástico y cercano baja la tensión y mantiene al jugador motivado.
- **El jugador es el héroe silencioso:** no habla, pero sus acciones y expresiones comunican todo.

### Ejemplo de diálogo (referencia de tono)

> **Supervisor:** "Oye, ¿crees que puedas hacerlo?"  
> *[Silencio del jugador]*  
> **Supervisor:** "Por tu expresión me dices que sí puedes. Bien. Eso me gusta."

> **Supervisor** *(explicando una Cola)*: "Es fácil, imagina que vas al banco. No te van a atender de primero... bueno, a no ser de que  estés reclamando tu pensión. Tú entiendes. Sin presiones. [Risa nerviosa]."

---

## 3. Personajes

### El Cadete (jugador)

| Atributo | Descripción |
|---|---|
| **Identidad** | Sin nombre ni género definidos — el jugador es el personaje |
| **Rango** | Cadete recién incorporado |
| **Voz** | Sin voz — protagonista silencioso |
| **Personalidad** | Definida por el jugador; el guión la sugiere sin imponerla |
| **Motivación** | Completar la misión, demostrar su valía |

El guión nunca fuerza una reacción emocional explícita al cadete. En cambio, el supervisor **lee** las acciones y el lenguaje corporal del jugador y responde a ellas, creando la ilusión de una personalidad emergente.

### El Supervisor

| Atributo | Descripción |
|---|---|
| **Identidad** | Por definir (nombre, género) |
| **Medio** | Voz en intercomunicador — nunca aparece físicamente |
| **Voz** | Actor/actriz real (por confirmar) |
| **Personalidad** | Firme y seguro en su autoridad, pero carismático y con humor sarcástico |
| **Rol pedagógico** | Introduce cada estructura de datos con una analogía del mundo real antes de que el jugador enfrente el acertijo |
| **Motivación** | Sacar la nave adelante — confía en el cadete aunque sea nuevo |

>  **Pendiente:** Definir nombre, género y conseguir actor/actriz de voz.

---

## 4. Mecánicas de juego

### Mecánica central: manipulación física de estructuras de datos

El jugador interactúa con las estructuras de datos mediante **objetos físicos tridimensionales** en el espacio VR. Usa los controles de Meta Quest para **agarrar, mover y colocar** objetos, replicando la lógica de cada estructura.

### Principios de diseño de mecánicas

1. **La física primero:** cada acción tiene una correspondencia física intuitiva antes de tener una explicación técnica.
2. **Error como aprendizaje:** el juego permite equivocarse sin penalización severa. El supervisor comenta los errores con humor.
3. **Progresión de complejidad:** cada nivel introduce una estructura nueva o una operación adicional sobre la misma estructura.
4. **Retroalimentación inmediata:** el entorno reacciona visualmente cuando el jugador coloca algo correcto o incorrecto.

### Interacción base (Meta Quest)

| Acción | Control |
|---|---|
| Agarrar objeto | Trigger / botón de agarre |
| Soltar objeto | Soltar trigger |
| Desplazarse | Por definir (teleportación u otro método) |
| Interactuar con paneles | Apuntar y confirmar o toque directo |

>  **Pendiente:** Definir sistema de locomoción (teleportación recomendada para evitar mareo).

---

## 5. Estructuras de datos implementadas

### 5.1 Array

**Concepto educativo:** Un Array es una colección de elementos organizados en posiciones fijas y numeradas (índices). Cada posición solo puede contener un elemento, y el orden importa.

**Representación en el juego:**  
Una fila de **compartimientos o casillas** numerados, dispuestos en línea recta frente al jugador. A su izquierda, un conjunto de objetos sueltos que debe insertar en las casillas correctas.

**Mecánica:**
- El jugador ve N
- A su izquierda hay objetos etiquetados o con características visuales
- Debe tomar cada objeto y colocarlo en la casilla que corresponde según según el orden que dicta la instrucción del supervisor
- El sistema valida si la posición es correcta y da retroalimentación visual

**Ejemplo narrativo:**  
> *El sistema de almacenamiento de carga fue corrompido. Los contenedores de suministros quedaron mezclados. El supervisor pide al cadete que los reorganice según el manifiesto de carga que le va a dictar.*

**Operaciones a cubrir:**
- [ ] Inserción en posición específica
- [ ] Lectura por índice
- [ ] Búsqueda visual de un elemento
- [ ] Reemplazo de un elemento

---

### 5.2 Stack (Pila)

**Concepto educativo:** Una Pila es una estructura donde el último elemento en entrar es el primero en salir (LIFO — Last In, First Out). Solo se puede insertar o retirar desde la cima.

**Representación en el juego:**  
>  **Pendiente:** Definir representación física en VR.  
> *Propuesta base: una columna vertical donde los objetos se apilan uno sobre otro. Solo se puede tomar el objeto de arriba.*

**Operaciones a cubrir:**
- [ ] Push (apilar)
- [ ] Pop (desapilar)
- [ ] Peek (ver la cima sin retirar)

---

### 5.3 Queue (Cola)

**Concepto educativo:** Una Cola es una estructura donde el primer elemento en entrar es el primero en salir (FIFO — First In, First Out). Los elementos entran por un extremo y salen por el otro.

**Representación en el juego:**  
>  **Pendiente:** Definir representación física en VR.  
> *Propuesta base: una banda transportadora o corredor donde los elementos avanzan en fila y solo se puede tomar el del frente.*

**Operaciones a cubrir:**
- [ ] Enqueue (encolar)
- [ ] Dequeue (desencolar)
- [ ] Visualización del orden de atención

---

### 5.4 Otras estructuras

>  **Pendiente:** Definir si se incluyen Listas enlazadas, Árboles u otras estructuras en el alcance del proyecto.

---

## 6. Diseño de niveles

>  **Pendiente:** Definir estructura de niveles, cantidad, orden y dificultad progresiva.

### Estructura tentativa

| Nivel | Estructura | Concepto |
|---|---|---|
| Tutorial | Array (básico) | Inserción en posición — introducción al entorno |
| Nivel 1 | Array (completo) | Búsqueda y reemplazo |
| Nivel 2 | Stack | Push y Pop |
| Nivel 3 | Queue | Enqueue y Dequeue |
| Nivel 4+ | Por definir | Combinación de estructuras |

---

## 7. Interfaz de usuario (UI/UX en VR)

>  **Pendiente:** Diseño detallado de UI.

### Principios

- Toda la UI debe ser **diegética** (dentro del mundo del juego) cuando sea posible — paneles holográficos, displays de la nave.
- Minimizar elementos de interfaz flotante que rompan la inmersión.
- Las instrucciones del supervisor llegan por audio, complementadas por texto en un panel holográfico cercano para accesibilidad.

---

## 8. Diseño de audio

### Música

>  **Pendiente:** Definir estilo y fuentes de música.  
> *Referencia de tono: ambiental futurista, tensión controlada, sin ser agresivo.*

### Efectos de sonido

>  **Pendiente:** Definir efectos principales.

### Voces

- **Supervisor:** actor/actriz real — grabaciones en estudio o casero con calidad aceptable.
- **Cadete:** sin voz.
- **Sistema de la nave:** voz sintética opcional para notificaciones del entorno.

---

## 9. Estética visual

### Referencias visuales

| Referencia | Qué se toma de ella |
|---|---|
| Dead Space | Ambientación de nave espacial, iluminación, sensación de urgencia |
| Cyberpunk 2077 | Estética futurista, colores neón como acento |
| Estilo propio | Futurista **utópico** — limpio, ordenado, sin oscuridad ni gore |
|Five Nights at Freddy's: Help Wanted|La jugabilidad estatica del jugador y su interacción con el entornó en la realidad virtual|

### Paleta de colores (provisional)

- **Base:** Grises y blancos fríos — estructura metálica de la nave
- **Acento primario:** Azul eléctrico / cian — sistemas activos, UI holográfica
- **Acento de alerta:** Naranja / ámbar — sistemas en falla, urgencia
- **Acento de éxito:** Verde — sistema reparado, acertijo completado

### Estilo de arte

>  **Pendiente:** Definir si el arte es realista, semi-estilizado o low-poly.

---

## 10. Progresión y retroalimentación

### Sistema de retroalimentación

| Evento | Retroalimentación |
|---|---|
| Objeto colocado correctamente | Efecto visual verde + sonido positivo + comentario del supervisor |
| Objeto colocado incorrectamente | Efecto visual rojo + sonido negativo + el supervisor da una pista |
| Nivel completado | Animación de sistema restaurado + felicitación del supervisor |
| Nivel fallido | El supervisor motiva a intentarlo de nuevo — sin pantalla de "game over" abrupta |

### Sistema de progresión

> 🔲 **Pendiente:** Definir si hay puntuación, estrellas, insignias u otro sistema de recompensa.

---

## 11. Plataforma y tecnología

| Elemento | Detalle |
|---|---|
| **Plataforma objetivo** | Meta Quest 2 / Meta Quest 3 |
| **Motor** | Unity 2022.3 LTS |
| **Lenguaje** | C# |
| **SDK VR** | Meta XR SDK (última versión estable) |
| **Interacción** | XR Interaction Toolkit 2.x |
| **Control de versiones** | Git + GitHub |
| **Repositorio** | [Por enlazar] |

---

## 12. Objetivos pedagógicos

Al completar el juego, el estudiante debe ser capaz de:

1. **Describir** qué es un Array, una Pila y una Cola con sus propias palabras.
2. **Identificar** visualmente la diferencia entre las tres estructuras.
3. **Aplicar** las operaciones básicas de cada estructura (insertar, retirar, buscar).
4. **Relacionar** cada estructura con situaciones del mundo real (la analogía del banco para la Cola, etc.).
5. **Sentir** que aprender estructuras de datos es accesible y tiene sentido práctico.

> El objetivo 5 es intencionalmente afectivo — el juego busca cambiar la percepción del estudiante, no solo transmitir información.

---

## 13. Pendientes por definir

Esta sección centraliza todo lo que falta definir para mantener el documento honesto sobre su estado.

| # | Pendiente | Prioridad |
|---|---|---|
| 1 | Nombre definitivo del juego (provisional: RUNTIME) | Media |
| 2 | Nombre y género del supervisor | Alta |
| 3 | Actor/actriz de voz para el supervisor | Alta |
| 4 | Representación física de Stack en VR | Alta |
| 5 | Representación física de Queue en VR | Alta |
| 6 | Sistema de locomoción en VR | Alta |
| 7 | Diseño detallado de niveles y cantidad | Alta |
| 8 | Sistema de recompensa / progresión | Media |
| 9 | Estilo de arte (realista / estilizado / low-poly) | Media |
| 10 | Música y efectos de sonido — fuentes y estilo | Baja |
| 11 | UI diegética — diseño detallado | Media |
| 12 | Otras estructuras de datos a incluir | Media |
| 13 | Duración estimada del juego | Baja |

---

## Referencias

### Videojuegos de inspiración

- **Dead Space** (2008). EA Redwood Shores / Electronic Arts.
  *Plataformas:* PlayStation 3, Xbox 360, Windows.
  *Referencia de:* Ambientación de nave espacial, iluminación, sensación de urgencia y protagonista silencioso.

- **Cyberpunk 2077** (2020). CD Projekt RED / CD Projekt.
  *Plataformas:* Windows, PlayStation 4/5, Xbox One/Series X|S.
  *Referencia de:* Estética futurista neón, mecánica de simulación en ciberespacio como espacio de entrenamiento.

- **Five Nights at Freddy's: Help Wanted** (2019). Steel Wool Studios / ScottGames.
  *Plataformas:* PC (SteamVR), PlayStation VR, Meta Quest.
  *Referencia de:* Diseño de jugabilidad estática en VR — el jugador permanece en un punto fijo e interactúa con el entorno mediante sus manos, sin desplazarse libremente.

---
> *Documento en construcción — se actualizará conforme avance el proyecto.*  
> *RUNTIME — Semillero "Tecnologías Inmersivas y Sociedad" · Fundación Universitaria Konrad Lorenz · 2025*
