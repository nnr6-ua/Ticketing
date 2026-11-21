# Matriz global de trazabilidad

Fecha: 2026-11-21. Alcance: HU-01…HU-08. Responsables de revisión: Nayara (lector de José Miguel) y José Miguel Sáez Castro (lector de Nayara).

| Historia | Responsable | Revisor | Requisitos | Contratos | Tareas | Código / rutas | Pruebas | Hallazgos | Estado |
|---|---|---|---|---|---|---|---|---|---|
| HU-01 | Nayara | José Miguel | RF-01.1…RF-01.7, SC-01.1…SC-01.5 | `001/contracts/openapi.yaml` | 80/80 | `tickets.py`, servicios de creación, `TicketForm.vue`, `AttachmentField.vue` | `test_ticket_creation_contract.py`, `TicketForm.spec.ts`, `AttachmentField.spec.ts` | 4/4 cerrados | Convergida |
| HU-02 | Nayara | José Miguel | RF-02.1…RF-02.6, SC-02.1…SC-02.4 | `ticket-timeline.query.openapi.yaml` | 33/33 | consulta de estado/timeline, filtro `is_internal` | `test_ticket_timeline_contract.py`, `TicketTimeline.spec.ts`, `TicketTimeline.information.spec.ts` | 3/3 cerrados | Convergida |
| HU-03 | Nayara | José Miguel | RF-03.1…RF-03.10, SC-03.1…SC-03.5 | `ticket-information.openapi.yaml` | 65/65 | comandos de información, campana, vuelta a cola colectiva | `test_ticket_information.py`, `InformationRequestForm.spec.ts`, `InformationResponseForm.spec.ts`, `notifications.spec.ts` | 3/3 cerrados | Convergida |
| HU-04 | José Miguel | Nayara | HU04-RF-001…043, HU04-SC-001…013 | `work-queue.openapi.yaml` | 105/110 | endpoint, store y componentes de cola | `test_work_queue_contract.py`, `test_work_queue_api.py`, `test_sla.py:159-209`, `WorkQueueTable.spec.ts`, `WorkQueueStates.spec.ts`, `workQueue.store.spec.ts` | 5/5 cerrados; excepción manual | Convergida con excepción |
| HU-05 | José Miguel | Nayara | RF-05.1…RF-05.8, SC-05.1…SC-05.10 | `ticket-workflow.openapi.yaml` | 79/79 | panel de trabajo, máquina de estados, resolución | `test_ticket_status_transitions.py`, `test_ticket_state_machine.py`, `test_ticket_concurrency.py`, `TicketWorkflowPanel.spec.ts`, `ResolutionForm.spec.ts` | 3/3 cerrados | Convergida |
| HU-06 | José Miguel | Nayara | RF-06.1…RF-06.8, SC-06.1…SC-06.6 | `assignee-change.openapi.yaml`, `frontend-components.md` | 127/127 | reasignación, escalado e inmutabilidad | `test_ticket_reassignment.py`, `test_ticket_escalation.py`, `test_assignee_change_immutability.py`, `test_assignee_change_permissions.py`, `test_assignee_change_concurrency.py` | 3/3 cerrados | Convergida |
| HU-07 | José Miguel | Nayara | HU07-RF-001…052, HU07-SC-001…009 | `sla-dashboard.openapi.yaml`, `frontend-components.md` | 96/96 | `slaDashboard.ts`, guard de ruta, cálculo de agregados | `test_sla_dashboard.py`, `test_sla_dashboard_permissions.py`, `test_sla_dashboard_filters.py`, `test_sla_dashboard_math.py`, `SlaDashboard*.spec.ts`, `slaDashboard.spec.ts` | 6/6 cerrados | Convergida |
| HU-08 | Nayara | José Miguel | RF-08.1…RF-08.8, SC-08.1…SC-08.6 | `admin-configuration.openapi.yaml`, `frontend-components.md` | 150/150 | catálogos, matriz SLA, no retroactividad | `test_admin_sla_matrix.py`, `test_sla_non_retroactivity.py`, `AdminConfigurationPage.spec.ts`, `PriorityTable.spec.ts`, `adminConfiguration.spec.ts` | 3/3 cerrados | Convergida |

## Reglas transversales rastreadas

| Regla | Fuente | Consumida por | Evidencia |
|---|---|---|---|
| SLA 24/7 sin festivos | `000/spec.md:200` | HU-04, HU-07, HU-08 | `test_sla.py`, `test_sla_dashboard_math.py` |
| Primera finalización | `000/spec.md:80,131`; `007/spec.md:27` | HU-05, HU-07 | `test_ticket_state_machine.py`, `test_sla_dashboard_math.py` |
| Umbrales fijos | `000/spec.md:83,134`; `007/spec.md:279-290` | HU-07 | `test_sla_dashboard_math.py` |
| Sin SMTP | `000/spec.md:41,115,145` | HU-03, HU-06 | `notifications.spec.ts` |
| Cola colectiva acotada | `000/spec.md:50,119`; `004/spec.md:130,184` | HU-03, HU-04 | `test_ticket_information.py`, `test_work_queue_contract.py` |
| Rol solo cosmético en frontend | `000/contracts/api-conventions.md` | HU-01…HU-08 | `backend/app/api/deps.py:35-71` |

Totales: **735/740 tareas cerradas** (99,3 %); 5 abiertas por excepción de entorno en HU-04. 30 hallazgos de analyze_final cerrados y 1 excepción documentada.
