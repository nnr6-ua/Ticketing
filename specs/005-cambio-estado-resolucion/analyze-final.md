# Análisis final — HU-05 Cambio de estado y resolución

Fecha: 2026-11-21. Responsable: José Miguel Sáez Castro. Revisor: Nayara.

## Entradas verificadas

`spec.md`, `plan.md`, `tasks.md`, `contracts/ticket-workflow.openapi.yaml` y código implementado.

## Registro de hallazgos

| ID | Hallazgo | Severidad | Evidencia | Responsable | Revisor | Estado | Cierre |
|---|---|---|---|---|---|---|---|
| A-005-1 | `HU05-RF-02.1` inexistente. | Media | `spec.md` usa `HU00-RF-02.1` | José Miguel | Nayara | Cerrado | 2026-11-21 |
| A-005-2 | Contrato citaba `HU03-RF-005`. | Media | `contracts/ticket-workflow.openapi.yaml` usa `HU03-RF-010` | José Miguel | Nayara | Cerrado | 2026-11-21 |
| A-005-3 | p95 sin fecha/entorno y T072 abierta. | Baja | `quickstart.md` con 24,09 ms; T072 marcada | José Miguel | Nayara | Cerrado | 2026-11-21 |

## Cobertura mínima por situación

| Situación | Evidencia | Resultado |
|---|---|---|
| Recorrido habitual | `backend/tests/integration/test_ticket_status_transitions.py`; `frontend/tests/components/TicketWorkflowPanel.spec.ts` | Pasa |
| Caso límite | Matriz 5×5 y reapertura; `backend/tests/unit/test_ticket_state_machine.py` | Pasa |
| Permisos / estado | `backend/tests/integration/test_ticket_concurrency.py`; `frontend/tests/components/ResolutionForm.spec.ts`, `InternalCommentForm.spec.ts` | Pasa |

## Trazabilidad

RF-05.1…RF-05.8 y SC-05.1…SC-05.10 → `contracts/ticket-workflow.openapi.yaml` + pruebas anteriores + `tasks.md`.

Resultado: **CONSISTENTE**. Revisión cruzada registrada; sin hallazgos abiertos.
