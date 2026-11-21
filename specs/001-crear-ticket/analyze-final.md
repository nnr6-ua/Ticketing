# Análisis final — HU-01 Crear ticket

Fecha: 2026-11-21. Responsable: Nayara. Revisor: José Miguel Sáez Castro.

## Entradas verificadas

`spec.md`, `plan.md`, `tasks.md`, `contracts/openapi.yaml` y código implementado.

## Registro de hallazgos

| ID | Hallazgo | Severidad | Evidencia | Responsable | Revisor | Estado | Cierre |
|---|---|---|---|---|---|---|---|
| A-001-1 | Categoría/prioridad ambiguas. | Media | `spec.md` Clarifications; `contracts/openapi.yaml` | Nayara | José Miguel | Cerrado | 2026-11-21 |
| A-001-2 | Referencia a correo electrónico. | Alta | Regla HU-00 de notificaciones; sin SMTP en `specs/000/spec.md` | Nayara | José Miguel | Cerrado | 2026-11-21 |
| A-001-3 | Adjuntos parciales. | Alta | `backend/tests/contract/test_ticket_creation_contract.py`; `frontend/tests/components/AttachmentField.spec.ts` | Nayara | José Miguel | Cerrado | 2026-11-21 |
| A-001-4 | Constitution Check resumido. | Media | `plan.md` con cinco principios rectores y desglose derivado | Nayara | José Miguel | Cerrado | 2026-11-21 |

## Cobertura mínima por situación

| Situación | Evidencia | Resultado |
|---|---|---|
| Recorrido habitual | `backend/tests/integration/test_ticket_creation.py`; `frontend/tests/components/TicketForm.spec.ts` | Pasa |
| Caso límite | `backend/tests/contract/test_ticket_creation_contract.py` (todo-o-nada, `422`); `AttachmentField.spec.ts` | Pasa |
| Permisos / estado | Creador obtenido del JWT en `backend/app/api/deps.py`; `backend/tests/contract/test_ticket_creation_contract.py` | Pasa |

## Trazabilidad

RF-01.1…RF-01.7 y SC-01.1…SC-01.5 → `contracts/openapi.yaml` + pruebas anteriores + tareas T001… de `tasks.md`.

Resultado: **CONSISTENTE**. Revisión cruzada registrada; sin hallazgos abiertos.
