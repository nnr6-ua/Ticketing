# Análisis inicial — HU-05 Cambio de estado y resolución

Fecha: 2026-11-02 (pre-implementación). Responsable: José Miguel Sáez Castro. Revisor: Nayara.

## Alcance

RF-05.1…RF-05.8 y SC-05.1…SC-05.10: máquina de estados, resolución obligatoria y comentarios internos.

## Entradas

- `spec.md`, `plan.md`, `tasks.md`, `checklists/requirements.md`.
- `contracts/ticket-workflow.openapi.yaml`.
- Dependencias: HU-02 (línea temporal) y HU-07 (hito de primera finalización).

## Riesgos detectados antes de implementar

| ID | Riesgo o duda | Criticidad | Cómo se resolverá | Evidencia esperada |
|---|---|---|---|---|
| AI-005-1 | `HU05-RF-02.1` no existía en el núcleo. | Media | Corregir a `HU00-RF-02.1`. | Trazabilidad. |
| AI-005-2 | Contrato citaba `HU03-RF-005`. | Media | Corregir a `HU03-RF-010`. | Contrato y spec. |
| AI-005-3 | Medición p95 sin fecha/entorno. | Baja | Completar `quickstart.md` y cerrar T072. | 24,09 ms documentados. |

## Criterios para cerrar el análisis

- Estado y entrada de resolución se escriben en una sola transacción.
- La resolución es inmutable y append-only.
- Solo el técnico asignado puede transicionar.

Resultado: **CRITERIOS FIJADOS**. La verificación final está en `analyze-final.md`.
