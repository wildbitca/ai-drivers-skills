# Tasks 010 — Metadata del repositorio e instrucciones de instalación

- [x] **T1. Actualizar la metadata pública del paquete y su lockfile.** RF-2
  - Done when: `package.json` usa `@wildbitca/ai-drivers-skills`, conserva a
    Felipe Viñoles como autor y apunta `repository`, `homepage` y `bugs` a
    `wildbitca/ai-drivers-skills`; `package-lock.json` refleja el mismo nombre
    raíz sin cambios no relacionados.

- [x] **T2. Actualizar README e instrucciones de pruebas locales.** RF-1, RF-4,
      RF-5
  - Done when: `README.md` y `docs/local-testing.md` usan el nuevo nombre npm y
    repositorio en todas sus instrucciones activas, conservan las opciones y
    rutas existentes, y las instrucciones de instalación desde `main` y ramas
    variables siguen siendo copiables.

- [x] **T3. Actualizar documentación operativa y referencias de agentes.** RF-2,
      RF-3, RF-4, RF-5
  - Done when: `docs/publishing.md`,
    `docs/architecture/platform/quality-and-ci.md`, `AGENTS.md` y
    `.agents/skills-context.md` describen el paquete y repositorio actuales; los
    comandos npm, `gh` y Trusted Publishing mantienen su comportamiento.

- [x] **T4. Sincronizar el workflow de release y registrar la trazabilidad final.** RF-2,
      RF-3
  - Done when: `.github/workflows/release.yml` verifica
    `@wildbitca/ai-drivers-skills`, la spec y el plan reflejan la decisión
    aprobada, y las specs históricas `001` a `003` no han sido modificadas.

- [x] **T5. Validar referencias activas y controles del repositorio.** RF-4, RF-5,
      NFR-1, NFR-3
  - Done when: una búsqueda excluyendo `specs/001-*`, `specs/002-*` y
    `specs/003-*` no encuentra referencias activas a `TuLogic-Labs` ni
    `@vinoles/ai-drivers-skills`, y pasan `npm run format:check`,
    `npm run check` y `npm test`.

## Validation evidence

- `npm run format`: passed; formatted only the new spec and task documents.
- `npm run format:check`: passed.
- `npm run lint`: passed.
- `npm run check`: passed, including the skill genericity audit.
- `npm test`: passed; build and both Node test files passed.
- Active-reference search: passed; no `TuLogic-Labs` or
  `@vinoles/ai-drivers-skills` references remain outside historical specs.
