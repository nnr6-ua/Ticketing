# Análisis inicial — HU-07 Dashboard de cumplimiento SLA

Fecha: 2026-11-14 (pre-implementación). Responsable: José Miguel Sáez Castro. Revisor: Nayara.

## Alcance

RF-07.1…RF-07.9 y SC-07.1…SC-07.9: matriz de cumplimiento, totales, ranking, semáforo y permisos de consulta.

## Entradas

- `spec.md`, `plan.md`, `tasks.md`, `checklists/requirements.md`.
- `contracts/sla-dashboard.openapi.yaml` y `contracts/frontend-components.md`.
- Dependencias: HU-04, HU-05, HU-06 y HU-08.

## Riesgos detectados antes de implementar

| ID | Riesgo o duda | Criticidad | Cómo se resolverá | Evidencia esperada |
|---|---|---|---|---|
| AI-007-1 | Q1–Q3 estaban marcados como pendientes en la checklist. | Alta | Confirmar primera finalización, umbrales y regla mixta. | `spec.md` y checklist. |
| AI-007-2 | Referencias `HU07-RF-06`/`HU07-RF-07` inexistentes. | Media | Corregir a `HU00-*`. | Trazabilidad. |
| AI-007-3 | `SC-010`/`SC-011` sin explicación. | Baja | Documentar como identificadores reservados. | `spec.md`. |
| AI-007-4 | Guard de cliente y degradación ante `403` podrían quedar desencronizados del backend. | Alta | Exigir ruta neutra y vaciado de agregados. | Pruebas de store y componente. |

## Criterios para cerrar el análisis

- Un único `SELECT` alimenta todas las secciones del dashboard.
- El semáforo usa los umbrales canónicos 90 % / 70 %.
- Ningún agregado permanece visible tras un `403`.

Resultado: **CRITERIOS FIJADOS**. La verificación final está en `analyze-final.md`.
