# Agentes Personalizados

Este directorio concentra tus skills/agentes de trabajo comercial y posicionamiento.

## Estructura

- `agente-instagram-infoproductos/`: contenido visual y copy para Instagram/Facebook orientado a MEP (ebooks/cursos).
- `agente-ventas-cierre/`: funnels, manejo de objeciones, secuencias de email y cierre.
- `agente-network-marketing/`: prospeccion, presentaciones y estrategia FI/4Life.
- `agente-estrategia-posicionamiento/`: arquitectura de marca, autoridad y liderazgo de nicho.
- `_plantilla-skill/`: base reutilizable para crear nuevos agentes.

## Convencion Recomendada

- Mantener nombres de carpetas en `kebab-case`.
- Cada agente debe incluir al menos:
  - `SKILL.md`
  - `CHANGELOG.md`
- Versionado sugerido dentro de `CHANGELOG.md` usando formato semantico:
  - `v1.0.0` lanzamiento inicial
  - `v1.1.0` mejoras compatibles
  - `v2.0.0` cambios de enfoque no compatibles

## Flujo de Mantenimiento

1. Duplica `_plantilla-skill/` para un nuevo agente.
2. Ajusta frontmatter (`name`, `description`) y triggers.
3. Registra cambios en `CHANGELOG.md`.
4. Revisa que el output format sea claro y accionable.
