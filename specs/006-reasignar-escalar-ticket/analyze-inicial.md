# Análisis inicial — HU-06 Reasignar y escalar

Fecha: 2026-11-10 (pre-implementación). Responsable: José Miguel Sáez Castro. Revisor: Nayara.

## Alcance

RF-06.1…RF-06.8 y SC-06.1…SC-06.6: cambio de responsable, escalado, notificación al nuevo responsable e inmutabilidad.

## Entradas

- `spec.md`, `plan.md`, `tasks.md`, `checklists/requirements.md`.
- `contracts/assignee-change.openapi.yaml` y `contracts/frontend-components.md`.
- Dependencias: HU-04, HU-05 y HU-02.

## Riesgos detectados antes de implementar

| ID | Riesgo o duda | Criticidad | Cómo se resolverá | Evidencia esperada |
|---|---|---|---|---|
| AI-006-1 | Nota de consolidación afirmaba reproducir HU-04/HU-05. | Media | Convertirla en dependencias y referencias. | `spec.md`. |
| AI-006-2 | Referencias `HU06-RF-03`/`HU06-RF-08.1` inexistentes. | Media | Corregir a `HU00-*`. | Trazabilidad. |
| AI-006-3 | Aviso podía interpretarse como correo. | Alta | Notificación solo en aplicación. | Contrato y pruebas. |

## Criterios para cerrar el análisis

- Solo el técnico asignado vigente puede reasignar o escalar.
- El técnico anterior pierde escritura y visibilidad interna.
- Se aplica la precedencia HU06-RN-11 y se prohíbe auto-reasignación.

Resultado: **CRITERIOS FIJADOS**. La verificación final está en `analyze-final.md`.
