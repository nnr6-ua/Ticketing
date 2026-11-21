# Análisis inicial — HU-03 Petición de información

Fecha: 2026-11-13 (pre-implementación). Responsable: Nayara. Revisor: José Miguel Sáez Castro.

## Alcance

RF-03.1…RF-03.10 y SC-03.1…SC-03.5: petición, recordatorio de 48 h, respuesta y devolución a la cola colectiva.

## Entradas

- `spec.md`, `plan.md`, `tasks.md`, `checklists/requirements.md`.
- `contracts/ticket-information.openapi.yaml`.
- Dependencias: HU-01/HU-02 (creador) y HU-04/HU-05 (técnico).

## Riesgos detectados antes de implementar

| ID | Riesgo o duda | Criticidad | Cómo se resolverá | Evidencia esperada |
|---|---|---|---|---|
| AI-003-1 | Recordatorio de 48 h apuntaba a requisito inexistente. | Media | Usar `HU03-RF-010`. | Matriz de trazabilidad. |
| AI-003-2 | Aviso mezclaba campana con correo. | Alta | Solo notificación en aplicación. | Reglas HU-00 y pruebas. |
| AI-003-3 | No quedaba clara la vuelta a cola colectiva. | Alta | `en_progreso` sin responsable. | `spec.md`, contrato y pruebas HU-04. |

## Criterios para cerrar el análisis

- Solo el técnico asignado puede solicitar información; solo el creador puede responder.
- La respuesta escribe en la línea temporal y devuelve el ticket a la cola colectiva.
- No se introduce SMTP.

Resultado: **CRITERIOS FIJADOS**. La verificación final está en `analyze-final.md`.
