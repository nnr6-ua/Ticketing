# Matriz de validación por situaciones

Fecha: 2026-11-21. Reglas: cada historia cubre recorrido habitual, caso límite y permisos/estado. La revisión es cruzada: Nayara revisa HU-04…HU-07 y José Miguel revisa HU-01…HU-03 y HU-08.

| Historia | 1. Recorrido habitual | 2. Caso límite | 3. Permisos / estado | Responsable | Revisor | Resultado |
|---|---|---|---|---|---|---|
| HU-01 | Crear ticket y ver referencia: `test_ticket_creation_contract.py`, `TicketForm.spec.ts` | Adjunto parcial → `422` sin crear: mismo contrato + `AttachmentField.spec.ts` | Creador desde JWT: `backend/app/api/deps.py:35-71` | Nayara | José Miguel | Pasa |
| HU-02 | Ver estado y timeline: `test_ticket_timeline_contract.py`, `TicketTimeline.spec.ts` | Timeline larga, paginada y append-only: `TicketTimeline.information.spec.ts` | Comentarios internos filtrados en servidor: contrato y componente | Nayara | José Miguel | Pasa |
| HU-03 | Pedir/responder información: `test_ticket_information.py`, `InformationRequestForm.spec.ts`, `InformationResponseForm.spec.ts` | Recordatorio 48 h sin SMTP: misma integración y `notifications.spec.ts` | Vuelta a «En progreso» sin responsable → cola colectiva | Nayara | José Miguel | Pasa |
| HU-04 | Cola propia + colectiva ordenada: `test_work_queue_contract.py`, `WorkQueueTable.spec.ts` | DST y SLA corto: `test_sla.py:159-209`, `WorkQueueStates.spec.ts` | Otros técnicos invisibles; sesión caducada: `test_work_queue_api.py`, `workQueue.store.spec.ts` | José Miguel | Nayara | Pasa / excepción manual |
| HU-05 | Transición y solución obligatoria: `test_ticket_status_transitions.py`, `TicketWorkflowPanel.spec.ts` | Matriz 5×5 y reapertura: `test_ticket_state_machine.py` | Concurrencia y permisos: `test_ticket_concurrency.py`, `ResolutionForm.spec.ts` | José Miguel | Nayara | Pasa |
| HU-06 | Reasignar/escalar con campana: `test_ticket_reassignment.py`, `test_ticket_escalation.py` | Replay idéntico y auto-reasignación: `test_assignee_change_immutability.py` | Permisos y concurrencia: `test_assignee_change_permissions.py`, `test_assignee_change_concurrency.py` | José Miguel | Nayara | Pasa |
| HU-07 | Matriz y totales: `test_sla_dashboard.py`, `SlaDashboardPage.spec.ts` | Filtros, umbrales exactos y atribución: `test_sla_dashboard_filters.py`, `test_sla_dashboard_math.py` | Guard + `403` sin agregados: `router/index.ts:84-89`, `slaDashboard.ts:315-323`, `SlaDashboardAccess.spec.ts`, `SlaDashboardAccessibility.spec.ts` | José Miguel | Nayara | Pasa |
| HU-08 | Configurar catálogos y matriz: `test_admin_sla_matrix.py`, `AdminConfigurationPage.spec.ts` | `422` todo-o-nada y SLA histórico: mismo integration + `PriorityTable.spec.ts` | Permisos de administración y estado guardado: `adminConfiguration.spec.ts` | Nayara | José Miguel | Pasa |

## Cierre global

- Suite frontend: `npm test` → 55 ficheros, 395 tests OK (18,77 s).
- Build frontend: `npm run build` OK.
- Suite backend: `pytest -q --tb=short` → 599 passed, 22 skipped, 1 failed en 229,15 s.
- Único fallo: `test_information_commands_and_my_tickets_p95` con `0.4194674370000939 < 0.3` bajo carga; aislado pasa en 2,74 s. Registro en `docs/memoria.md` §10.3.
- PostgreSQL (22 tests) no ejecutados por ausencia de `TEST_DATABASE_URL`; detalle en `docs/memoria.md` §10.4.

Resultado: las tres situaciones están cubiertas en las 8 historias. La única excepción de ejecución continua es la verificación manual V-01…V-22 de HU-04, documentada y aceptada como limitación de entorno.
