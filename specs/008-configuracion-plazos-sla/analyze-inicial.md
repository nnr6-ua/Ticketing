# Análisis inicial — HU-08 Configuración de plazos SLA

Fecha: 2026-11-15 (pre-implementación). Responsable: Nayara. Revisor: José Miguel Sáez Castro.

## Alcance

RF-08.1…RF-08.8 y SC-08.1…SC-08.6: catálogo, matriz, exclusiones, historial y no retroactividad.

## Entradas

- `spec.md`, `plan.md`, `tasks.md`, `checklists/requirements.md`.
- `contracts/admin-configuration.openapi.yaml` y `contracts/frontend-components.md`.
- Dependencias: HU-01 (valores por defecto) y HU-07 (cálculo del cumplimiento).

## Riesgos detectados antes de implementar

| ID | Riesgo o duda | Criticidad | Cómo se resolverá | Evidencia esperada |
|---|---|---|---|---|
| AI-008-1 | Catálogo y matriz podían interpretarse como retroactivos. | Alta | Congelar `sla_version` en el ticket. | Pruebas de no retroactividad. |
| AI-008-2 | Exclusiones inválidas sin código HTTP fijo. | Media | `422` con detalle por fila y todo-o-nada. | Contrato y pruebas. |
| AI-008-3 | Horarios podían interpretarse con festivos. | Media | SLA 24/7 sin calendario laboral. | `spec.md` y reglas HU-00. |

## Criterios para cerrar el análisis

- Los cambios solo afectan a tickets nuevos.
- Solo el rol administrador puede configurar.
- El historial registra autor, fecha y valores anteriores/nuevos.

Resultado: **CRITERIOS FIJADOS**. La verificación final está en `analyze-final.md`.
