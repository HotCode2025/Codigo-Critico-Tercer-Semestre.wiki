## 💻 Reglas de Contribución y Uso de GitHub

Para mantener el código ordenado y cumplir con los estándares de evaluación (calidad de commits, manejo de ramas y resolución de conflictos), el equipo de Código Crítico sigue estas reglas de versionado:

### 🌿 1. Estrategia de Ramas (Branching)
Nunca trabajamos directamente sobre la rama `main`.
* **`main`**: Contiene únicamente código estable y funcional (producción).
* **`develop`** (opcional/recomendada): Rama de integración donde unimos los trabajos de las 3 duplas antes de pasar a `main`.
* **Ramas de características (Feature branches):** Cada dupla crea una rama nueva para su tarea específica usando el formato: `feature/lenguaje-tarea` (ejemplo: `feature/js-mundo-pc` o `feature/python-excepciones`).

### 🤝 2. Pull Requests (PRs) y Revisión por Pares
* Una vez que una dupla termina su tarea en su rama, **no hace el merge directamente**. 
* Se debe abrir un **Pull Request (PR)** hacia la rama principal (o `develop`).
* **Revisión obligatoria:** Al menos un miembro de otra dupla (o el Scrum Master del Sprint) debe revisar el código. Esto cumple con la regla de *revisión por pares*. Si todo está correcto, esa persona aprueba y hace el merge.

### 📝 3. Calidad de los Commits
Los mensajes de los commits deben ser claros, descriptivos y en español.
* ❌ *Mal:* "cambios", "arreglo error", "subo java".
* ✅ *Bien:* "Agrega manejo de excepciones en Python para descarga de PDF", "Corrige bug visual en manipulación del DOM".

### ⚠️ 4. Resolución de Conflictos
Si al intentar hacer un Pull Request GitHub detecta conflictos (porque dos duplas tocaron el mismo archivo):
1. No forzar el merge (no usar `git push -f`).
2. La dupla responsable del PR debe traer los cambios de `main` a su rama, resolver el conflicto localmente en su editor, probar que todo siga funcionando, y luego actualizar el PR.