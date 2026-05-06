# 🎮 [NOMBRE DEL JUEGO] — VR Educational Game

> **Videojuego educativo en Realidad Virtual** para la enseñanza de estructuras de datos mediante mecánicas de aventura narrativa estilo cyberpunk/ciberespacio.

---

## 📋 Descripción

**[NOMBRE DEL JUEGO]** es un videojuego educativo desarrollado en **Unity** para dispositivos **Meta Quest**, orientado a estudiantes de primeros semestres de programación que encuentran difícil comprender las estructuras de datos de manera abstracta.

El jugador se sumerge en un entorno de ciberespacio inspirado en la estética cyberpunk (*Dead Space*, *Cyberpunk 2077*) donde debe resolver acertijos interactivos basados en **Pilas (Stacks)**, **Colas (Queues)**, **Arrays** y otras estructuras de datos para avanzar en la narrativa.

Este proyecto es desarrollado en el marco del semillero de investigación **"Tecnologías Inmersivas y Sociedad"** de la Fundación Universitaria Konrad Lorenz, y busca producir tanto un juego funcional como un artículo de investigación indexado.

---

## 🎯 Objetivos del Proyecto

- Diseñar e implementar mecánicas de juego que representen visualmente el comportamiento de estructuras de datos.
- Evaluar el impacto del videojuego como herramienta pedagógica en estudiantes de Ingeniería de Sistemas.
- Documentar el proceso en un artículo de investigación bajo normas **IEEE**.

---

## 🏗️ Estado del Proyecto

| Entregable | Estado |
|---|---|
| GDD (Game Design Document) | 🔲 Pendiente |
| Repositorio GitHub | ✅ Configurado |
| Prototipo en Unity | 🔲 Pendiente |
| Artículo de investigación | 🔲 Pendiente |
| Build para Meta Quest | 🔲 Pendiente |

---

## 🗂️ Estructura del Repositorio

```
📁 /
├── 📁 Assets/               # Todos los assets del proyecto Unity
│   ├── 📁 _Game/            # Código y assets propios del juego (separados de assets externos)
│   │   ├── 📁 Scripts/      # Scripts C# organizados por sistema
│   │   │   ├── 📁 DataStructures/   # Lógica de estructuras de datos
│   │   │   ├── 📁 Gameplay/         # Mecánicas principales
│   │   │   ├── 📁 UI/               # Interfaz de usuario y HUD
│   │   │   ├── 📁 XR/               # Interacción con Realidad Virtual
│   │   │   └── 📁 Narrative/        # Sistema narrativo y diálogos
│   │   ├── 📁 Scenes/       # Escenas de Unity
│   │   ├── 📁 Prefabs/      # Prefabs reutilizables
│   │   ├── 📁 Materials/    # Materiales y shaders
│   │   ├── 📁 Textures/     # Texturas e imágenes
│   │   ├── 📁 Audio/        # Efectos de sonido y música
│   │   └── 📁 Animations/   # Animaciones
│   └── 📁 Plugins/          # SDKs externos (XR, Meta, etc.)
├── 📁 Packages/             # Packages de Unity (auto-generado)
├── 📁 ProjectSettings/      # Configuración del proyecto Unity (auto-generado)
├── 📁 Docs/                 # Documentación del proyecto
│   ├── 📁 GDD/              # Game Design Document
│   ├── 📁 Research/         # Artículo de investigación (LaTeX)
│   └── 📁 Diagrams/         # Diagramas UML, flujos, etc.
├── 📄 .gitignore            # Reglas de exclusión para Unity
├── 📄 README.md             # Este archivo
└── 📄 CHANGELOG.md          # Historial de cambios del proyecto
```

---

## 🛠️ Tecnologías y Herramientas

| Herramienta | Versión | Uso |
|---|---|---|
| Unity | 2022.3 LTS | Motor de desarrollo |
| C# | — | Lenguaje de scripting |
| Meta XR SDK | Última estable | Integración con Meta Quest |
| XR Interaction Toolkit | 2.x | Sistema de interacción VR |
| Meta Quest 2/3 | — | Plataforma objetivo |
| Git + GitHub | — | Control de versiones |

