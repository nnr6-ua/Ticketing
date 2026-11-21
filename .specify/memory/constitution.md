# Constitución de Ticketing

<!--
  Documento ratificado y FUENTE ÚNICA DE VERDAD de la constitución del proyecto.
  El texto de los cinco principios rectores es el aportado originalmente para la
  entrega y fue restaurado el 2026-11-21 tras una divergencia histórica con el
  perfil operativo. `CONSTITUTION.md` (raíz) y `.opencode/constitution.md` son
  resúmenes informativos. Ante cualquier discrepancia prevalece este fichero.
-->

## Principios rectores

1. **Simplicidad ante todo**: ante dos soluciones, siempre la más simple. Es una versión 1; nada de complejidad anticipada.

2. **Idioma y mercado**: todo el producto en español de España. Moneda, si es necesaria: euro.

3. **Cero alcance fantasma**: NO implementar ninguna funcionalidad que no esté escrita en la spec. Si surge una idea nueva, se propone, no se construye.

4. **Verificable por una persona no técnica**: cada criterio de éxito debe poder comprobarse usando la app, sin leer código.

5. **Datos del usuario con respeto**: pedir solo lo imprescindible. No introducir claves ni secretos en el código.

## Desglose operativo derivado

Las siguientes concreciones son una forma de cumplir los cinco principios anteriores; **no los sustituyen ni los renombran**. Si hubiera conflicto, prevalecen los principios rectores.

- **Arquitectura y stack**: backend FastAPI, SQLAlchemy 2, Alembic y PostgreSQL; frontend Vue 3, TypeScript, Vite, Pinia y Tailwind CSS; dirección `api → services → models/db` y endpoints que solo orquestan. Se reutilizan JWT, cliente HTTP, errores y componentes existentes.
- **Modelo de datos e historial**: cambios aditivos y compatibles hacia atrás mediante Alembic con `upgrade()`/`downgrade()` verificables; histórico de negocio relevante `append-only` e inmutable.
- **Seguridad y visibilidad**: identidad exclusivamente del JWT Bearer; autorización real en servidor y mínimo privilegio por rol/asignación; datos internos nunca se envían a quien no puede verlos; secretos solo por variables de entorno; texto plano, sin `v-html` con contenido de usuario.
- **Contratos y pruebas**: contratos HTTP y de componentes antes de implementar; pruebas ejecutables de estados, permisos, visibilidad, atomicidad, concurrencia, idempotencia y códigos de error; concurrencia real sobre PostgreSQL y funcionales sobre SQLite.
- **Interfaz y trazabilidad**: interfaz y mensajes en es-ES, fechas almacenadas en UTC y mostradas en `Europe/Madrid`; línea temporal con autor, fecha, estado anterior y estado nuevo; accesibilidad WCAG 2.1 AA, responsive, navegación por teclado y lectores de pantalla.

## Restricciones adicionales

- **Base de datos**: PostgreSQL en desarrollo y producción; SQLite solo para pruebas locales mediante la abstracción de sesión existente.
- **Formato de error**: `{"detail": {"code": "...", "message": "..."}}`, con mensajes comprensibles en español y códigos estables en `snake_case`.
- **Compatibilidad de cliente**: cuando el cliente compilado solo expone GET y POST, los comandos se modelan como recursos POST; no se añaden PATCH, PUT o DELETE sin actualizar y verificar el cliente.
- **Rendimiento**: lecturas y comandos con p95 inferior a 300 ms de servidor para el volumen previsto de la mesa de ayuda; el historial se pagina.
- **Accesibilidad**: contraste AA, foco visible, etiquetas asociadas, `role="alert"`/`aria-live` para mensajes dinámicos y navegación por teclado.

## Flujo de desarrollo y puertas de calidad

1. Cada funcionalidad pasa por especificación (`spec.md`), plan (`plan.md`) y desglose de tareas (`tasks.md`) antes de implementarse.
2. El *Constitution Check* del plan se evalúa antes de la Fase 0 y se reevalúa tras el diseño de la Fase 1. Una violación bloquea el avance salvo que se documente en `Complexity Tracking` con justificación aprobada.
3. El análisis de consistencia es de solo lectura; cualquier remediación se propone y se aprueba antes de aplicarse.
4. Antes de fusionar: suites de backend y frontend en verde, migraciones `upgrade`/`downgrade` verificadas y revisiones de accesibilidad y visibilidad de datos internos.
5. La revisión de código verifica explícitamente los cinco principios rectores y el desglose operativo derivado.

## Gobernanza

Esta constitución prevalece sobre cualquier otra práctica o convención del repositorio. Las enmiendas requieren propuesta documentada con motivación, impacto, plan de migración y aprobación; se versionan con semver (MAYOR por cambios incompatibles, MENOR por nuevos principios o restricciones, PARCHE por aclaraciones) y actualizan la fecha de última enmienda. Todo cambio incompatible incluye plan de migración. El cumplimiento se verifica en cada revisión; una violación no justificada bloquea la fusión.

**Version**: 1.0.0 | **Ratified**: 2026-11-02 | **Last Amended**: 2026-11-21
