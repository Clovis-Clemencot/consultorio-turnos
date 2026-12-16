# Project Charter (borrador)

**Proyecto:** Consultorio Turnos
**Responsable:** Clovis Claudio Clemencot
**Objetivo:** ordenar los turnos y la caja de un consultorio en una app de escritorio.

## Alcance del MVP
- Login con dos roles: administrador y recepción.
- Alta, baja, modificación y consulta de pacientes y de turnos.
- Regla de negocio: no permitir turnos superpuestos; seña entre un mínimo y el precio total.
- Caja: registro de cobros y total del día.
- Base SQLite.

## Fuera de alcance
Pagos online, envío de mensajes, versión web o móvil.

## EDT / WBS
1. Gestión: charter, presupuesto, tablero
2. Análisis y diseño: requerimientos Gherkin, maquetados, diagrama E/P/S
3. Desarrollo: base de datos, login, pacientes, turnos, caja
4. Calidad: casos de prueba, reporte de bugs
5. Entrega: build Release, README, video de defensa
