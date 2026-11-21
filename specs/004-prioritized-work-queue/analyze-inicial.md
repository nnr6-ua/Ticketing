# Análisis inicial — HU-04 Cola priorizada

Fecha: 2026-10-29 (pre-implementación). Responsable: José Miguel Sáez Castro. Revisor: Nayara.

## Alcance

RF-04.1…RF-04.8 y SC-04.1…SC-04.8: cola del técnico, orden, filtros, paginación, actualización y tiempos de respuesta.

## Entradas

- `spec.md`, `plan.md`, `tasks.md`, `checklists/requirements.md`.
- `contracts/work-queue.openapi.yaml`.
- Dependencias: HU-03 (cola colectiva) y HU-05/HU-06 (cambios de estado y responsable).

## Riesgos detectados antes de implementar

| ID | Riesgo o duda | Criticidad | Cómo se resolverá | Evidencia esperada |
|---|---|---|---|---|
| AI-004-1 | Spec describía solo tickets propios, pero el código incluía cola colectiva. | Alta | Documentar cola propia + `assignee_id IS NULL AND en_progreso`. | Spec, contrato y pruebas. |
| AI-004-2 | Contrato decía «exclusivamente tickets cuyo responsable…». | Alta | Actualizar descripción del OpenAPI. | `work-queue.openapi.yaml`. |
| AI-004-3 | Constitution Check resumido y sin re-check. | Media | Usar cinco principios canónicos y añadir post-diseño. | `plan.md`. |
| AI-004-4 | Escenarios V-01…V-22 y PostgreSQL quedaban sujetos a entorno. | Media | Registrar evidencia o excepción documentada. | `quickstart.md` y memoria. |

## Criterios para cerrar el análisis

- La visibilidad es propia salvo la excepción colectiva de HU-03.
- El orden no depende del componente frontend.
- El cambio de hora no altera la diferencia real de segundos.

Resultado: **CRITERIOS FIJADOS**. La verificación final está en `analyze-final.md`.
