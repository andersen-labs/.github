# Cómo trabajar en Andersen Labs

## Flujo

1. Rama desde `main` con prefijo: `feat/`, `fix/`, `docs/`, `chore/`.
2. Commits pequeños con mensaje en presente (`feat: añade informe de licencias`).
3. Pull request hacia `main` con la plantilla rellena y al menos una revisión.
4. Merge cuando la revisión y las comprobaciones estén en verde. Sin push directo a `main`.

## Reglas

- **Nada de secretos** en el código: ni contraseñas, ni claves, ni certificados, ni tokens. Configuración sensible en variables o ficheros ignorados por git.
- **Nada de datos personales** de empleados o clientes: ni en código, ni en issues, ni en ejemplos.
- **Rutas relativas**: nada de rutas absolutas de un equipo concreto.
- **Escrituras con vuelta atrás**: un script que cambia algo tiene modo simulación (`-WhatIf` o `-DryRun`) y, si se puede, rollback.
- Cada repositorio tiene un `README.md` con qué hace, cómo se usa y cómo se prueba.

## Nombres de repositorio

`<area>-<nombre>` en minúsculas: `auto-bajas-m365`, `cyber-hunting-kql`, `tool-printdeploy`.
