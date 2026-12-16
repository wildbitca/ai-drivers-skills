# Plan 010 — Metadata del repositorio e instrucciones de instalación

## Archivos y responsabilidades

- `package.json`: cambiar el nombre publicado a
  `@wildbitca/ai-drivers-skills`, conservar `Felipe Viñoles` como autor y
  actualizar `repository`, `homepage` y `bugs`. RF-2
- `package-lock.json`: sincronizar el nombre raíz generado con `package.json`.
  RF-2
- `README.md`: actualizar las instrucciones npm y GitHub, la identidad del
  paquete y las referencias actuales al repositorio. RF-1, RF-2, RF-4, RF-5
- `docs/local-testing.md`: actualizar instalaciones, desinstalaciones y pruebas
  directas desde GitHub o npm. RF-1, RF-4, RF-5
- `docs/publishing.md`: actualizar el nombre del paquete, los comandos npm y
  `gh`, Trusted Publishing y las referencias al repositorio. RF-2, RF-3,
  RF-4, RF-5
- `docs/architecture/platform/quality-and-ci.md`: actualizar la afirmación
  operativa sobre protección de `main`. RF-3, RF-4
- `AGENTS.md` y `.agents/skills-context.md`: sincronizar las instrucciones y el
  contexto del paquete que consumen los agentes del repositorio. RF-2, RF-4
- `.github/workflows/release.yml`: actualizar la variable de nombre del paquete
  usada para verificar la publicación. RF-2
- `specs/010-repository-metadata-and-installation-docs/`: conservar la
  trazabilidad de esta decisión; no modificar las specs históricas anteriores.

## Flujo técnico

1. Definir en `package.json` el nombre `@wildbitca/ai-drivers-skills`, mantener
   el autor `Felipe Viñoles` y establecer los enlaces públicos bajo
   `wildbitca/ai-drivers-skills`.
2. Regenerar o actualizar el nombre raíz de `package-lock.json` sin alterar las
   dependencias ni el contenido de instalación.
3. Sustituir en la documentación activa las referencias npm
   `@vinoles/ai-drivers-skills` por `@wildbitca/ai-drivers-skills` y las
   referencias GitHub `TuLogic-Labs/ai-drivers-skills` por
   `wildbitca/ai-drivers-skills`.
4. Actualizar el workflow de release y los contextos operativos para que usen
   el nuevo nombre del paquete, manteniendo el comportamiento de publicación y
   validación existente.
5. Excluir las referencias históricas dentro de `specs/001-*`, `specs/002-*` y
   `specs/003-*` de la sustitución automática.

### Pseudocódigo de verificación de referencias

```text
buscar en archivos versionados las referencias al propietario o paquete antiguos
para cada coincidencia:
  si pertenece a specs históricas:
    conservarla
  si es una referencia activa:
    actualizarla al repositorio o paquete nuevo
confirmar que no quedan referencias activas antiguas
```

## Interfaces y efectos

- Metadata npm: `name`, `author`, `repository`, `homepage` y `bugs` de
  `package.json`. RF-2
- Workflow de release: variable `PACKAGE_NAME` y comandos de verificación del
  registro. RF-2, RF-3
- Instalación del consumidor: comandos npm/GitHub y binario `ai-drivers`.
  RF-1, RF-5
- Documentación del repositorio: README, guías operativas y contexto de agentes.
  RF-1, RF-3, RF-4, RF-5

## Decisiones técnicas

- **Scope npm `@wildbitca`:** se adopta el scope alineado con el propietario del
  nuevo repositorio y se conserva el nombre funcional `ai-drivers-skills`.
  Alternativa descartada: mantener `@vinoles`, porque dejaría la identidad npm
  desacoplada del repositorio actual.
- **Autor independiente del scope:** se conserva `Felipe Viñoles` en
  `package.json`. Alternativa descartada: reemplazarlo por el propietario del
  repositorio, porque el usuario solicitó mantener la autoría.
- **Specs históricas sin cambios:** se conservan como evidencia de decisiones y
  estados anteriores. Alternativa descartada: reemplazar sus referencias,
  porque convertiría evidencia histórica en una descripción incorrecta del
  estado pasado.
- **Sin cambio de comportamiento:** solo se actualizan identidad, referencias y
  documentación. Alternativa descartada: modificar el CLI o el instalador,
  porque el cambio no requiere una nueva capacidad.

## Estrategia de pruebas

- Revisar `package.json` y `package-lock.json` para confirmar el nuevo nombre, el
  autor y los enlaces del repositorio. RF-2
- Buscar referencias activas a `TuLogic-Labs` y `@vinoles/ai-drivers-skills`,
  excluyendo las specs históricas, y confirmar que no quedan coincidencias.
  RF-4
- Revisar estructuralmente README, documentación operativa, contexto, AGENTS y
  workflow para confirmar que los comandos conservan sus opciones y solo cambia
  la identidad. RF-1, RF-3, RF-5
- Ejecutar `npm run format:check` y `npm run check` como controles
  proporcionales para metadata y documentación. RF-2, RF-5
- Ejecutar `npm test` para confirmar que el cambio de metadata no rompe el build
  ni las pruebas del instalador. NFR-1

## Documentación final

Actualizar `README.md`, `docs/local-testing.md`, `docs/publishing.md` y
`docs/architecture/platform/quality-and-ci.md`, con fuentes en `package.json`,
`package-lock.json`, `.github/workflows/release.yml`, `AGENTS.md`,
`.agents/skills-context.md` y el remote Git configurado. Las specs históricas
anteriores permanecerán sin cambios.