> ⚠️ Se recomienda usar **Unity 2022.3 LTS** para garantizar compatibilidad con el Meta XR SDK.

---

## ⚙️ Configuración del Entorno de Desarrollo

### Requisitos previos

- [Unity Hub](https://unity.com/download) instalado
- Unity **2022.3 LTS** instalado desde Unity Hub
  - Al instalar, incluir el módulo: **Android Build Support** (requerido para Meta Quest)
- [Git](https://git-scm.com/) instalado
- [Meta Quest Developer Hub](https://developer.oculus.com/meta-quest-developer-hub/) (opcional, para testing)

### Pasos para clonar y abrir el proyecto

```bash
# 1. Clonar el repositorio
git clone https://github.com/TU_USUARIO/NOMBRE_REPO.git

# 2. Entrar a la carpeta
cd NOMBRE_REPO
```

Luego, desde **Unity Hub**:
1. Clic en **"Add"** → **"Add project from disk"**
2. Seleccionar la carpeta raíz del repositorio clonado
3. Asegurarse de abrir con la versión **Unity 2022.3 LTS**
4. Esperar a que Unity importe todos los assets (puede tardar varios minutos la primera vez)

### Configurar para Meta Quest (Android)

1. En Unity: `File > Build Settings`
2. Seleccionar **Android** como plataforma → clic en **Switch Platform**
3. En `Edit > Project Settings > XR Plug-in Management` → habilitar **Oculus**

---

## 🎮 Estructuras de Datos Implementadas

| Estructura | Estado | Nivel en el juego |
|---|---|---|
| Stack (Pila) | 🔲 Diseño | Por definir |
| Queue (Cola) | 🔲 Diseño | Por definir |
| Array | 🔲 Diseño | Por definir |
| Otras... | 🔲 Por definir | — |

---

## 🗺️ Roadmap

### Fase 1 — Fundamentos *(actual)*
- [x] Configurar repositorio y estructura de carpetas
- [ ] Completar el GDD
- [ ] Configurar proyecto base en Unity con Meta XR SDK
- [ ] Implementar locomoción básica en VR

### Fase 2 — Prototipo Core
- [ ] Implementar mecánica de Stack interactivo en VR
- [ ] Implementar mecánica de Queue interactivo en VR
- [ ] Crear primera escena jugable (nivel de tutorial)
- [ ] Sistema de retroalimentación visual para el jugador

### Fase 3 — Contenido y Narrativa
- [ ] Diseñar e implementar narrativa cyberpunk
- [ ] Integrar mecánica de Array
- [ ] Diseñar niveles completos para cada estructura de datos
- [ ] Arte conceptual y ambiente visual

### Fase 4 — Evaluación e Investigación
- [ ] Pruebas con usuarios (estudiantes)
- [ ] Recopilar datos para el artículo
- [ ] Build final para Meta Quest
- [ ] Redactar y publicar artículo de investigación

---

## 📄 Documentación

- 📘 [GDD — Game Design Document](./Docs/GDD/) *(en construcción)*
- 📰 [Artículo de Investigación (LaTeX)](./Docs/Research/) *(en construcción)*
- 📊 [Diagramas del sistema](./Docs/Diagrams/) *(en construcción)*

---

## 👤 Autor

**Juan Camilo Prieto Mestizo**
Estudiante de Ingeniería de Sistemas
Fundación Universitaria Konrad Lorenz

**Director / Supervisor:**
Jorge Luis Bacca Acosta
Semillero de Investigación *"Tecnologías Inmersivas y Sociedad"*

---

## 📜 Licencia

Licencia por definir. Por el momento, este proyecto es de uso académico restringido.
Ver [LICENSE](./LICENSE) para más detalles cuando esté disponible.

---

## 🤝 Contribuciones

Este es un proyecto académico individual. No se aceptan contribuciones externas por el momento.

---

> *Desarrollado como proyecto de investigación formativa — Fundación Universitaria Konrad Lorenz · 2025*
