# Análisis final — HU-02 Estado e historial

Fecha: 2026-11-21. Responsable: Nayara. Revisor: José Miguel Sáez Castro.

## Entradas verificadas

`spec.md`, `plan.md`, `tasks.md`, `contracts/ticket-timeline.query.openapi.yaml` y código implementado.

## Registro de hallazgos

| ID | Hallazgo | Severidad | Evidencia | Responsable | Revisor | Estado | Cierre |
|---|---|---|---|---|---|---|---|
| A-002-1 | Referencia `HU02-RF-02` inexistente. | Media | `spec.md` usa `HU00-RF-02` | Nayara | José Miguel | Cerrado | 2026-11-21 |
| A-002-2 | Comentarios internos visibles para el creador. | Alta | `backend/tests/contract/test_ticket_timeline_contract.py`; `frontend/tests/components/TicketTimeline.spec.ts` | Nayara | José Miguel | Cerrado | 2026-11-21 |
| A-002-3 | `append-only` no explicitado. | Media | `data-model.md`, `plan.md`; sin endpoints de edición/borrado | Nayara | José Miguel | Cerrado | 2026-11-21 |

## Cobertura mínima por situación

| Situación | Evidencia | Resultado |
|---|---|---|
| Recorrido habitual | `backend/tests/contract/test_ticket_timeline_contract.py`; `frontend/tests/components/TicketTimeline.spec.ts` | Pasa |
| Caso límite | Línea temporal larga y paginada; `frontend/tests/components/TicketTimeline.information.spec.ts` | Pasa |
| Permisos / estado | `viewer_capabilities` filtra `is_internal` en servidor; `test_ticket_timeline_contract.py` | Pasa |

## Trazabilidad

RF-02.1…RF-02.6 y SC-02.1…SC-02.4 → `contracts/ticket-timeline.query.openapi.yaml` + pruebas anteriores + `tasks.md`.

Resultado: **CONSISTENTE**. Revisión cruzada registrada; sin hallazgos abiertos.
