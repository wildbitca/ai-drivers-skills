# Spec 010 — Metadata del repositorio e instrucciones de instalación

Status: implemented

## Context and objective

El repositorio se trasladó de `TuLogic-Labs/ai-drivers-skills` a
`wildbitca/ai-drivers-skills`. El remote local ya apunta al nuevo repositorio,
pero la documentación operativa y la metadata del paquete todavía contienen
referencias al repositorio anterior.

El objetivo es sincronizar las referencias activas con el repositorio canónico
`https://github.com/wildbitca/ai-drivers-skills` y con el nuevo nombre de
paquete `@wildbitca/ai-drivers-skills`, especialmente las instrucciones de
instalación desde GitHub, sin modificar el comportamiento del CLI ni reescribir
especificaciones históricas. El autor publicado seguirá siendo Felipe Viñoles.

## Users

- Consumidor que instala el paquete o lo prueba directamente desde GitHub.
- Mantenedor que consulta las instrucciones de publicación y gobierno del
  repositorio.
- Registro npm que expone los enlaces de repository, homepage y bugs del paquete.

## User stories

- US-1. Como consumidor, quiero copiar una instrucción válida para instalar el
  paquete desde GitHub para poder probar la rama `main` o una rama concreta.
- US-2. Como mantenedor, quiero que la metadata y la documentación apunten al
  repositorio actual para evitar enlaces, comandos y procedimientos obsoletos.
- US-3. Como mantenedor, quiero conservar las specs históricas como evidencia de
  decisiones anteriores sin presentarlas como instrucciones operativas actuales.

## Definitions

- **Repositorio canónico:** `wildbitca/ai-drivers-skills` en GitHub.
- **Referencia activa:** URL, comando o afirmación de documentación que describe
  el estado actual o que debe copiarse para ejecutar una operación.
- **Referencia histórica:** evidencia de una fase anterior del proyecto que no
  funciona como instrucción actual.

## Functional requirements

- RF-1. Cuando la documentación indique una instalación directa desde GitHub,
  deberá usar `wildbitca/ai-drivers-skills` para `main` y para ramas variables.
- RF-2. Cuando `package.json` publique la identidad del proyecto, sus campos
  `repository`, `homepage` y `bugs` deberán apuntar al repositorio canónico, el
  campo `name` deberá ser `@wildbitca/ai-drivers-skills` y el autor deberá
  continuar siendo Felipe Viñoles.
- RF-3. Cuando la documentación describa publicación, Trusted Publishing,
  visibilidad o protección de ramas, deberá usar el identificador
  `wildbitca/ai-drivers-skills` en los comandos y afirmaciones operativas.
- RF-4. Cuando se busquen referencias activas al propietario anterior en los
  archivos versionados, no deberá quedar ninguna fuera de las especificaciones
  históricas explícitamente conservadas.
- RF-5. Las instrucciones actualizadas deberán mantener los mismos comandos,
  opciones y rutas de instalación que soporta actualmente el proyecto, salvo el
  cambio del identificador del repositorio.

## Non-functional requirements

- NFR-1. El cambio no deberá introducir modificaciones en el comportamiento del
  CLI, el instalador, el catálogo ni las skills distribuidas.
- NFR-2. La documentación deberá seguir describiendo únicamente comandos y
  procesos respaldados por la configuración actual del repositorio.
- NFR-3. Los archivos modificados deberán cumplir el formato documental y las
  comprobaciones de calidad configuradas por el proyecto.

## Edge cases

- La referencia usa la URL HTTPS completa en lugar del shorthand
  `github:owner/repository`.
- La referencia forma parte de un comando `gh`, una opción de npm o metadata de
  paquete.
- Una spec anterior menciona el propietario antiguo como evidencia histórica.
- El remote local usa SSH, mientras que la documentación pública usa HTTPS.

## Out of scope

- Cambiar el remote local de Git, las ramas, los permisos o la configuración real
  de GitHub.
- Cambiar el autor publicado, que seguirá siendo Felipe Viñoles.
- Modificar el comportamiento del CLI, el instalador, las skills o los workflows.
- Reescribir `specs/001-*`, `specs/002-*` o `specs/003-*` como si siempre hubieran
  usado el repositorio nuevo.
- Crear nuevas instrucciones de instalación no soportadas por el proyecto.

## Final documentation

- Type: repository metadata and installation documentation
- Route: `README.md`, with supporting operational documentation in
  `docs/local-testing.md`, `docs/publishing.md` and
  `docs/architecture/platform/quality-and-ci.md`.
- Verifiable sources: `git remote -v`, `package.json`, README, operational
  documentation and the versioned historical specs.
- Scope: canonical repository identity, GitHub installation commands, package
  links and current repository-operation references.

## Completion criteria

- [ ] `README.md` uses `wildbitca/ai-drivers-skills` in all current GitHub
      installation examples.
- [ ] `package.json` exposes repository, homepage and issue links for the new
      repository, uses the name `@wildbitca/ai-drivers-skills` and preserves Felipe
      Viñoles as author.
- [ ] Supporting operational documentation uses the new repository identity.
- [ ] Historical specs remain unchanged and are explicitly excluded from the
      active-reference check.
- [ ] Repository quality checks pass for the documentation and metadata changes.

## Open questions

- Resolved: the canonical repository is `https://github.com/wildbitca/ai-drivers-skills`.
- Resolved: the package name is `@wildbitca/ai-drivers-skills` and the author
  remains Felipe Viñoles.
- Resolved: historical specs remain unchanged unless a later request explicitly
  asks to migrate their historical evidence.
