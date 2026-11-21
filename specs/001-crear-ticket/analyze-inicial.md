# Análisis inicial — HU-01 Crear ticket

Fecha: 2026-10-29 (pre-implementación). Responsable: Nayara. Revisor: José Miguel Sáez Castro.

## Alcance

RF-01.1…RF-01.7 y SC-01.1…SC-01.5: alta de ticket, categoría sugerida, prioridad editable, adjuntos y confirmación.

## Entradas

- `spec.md`, `plan.md`, `tasks.md`, `checklists/requirements.md`.
- `contracts/openapi.yaml`.
- Dependencias: `specs/000-helpdesk-ticketing/spec.md` y HU-08 para la versión SLA vigente.

## Riesgos detectados antes de implementar

| ID | Riesgo o duda | Criticidad | Cómo se resolverá | Evidencia esperada |
|---|---|---|---|---|
| AI-001-1 | «Categoría y prioridad sugeridas» no aclara si la categoría se puede editar. | Media | Fijar categoría por keywords y prioridad editable. | `spec.md` y `contracts/openapi.yaml`. |
| AI-001-2 | Una referencia a correo electrónico podía reintroducir SMTP. | Alta | Notificaciones solo en aplicación. | `spec.md` y reglas de HU-00. |
| AI-001-3 | Adjuntos parciales podían dejar ticket creado sin archivos. | Alta | Todo-o-nada con `422`. | Pruebas de contrato e integración. |
| AI-001-4 | Constitution Check con numeración resumida. | Media | Revisar contra los cinco principios canónicos. | `plan.md` inicial y post-diseño. |

## Criterios para cerrar el análisis

- Cada RF/SC tiene contrato, tarea y prueba asociada.
- No queda `[NEEDS CLARIFICATION]` en la spec.
- La creación congela `sla_version` y usa identidad del JWT.

Resultado: **CRITERIOS FIJADOS**. La verificación final está en `analyze-final.md`.
