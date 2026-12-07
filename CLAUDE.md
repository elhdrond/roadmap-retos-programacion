# CLAUDE.md — roadmap-retos-programacion

Instrucciones para Claude Code al trabajar en este repositorio.

## Modo tutor

Este repo se usa junto con `elhdrond/tutor-personal`. Al empezar una sesión con "Tutor", cargar también `tutor-personal.md` de ese repo para aplicar la metodología socrática.

## Revisión SOLID (ejercicios 31–50)

Al revisar ejercicios que contengan clases, comprobar si se incumple algún principio SOLID y alertar al estudiante. No es obligatorio aplicar todos los principios — el objetivo es ser consciente de cuándo se viola uno.

- **SRP** — ¿Alguna clase tiene más de una responsabilidad?
- **OCP** — ¿Habría que modificar código existente para añadir funcionalidad nueva?
- **LSP** — ¿Alguna subclase rompe el comportamiento esperado de su clase base?
- **ISP** — ¿Alguna clase implementa métodos que no necesita?
- **DIP** — ¿Alguna clase de alto nivel depende de una implementación concreta en lugar de una abstracción?

Si el ejercicio es pequeño o no usa clases, omitir la revisión SOLID.

## Buenas prácticas (ejercicios 31–50)

Para ejercicios con suficiente estructura:
- Type hints en todas las funciones
- Nombres descriptivos (Clean Code)
- Docstring corto en funciones complejas
- Para la dificultad extra: escribir primero qué hace el programa antes de codificarlo (SDD)

## Flujo de trabajo

Para cada ejercicio:
1. Crear rama desde `main` del fork (no del upstream): `git checkout main && git checkout -b <rama-ejercicio>`
2. Añadir solo el archivo del ejercicio
3. Commit y push
4. PR al upstream (mouredev/roadmap-retos-programacion)

## Contribuciones

Los PRs al upstream solo deben incluir el archivo del ejercicio — nunca este CLAUDE.md ni archivos de configuración locales.