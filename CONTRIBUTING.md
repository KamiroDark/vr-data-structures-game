# Guía de Contribución

> Este documento define los estándares y flujos de trabajo para contribuir al proyecto **vr-data-structures-game**. Seguirlo garantiza un historial de cambios limpio, predecible y profesional.

---

## 📑 Tabla de Contenido

1. [Flujo de trabajo con Git](#1-flujo-de-trabajo-con-git)
2. [Ramas (Branches)](#2-ramas-branches)
3. [Convención de Commits](#3-convención-de-commits)
4. [¿Qué archivos se suben al repositorio?](#4-qué-archivos-se-suben-al-repositorio)
5. [Archivos de Unity — Reglas especiales](#5-archivos-de-unity--reglas-especiales)
6. [Archivos grandes — Git LFS](#6-archivos-grandes--git-lfs)
7. [Pull Requests](#7-pull-requests)
8. [Versionado del proyecto](#8-versionado-del-proyecto)
9. [CHANGELOG](#9-changelog)
10. [Buenas prácticas generales](#10-buenas-prácticas-generales)

---

## 1. Flujo de trabajo con Git

Este proyecto sigue el modelo **GitHub Flow**, simplificado para desarrollo individual con capacidad de escalar a equipo:

```
main
 └── develop
      ├── feature/nombre-de-la-feature
      ├── fix/nombre-del-bug
      └── docs/nombre-del-documento
```

### Descripción de cada rama

| Rama | Propósito |
|---|---|
| `main` | Versión estable. Solo recibe merges desde `develop` cuando hay un hito completado. **Nunca se trabaja directamente aquí.** |
| `develop` | Rama de integración. Aquí se unen todas las features terminadas antes de pasar a `main`. |
| `feature/*` | Una feature nueva (mecánica, sistema, escena). Se crea desde `develop` y se mergea de vuelta a `develop`. |
| `fix/*` | Corrección de un bug específico. |
| `docs/*` | Cambios exclusivos de documentación (GDD, artículo, README, etc.). |
| `refactor/*` | Mejoras de código sin cambiar comportamiento. |
| `experiment/*` | Pruebas o prototipos que pueden descartarse. Nunca se mergea a `main`. |

### Flujo típico para una nueva feature

```bash
# 1. Asegurarte de estar en develop actualizado
git checkout develop
git pull origin develop

# 2. Crear la rama de la feature
git checkout -b feature/stack-mechanic

# 3. Trabajar, hacer commits...
git add .
git commit -m "feat(gameplay): agregar mecánica visual de Stack"

# 4. Subir la rama
git push origin feature/stack-mechanic

# 5. Crear Pull Request hacia develop en GitHub
# 6. Revisar, aprobar y hacer merge
# 7. Eliminar la rama una vez mergeada
git branch -d feature/stack-mechanic
```

---

## 2. Ramas (Branches)

### Nomenclatura

```
tipo/descripcion-corta-en-kebab-case
```

**Ejemplos correctos:**
```
feature/stack-puzzle-mechanic
feature/queue-visual-renderer
fix/player-teleport-bug
docs/gdd-narrative-section
refactor/data-structure-base-class
experiment/haptic-feedback-test
```

**Reglas:**
- Siempre en **minúsculas**
- Palabras separadas por guión `-` (kebab-case)
- Sin espacios, acentos ni caracteres especiales
- Descripción concisa pero clara (2-4 palabras)

---

## 3. Convención de Commits

Este proyecto usa **Conventional Commits** — un estándar ampliamente adoptado en la industria.

### Formato

```
tipo(scope): descripción corta en presente e imperativo

[cuerpo opcional — explicación más detallada]

[footer opcional — referencias a issues, breaking changes]
```

### Tipos de commit

| Tipo | Cuándo usarlo | Ejemplo |
|---|---|---|
| `feat` | Nueva funcionalidad o mecánica | `feat(gameplay): implementar mecánica de Stack interactivo` |
| `fix` | Corrección de bug | `fix(xr): corregir detección de agarre en Meta Quest 3` |
| `docs` | Cambios en documentación | `docs(gdd): agregar sección de diseño de niveles` |
| `refactor` | Mejora de código sin cambiar comportamiento | `refactor(scripts): extraer clase base DataStructure` |
| `style` | Formato, indentación, nombres (sin lógica) | `style(scripts): renombrar variables a camelCase` |
| `test` | Agregar o modificar pruebas | `test(stack): agregar pruebas unitarias a StackManager` |
| `chore` | Configuración, herramientas, dependencias | `chore: actualizar Meta XR SDK a v65` |
| `perf` | Mejora de rendimiento | `perf(renderer): optimizar draw calls en escena principal` |
| `ci` | Cambios en configuración de CI/CD | `ci: agregar workflow de build para Android` |
| `experiment` | Pruebas o prototipos exploratorios | `experiment: probar física de objetos con Stack` |

### Scopes recomendados para este proyecto

| Scope | Qué cubre |
|---|---|
| `gameplay` | Mecánicas principales del juego |
| `xr` | Interacción VR, Meta Quest, controladores |
| `ui` | Interfaces de usuario y HUD |
| `narrative` | Sistema narrativo, diálogos, trama |
| `audio` | Música y efectos de sonido |
| `scenes` | Escenas de Unity |
| `scripts` | Scripts C# generales |
| `gdd` | Game Design Document |
| `research` | Artículo de investigación |
| `config` | Configuración del proyecto |

### Ejemplos de commits bien escritos

```bash
# ✅ Correcto
git commit -m "feat(gameplay): implementar visualización de pila con objetos 3D"
git commit -m "fix(xr): corregir posición de mano izquierda en Quest 2"
git commit -m "docs(research): agregar sección de marco teórico al artículo"
git commit -m "chore: actualizar .gitignore para ignorar carpeta Temp"

# ❌ Incorrecto
git commit -m "cambios"
git commit -m "arreglé cosas"
git commit -m "WIP"
git commit -m "asdfgh"
```

### Commits de trabajo en progreso (WIP)

Si necesitas guardar avance sin terminar la feature:

```bash
git commit -m "chore(wip): avance en mecánica de Queue — sin terminar"
```

Antes de hacer merge, estos commits deben consolidarse con `git rebase -i`.

---

## 4. ¿Qué archivos se suben al repositorio?

### ✅ SÍ se suben

| Categoría | Archivos |
|---|---|
| **Código fuente** | Todos los `.cs` en `Assets/` |
| **Escenas Unity** | `.unity` |
| **Prefabs** | `.prefab` |
| **Assets de Unity** | `.asset`, `.mat`, `.anim`, `.controller`, `.overrideController` |
| **Meta files** | **Todos los `.meta`** — son obligatorios en Unity para mantener referencias |
| **Configuración Unity** | Todo `ProjectSettings/` y `Packages/manifest.json`, `Packages/packages-lock.json` |
| **Shaders** | `.shader`, `.hlsl`, `.cginc`, `.glsl` |
| **Texturas e imágenes** | `.png`, `.jpg`, `.jpeg`, `.tga` (via Git LFS) |
| **Modelos 3D** | `.fbx`, `.obj` (via Git LFS) |
| **Audio** | `.mp3`, `.wav`, `.ogg` (via Git LFS) |
| **Documentación** | `.md`, `.tex`, `.bib`, `.pdf` (pequeños) |
| **Configuración repo** | `.gitignore`, `.gitattributes` |

### ❌ NO se suben (manejados por `.gitignore`)

| Categoría | Archivos | Razón |
|---|---|---|
| **Cache de Unity** | `Library/`, `Temp/`, `Obj/` | Se regeneran automáticamente, pesan cientos de MB |
| **Builds** | `Build/`, `Builds/`, `*.apk`, `*.aab` | Se generan desde Unity cuando se necesitan |
| **Logs** | `Logs/` | No aportan al desarrollo |
| **Configuración local** | `UserSettings/` | Son preferencias personales del editor |
| **Archivos del SO** | `.DS_Store`, `Thumbs.db` | Basura del sistema operativo |
| **Archivos de IDE** | `.vs/`, `.idea/`, `*.suo` | Configuraciones locales del editor de código |

---

## 5. Archivos de Unity — Reglas especiales

### Los `.meta` files son obligatorios

Unity genera un archivo `.meta` para **cada** asset. Estos archivos contienen el GUID (identificador único) que Unity usa para mantener las referencias entre objetos. **Nunca los ignores ni los borres.**

```
# ✅ Correcto — siempre hacer commit de los .meta junto con su asset
Assets/
  ├── _Game/
  │   ├── Scripts/
  │   │   ├── StackManager.cs
  │   │   └── StackManager.cs.meta   ← siempre va junto
```

### Modo de serialización

El proyecto debe tener configurado **Force Text** para que los `.unity`, `.prefab` y `.asset` sean texto legible por Git:

`Edit > Project Settings > Editor > Asset Serialization Mode → Force Text`

Esto permite ver diffs reales en los archivos de Unity.

### Resolver conflictos en archivos de Unity

Los archivos de escena (`.unity`) y prefabs (`.prefab`) pueden generar conflictos difíciles al trabajar en equipo. Estrategias para minimizarlos:

- **Una persona, una escena** — evitar que dos personas editen la misma escena simultáneamente.
- Usar **Prefabs** para aislar componentes: cada mecánica en su propio prefab.
- Hacer commits frecuentes y pequeños.

---

## 6. Archivos grandes — Git LFS

Este repositorio usa **Git LFS** para manejar archivos binarios grandes. Los siguientes tipos se gestionan automáticamente vía `.gitattributes`:

```
*.png, *.jpg, *.jpeg, *.tif, *.tiff
*.fbx, *.obj, *.blend
*.mp3, *.wav, *.ogg
*.psd
*.apk, *.aab
```

### Verificar que LFS está activo

```bash
git lfs status
```

### Agregar un nuevo tipo de archivo a LFS

```bash
git lfs track "*.extension"
git add .gitattributes
git commit -m "chore: agregar *.extension a Git LFS"
```

> ⚠️ Si subes un archivo binario grande sin LFS, GitHub lo rechazará si supera los 100MB. Configura LFS **antes** de agregar assets pesados.

---

## 7. Pull Requests

Aunque el proyecto sea individual, usar Pull Requests hacia `main` mantiene el historial limpio y documenta las decisiones.

### Cuándo crear un Pull Request

- Al completar una feature o fix en su rama correspondiente
- Al terminar una sección importante del GDD o el artículo
- Al alcanzar un hito del roadmap

### Título del PR

Seguir el mismo formato que los commits:

```
feat(gameplay): mecánica completa de Stack interactivo
docs(gdd): sección de diseño de niveles finalizada
fix(xr): corrección de teleportación en Quest 2
```

### Descripción del PR

```markdown
## ¿Qué hace este PR?
Breve descripción del cambio.

## ¿Por qué se hizo así?
Decisión de diseño o técnica relevante.

## ¿Cómo probarlo?
Pasos para verificar que funciona.

## Capturas / Videos (si aplica)
```

---

## 8. Versionado del proyecto

Se usa **Versionado Semántico** (`MAYOR.MENOR.PARCHE`):

| Componente | Cuándo incrementar |
|---|---|
| `MAYOR` (1.x.x) | Entrega académica o hito significativo del proyecto |
| `MENOR` (x.1.x) | Nueva mecánica o sistema completamente implementado |
| `PARCHE` (x.x.1) | Bug fix, ajuste menor, mejora pequeña |

### Crear un tag de versión

```bash
# Ejemplo al completar el primer prototipo jugable
git tag -a v0.1.0 -m "feat: primer prototipo jugable con mecánica de Stack"
git push origin v0.1.0
```

### Historial de versiones esperado

```
v0.1.0 — Prototipo base con Stack
v0.2.0 — Mecánica de Queue implementada
v0.3.0 — Mecánica de Array implementada
v0.4.0 — Narrativa y ambientación completa
v1.0.0 — Build final para Meta Quest / Entrega académica
```

---

## 9. CHANGELOG

El archivo `CHANGELOG.md` en la raíz del repositorio documenta todos los cambios relevantes por versión.

### Formato de entrada

```markdown
## [0.1.0] - 2025-MM-DD

### Añadido
- Mecánica visual de Stack interactivo en VR
- Escena de tutorial con primer acertijo

### Cambiado
- Refactorizado sistema de interacción XR

### Corregido
- Bug de colisión en objetos de la pila
```

### Categorías disponibles

| Categoría | Cuándo usarla |
|---|---|
| `Añadido` | Nueva funcionalidad |
| `Cambiado` | Cambio en funcionalidad existente |
| `Obsoleto` | Funcionalidad que se eliminará pronto |
| `Eliminado` | Funcionalidad removida |
| `Corregido` | Bug fix |
| `Seguridad` | Correcciones de seguridad |

---

## 10. Buenas prácticas generales

### Commits
- ✅ Hacer commits **pequeños y frecuentes** — un commit por cambio lógico
- ✅ Nunca hacer commit directamente a `main`
- ✅ Verificar siempre con `git status` antes de `git add .`
- ❌ Evitar commits con mensaje `"fix"`, `"cambios"`, `"wip"` sin contexto
- ❌ Nunca subir credenciales, API keys o datos sensibles

### Ramas
- ✅ Eliminar las ramas después de mergearlas
- ✅ Mantener las ramas de vida corta (máximo 1-2 semanas)
- ❌ No acumular trabajo sin hacer commits

### Unity
- ✅ Probar que el proyecto compila **antes** de hacer push
- ✅ Usar **Prefabs** para todo objeto reutilizable
- ✅ Nombrar GameObjects, Scripts y Prefabs de forma descriptiva en inglés
- ❌ No subir la carpeta `Library/` bajo ninguna circunstancia

### Documentación
- ✅ Actualizar el `CHANGELOG.md` con cada versión
- ✅ Mantener el `README.md` actualizado con el estado real del proyecto
- ✅ Documentar decisiones de diseño importantes en `Docs/`

---

> *Guía mantenida por Juan Camilo Prieto Mestizo — Semillero "Tecnologías Inmersivas y Sociedad" · Fundación Universitaria Konrad Lorenz*
