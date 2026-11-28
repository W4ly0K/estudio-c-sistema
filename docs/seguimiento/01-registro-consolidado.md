# Registro consolidado de pendientes y deuda de continuidad

Borrador local para revisión · Corte documental: 2026-11-28 · Sistema de Gestión de Reservas del Estudio C

Referencias del clon: `develop@545a24d` (PR #21) y `origin/main@ddeee6d` (PR #20). La rama local `main` apunta a `bc079ff`.

**Lectura de estados.** Una decisión aprobada tiene aceptación registrada y alcance explícito. Una implementación observada se constató en el árbol o historial Git. Una prueba ejecutada directamente exige evidencia de esa ejecución. Un resultado reportado se atribuye a su fuente histórica. Este ajuste consultó evidencia existente. Un diseño propuesto conserva su estado documental. Un dato no verificado requiere evidencia adicional.

## Prioridad documental para el traspaso

| Asunto | Estado y fuente | Evidencia de cierre o custodia |
| --- | --- | --- |
| Custodia y accesos | Titularidad individual de Git y del Proyecto reportada en `docs/seguimiento/README.md` §7, líneas 79–82. Accesos efectivos sin verificar. | La institución identifica custodio y suplente de GitHub, Proyecto documental, Supabase principal y desechable, Google OAuth y alojamiento si existe. Registrar acceso y recuperación por canales institucionales. |
| H1 en base principal de demostración | Aplicación y autorización del responsable **reportadas** para el 23 de noviembre. Postcheck de alcance reducido a lo que enumera la bitácora: cinco columnas, once CHECK validados, dos exclusiones CA-06 intactas y ninguna migración fallida. La fuente denomina reducido al **precheck** y registra ausencia de respaldo previo verificable. `docs/seguimiento/bitacora-r9-3-identidad-institucional.md` §5, líneas 71–73. | Mantener el estado «aplicación reportada, verificación integral pendiente». Solicitar constancia autorizada del entorno, historial y checksum instalados, restricciones y recuperación. Registrar la desviación. La fecha de la bitácora complementa el estado anterior de `backend/README.md` §2.1 y ADR-012 §6.1. |
| PR #19, #20 y #21 | PR #19 entró en main mediante `29f6132` y `edffe3d` lo revirtió y PR #20 incorporó la reversión en `ddeee6d`. PR #21 incorporó R9-3 en develop en `545a24d`. El estado de integración pendiente en el incidente, línea 8, queda actualizado aquí por el hecho posterior. | Conservar la cronología. Antes de una futura integración autorizada, revisar el árbol resultante y la disposición de la reversión según `docs/seguimiento/incidente-r9-3-pr19-main.md` §3. |
| Compatibilidad y operación | Código R9-1 presente, matriz y prueba manual con navegador sin verificar. Despliegue institucional sin evidencia en el corte. `backend/README.md` §14.4 y `Frontend/README.md` §10. | Identificar versiones efectivas de esquema, API y UI. Si se autoriza una fase operativa, el responsable registra compatibilidad y resultados manuales por entorno. |
| R9-3, escudo y revisión visual | Implementación observada en `develop` y ADR-010 **Propuesto**. Visto bueno de Comunicaciones, preguntas 14 y 15, escudo en una tinta y revisión completa pendientes. `docs/adr/ADR-010-identidad-visual-institucional.md` §§3 y 6 y bitácora de ampliación §§3–7. | Obtener decisión institucional sobre el escudo y consignar revisión a 320, 768 y 1280 px y zoom al 200 %. Los resultados reportados de V1-C y Vitest se conservan con su alcance. |
| Trazabilidad documental | Los maestros de seguimiento figuran como pendientes de publicación en `docs/seguimiento/indice.md` §1. Copias externas sin verificar. | Identificar custodio y versión en Git. Verificar copias solo si una publicación se autoriza según G0 §§5–7. |

## Controles y riesgos que recibe el próximo responsable

| Riesgo | Control existente y evidencia | Estado para continuidad |
| --- | --- | --- |
| Autorización por dato (IDOR) | El servicio incorpora `filtroDeAcceso(usuario)` en el filtro de consulta (`backend/src/solicitudes/solicitudes.service.ts:527,1091`). ADR-002 §§2–3 documenta proyecciones por rol, respuesta uniforme para radicados ajenos e inexistentes y evidencia histórica de regresión. | Control implementado en el árbol observado. La versión y las políticas efectivas de un eventual entorno institucional están por verificar. |
| Concurrencia CA-06 | Dos exclusiones parciales por subespacio en `backend/prisma/migrations/20261028120000_ca06_edicion_postproduccion/migration.sql:27,34` y ADR-004 §3 y ADR-007 §§2.2 y 4 registran evidencia histórica. El postcheck de H1 reporta que ambas seguían intactas. | Control implementado en las migraciones. Su instalación y comportamiento efectivos en un eventual entorno institucional requieren confirmación. |
| Integridad de `Log_Auditoria` | ADR-012 §§2.3–2.5 documenta restricciones de consistencia y escritura atómica de los eventos. H1 versiona los CHECK de enlaces en `backend/prisma/migrations/20261109110000_enlace_anexo/migration.sql:60–98`. | **D5 es deuda documentada:** la inmutabilidad del log en el motor sigue fuera del alcance del ADR-012 (§4). Los privilegios efectivos de la base principal están por verificar. |
| Módulos suspendidos por DT-1 | ADR-007 §§1 y 2.12 mantiene fuera del alcance el inventario (`Recurso` y `Solicitud_Recurso`). Subespacios y recursos tienen alcances distintos. ADR-012 §2.5 mantiene esta decisión. | Suspensión documentada. La presencia de modelos históricos en el repositorio no acredita operación del módulo. |

## Deuda y propuestas para continuidad institucional

| Asunto | Situación registrada |
| --- | --- |
| R9-2 y ADR-011 | Notificaciones por correo. **Borrador**, sin aceptación posterior localizada. Índice G0 línea 55 y ADR-012 §§3 y 8. |
| R9-4 | Tablero de estadísticas, dependencia futura sin diseño aprobado en la evidencia consultada. ADR-012 §2.7 y ADR-010 §2.8 C-11. |
| Longitud de enlaces y Unicode | Discrepancia observada entre UTF-16 en `Frontend/src/presentacion/enlace.ts:22` y puntos de código en `backend/src/common/validadores/enlace-seguro.decorator.ts:38–42`. Los casos U+0000 y sustitutos aislados siguen sin medir. ADR-012 §6.1 y frontend README §10. |
| Fase 7 | DA-2 (proyección y visualización de ajustes), texto informativo de T10 y retiro por Staff fuera de alcance. ADR-007 §§2.9 y 6. T10 designa «No atendida». |
| Recursos visuales y archivo histórico | Revisión de dos SVG y depuración del índice histórico. Bitácora de ampliación §6 e índice G0 §3. |

Estas filas preservan decisiones y evidencia para el sucesor. Su resolución técnica corresponde a la continuidad institucional.
