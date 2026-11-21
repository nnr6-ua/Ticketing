# Análisis inicial — HU-02 Estado e historial

Fecha: 2026-11-13 (pre-implementación). Responsable: Nayara. Revisor: José Miguel Sáez Castro.

## Alcance

RF-02.1…RF-02.6 y SC-02.1…SC-02.4: consulta de estado, línea temporal y separación de comentarios públicos/internos.

## Entradas

- `spec.md`, `plan.md`, `tasks.md`, `checklists/requirements.md`.
- `contracts/ticket-timeline.query.openapi.yaml`.
- Dependencias: eventos escritos por HU-01, HU-03, HU-05 y HU-06.

## Riesgos detectados antes de implementar

| ID | Riesgo o duda | Criticidad | Cómo se resolverá | Evidencia esperada |
|---|---|---|---|---|
| AI-002-1 | Referencia `HU02-RF-02` inexistente en el núcleo. | Media | Corregir a `HU00-RF-02`. | Trazabilidad de `spec.md`. |
| AI-002-2 | Comentarios internos podían filtrarse al creador. | Alta | Separar `public_comments` de `internal_comments`. | Contrato y pruebas de visibilidad. |
| AI-002-3 | Falta de explicititud sobre `append-only`. | Media | Declarar inmutabilidad en `data-model.md` y `plan.md`. | Sin endpoints de edición/borrado. |

## Criterios para cerrar el análisis

- La línea temporal se consulta, nunca se modifica.
- `viewer_capabilities` se calcula en servidor.
- Las fechas se muestran en `Europe/Madrid` y se almacenan en UTC.

Resultado: **CRITERIOS FIJADOS**. La verificación final está en `analyze-final.md`.
