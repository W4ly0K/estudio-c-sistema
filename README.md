# Sistema de Gestión de Reservas del Estudio C

El repositorio contiene la aplicación web y la API para radicar, revisar y gestionar solicitudes de reserva del Estudio C.

## Expediente de cierre técnico

- [Registro consolidado de pendientes y deuda de continuidad](docs/seguimiento/01-registro-consolidado.md)
- [Informe de cierre técnico de la práctica](docs/seguimiento/02-informe-cierre-tecnico.md)
- [Guía de continuidad institucional](docs/seguimiento/03-guia-continuidad.md)
- [Índice de seguimiento documental (G0)](docs/seguimiento/indice.md)

## Referencias del cierre

El corte documental del 28 de noviembre de 2026 toma como referencias observadas `develop@545a24d` (PR #21) y `origin/main@ddeee6d` (PR #20). El ADR-010 continúa **Propuesto**. El visto bueno para el uso institucional del escudo y la revisión visual completa siguen pendientes.

El PR #20 incorporó la reversión `edffe3d`. Antes de integrar hacia `main`, hay que revisar el árbol resultante porque los cambios revertidos siguen en el historial y pueden quedar fuera del resultado. Véase el [registro del incidente](docs/seguimiento/incidente-r9-3-pr19-main.md#3-advertencia-para-una-futura-integración-de-develop-en-main).
