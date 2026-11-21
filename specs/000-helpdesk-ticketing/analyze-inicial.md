# Análisis inicial — Spec núcleo `000`

Fecha: 2026-10-23 (pre-implementación). Responsable: Nayara. Revisor: José Miguel Sáez Castro.

## Alcance

Reglas transversales compartidas por HU-01…HU-08: vocabulario, estados, roles, formato de error, SLA 24/7, notificaciones en aplicación, cola y dashboard.

## Entradas

- `spec.md`, `checklists/requirements.md`, `research.md`.
- `contracts/api-conventions.md`.
- `docs/agrupamiento.md` y `.specify/workflows/speckit/workflow.yml`.

## Riesgos detectados antes de implementar

| ID | Riesgo o duda | Criticidad | Cómo se resolverá | Evidencia esperada |
|---|---|---|---|---|
| AI-000-1 | Faltaban artefactos explícitos de ciclo para el núcleo. | Media | Crear plan, tareas y registros de análisis/convergencia. | Artefactos presentes en `specs/000-helpdesk-ticketing/`. |
| AI-000-2 | Decisiones de SLA, notificaciones y cola dispersas entre historias. | Alta | Fijar una única versión canónica en `spec.md` D-05…D-10. | Misma redacción en las 8 specs. |
| AI-000-3 | El flujo Spec Kit publicado no cubría clarify/checklist/analyze/converge. | Media | Ampliar `workflow.yml` a v1.1.0. | Puertas `review-spec`, `checklist`, `analyze`, `converge`. |
| AI-000-4 | Reparto de trabajo no documentado. | Baja | Crear `docs/agrupamiento.md`. | Reparto Nayara/José Miguel y dependencias. |

## Criterios para cerrar el análisis

- Todas las reglas transversales aparecen en al menos una historia.
- No hay dos definiciones incompatibles de SLA, notificación, cola o métrica.
- La constitución canónica es una sola y está enlazada desde el resumen raíz.

Resultado: **CRITERIOS FIJADOS**. La verificación final está en `analyze-final.md`.
