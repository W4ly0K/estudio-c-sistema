# Informe de cierre técnico de la práctica

Borrador local para revisión · Corte documental: 2026-11-28 · Sistema de Gestión de Reservas del Estudio C

## Resumen ejecutivo

El sistema gestiona solicitudes de reserva del Estudio C desde la radicación y revisión por Staff hasta la reprogramación y entrega. El corte documenta controles de acceso por rol y por dato, reglas de disponibilidad y concurrencia por subespacio, y trazabilidad de estados y enlaces. R9-1 incorporó el anexo del solicitante y la corrección auditada de la entrega. R9-3 incorporó la ampliación visual a la rama de desarrollo. Fuentes: ADR-002, ADR-004, ADR-005, ADR-007, ADR-009 y ADR-012, y bitácora de ampliación §§1–2.

Según lo informado por el responsable, la práctica concluyó, se realizó la sustentación y se entregó el cargo. La transferencia administrativa de cuentas, permisos y activos sigue sin verificar. La referencia técnica de entrega es `develop@545a24d` y la referencia principal observada es `origin/main@ddeee6d`.

## Alcance técnico y evidencia

- **Decisión aprobada.** ADR-009 §2.7 y ADR-008 §2.7 registran la aceptación del 12 de noviembre para las ampliaciones de anexo y corrección de entrega. ADR-012 §2 registra la aceptación de los eventos de auditoría sin transición.
- **Implementación observada.** R9-1 está en el árbol de entrega. `479c60c` es ancestro de `545a24d`. Las rutas están en `backend/src/solicitudes/solicitudes.controller.ts:46,102,114`. El frontend incluye el valor del anexo revisado al aprobar, edición del anexo, historial y corrección de entrega (backend README §14.4 y archivos `Frontend/src/presentacion/acciones-staff.ts:252`, `Frontend/src/DetalleSolicitud.tsx:232` y `Frontend/src/DetalleStaff.tsx:313,407`). El pendiente del lote K en ADR-009 §6, línea 139, se conserva como antecedente.
- **Implementación observada con aprobación institucional pendiente.** R9-3 se integró a develop con el PR #21. El escudo a color aparece en `Frontend/src/App.tsx:44–45` y `Frontend/src/componentes/Encabezado.tsx:82`. ADR-010 conserva el estado **Propuesto**. El registro de autorización para desarrollo en la bitácora de ampliación §7 delimita el alcance al entorno de desarrollo.
- **Diseño propuesto o suspendido.** ADR-011/R9-2 sigue como borrador. R9-4 es una dependencia futura sin diseño en ADR-012 §2.7. El inventario sigue suspendido por DT-1, documentada en ADR-007 §§1 y 2.12.

## Evidencia histórica de pruebas

| Corte y entorno | Resultado | Fuente |
| --- | --- | --- |
| Validación inicial de H1, H3-C | 182 pruebas en 11 suites contra la base desechable. | ADR-012, ficha de implementación. |
| R9-1, `e0bc0d7` | Backend: 1.365 unitarias y 126 e2e. Integración: 212 pruebas en 16 suites contra la base desechable. C1 reportó 849 pruebas frontend, cuatro zonas horarias, verificación de tipos, lint y build conformes. | ADR-012, ficha de implementación y backend README §4.1. |
| H8, `2d2cb54`, 16 de noviembre | Backend: 1.512 pruebas unitarias ejecutadas y aprobadas, más 1 omitida (sin ejecutar). Se reportaron además 138 e2e. I-46: 80 casos en base desechable. | ADR-012, ficha de implementación y §6.1. |
| R9-3 local, 23–24 de noviembre | Frontend `8c6d401`: Vitest 910/910 en 50 archivos, lint y build conformes. Backend: 1.512 pruebas ejecutadas y aprobadas, más 1 omitida (sin ejecutar). Build conforme. | Bitácora de identidad institucional §2. |
| Ampliación R9-3 local, `df27714` | Vitest 939/939 en 54 archivos, lint y build conformes. La revisión manual de V1-C se reportó satisfactoria sin detalle por punto. V1-D y C-13 carecen de revisión visual reportada. | Bitácora de ampliación §§3 y 5. |
| CI #92 posterior al PR #21 | GitHub Actions registra conclusión `success` para el evento `push` en `develop` con SHA `545a24d3ec7cab949354ad251cb829a1058e15ce`. | [GitHub Actions, CI #92](https://github.com/W4ly0K/estudio-c-sistema/actions/runs/46015929253). |

Las cifras corresponden a cortes distintos y pueden solaparse. Durante este ajuste se consultó el resultado existente de CI y no se ejecutaron ni relanzaron pruebas.

## Base principal de demostración

El 23 de noviembre se reportó la aplicación autorizada de H1 (`20261109110000_enlace_anexo`, commit `df4e6e9`) en la base principal de demostración. La bitácora versionada reporta un postcheck de esquema acotado a cinco columnas, once restricciones CHECK validadas, dos exclusiones CA-06 intactas y ninguna migración fallida. Registra precheck reducido y ausencia de respaldo previo verificable. El alcance del reporte permite registrar la aplicación como **reportada**. La verificación integral, la compatibilidad operativa y el despliegue institucional quedan sin confirmar. Fuentes: `docs/seguimiento/bitacora-r9-3-identidad-institucional.md` §5, líneas 71–74, backend README §§2.1 y 14.4 y ADR-012 §6.1.

## Incidente de integración y estado de entrega

| Hito | Evidencia |
| --- | --- |
| PR #19 | `29f6132` incorporó en main cambios cuyo destino autorizado según el registro era develop. |
| PR #20 | `edffe3d` anuló los cambios y `ddeee6d` integró la reversión. La comparación de árboles confirma que `origin/main@ddeee6d` coincide con `860bfbf`, primer padre del PR #19. El historial conserva `274e734` como ancestro. |
| PR #21 | `545a24d` acredita la integración posterior en develop. El incidente en `docs/seguimiento/incidente-r9-3-pr19-main.md` §§1–4 sigue siendo el registro histórico y este informe añade su desenlace. |

## Estado final de desarrollo y conclusión

El resultado entregado es un corte de desarrollo integrado en `develop`. El CI #92 acredita el resultado del workflow de comprobación y compilación para ese commit. Un despliegue institucional requiere evidencia del entorno operativo, las versiones efectivas y su compatibilidad, la prueba manual en navegador, la custodia de los accesos y las autorizaciones aplicables. Continúan pendientes la aprobación del escudo y la revisión visual integral.

Se documenta el cierre técnico de la práctica con el alcance implementado, los resultados históricos y las condiciones que recibe el próximo responsable. La aceptación institucional del sistema y la transferencia administrativa quedan pendientes de evidencia. La resolución de la deuda técnica y la habilitación operativa corresponden a la continuidad institucional.

El [registro consolidado](01-registro-consolidado.md) detalla los asuntos abiertos. La [guía de continuidad](03-guia-continuidad.md) documenta custodia, evidencias y recuperación.
