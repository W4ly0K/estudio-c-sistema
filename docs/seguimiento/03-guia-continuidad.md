# Guía de continuidad institucional

Borrador local para revisión · Corte documental: 2026-11-28 · Sistema de Gestión de Reservas del Estudio C

## Punto de partida

| Referencia | Uso |
| --- | --- |
| `develop@545a24d`, PR #21 | Referencia de desarrollo entregada. Incluye la ampliación visual de R9-3. |
| `origin/main@ddeee6d`, PR #20 | Referencia principal observada en el clon. El árbol coincide con el anterior al PR #19. La rama local `main@bc079ff` es otra referencia. |
| `Frontend/README.md` §§4–10 | Contrato, sesión, fechas, vistas y pendientes del frontend. |
| `backend/README.md` §§2.1, 4.1, 5 y 14 | Esquema, separación de entornos, autorización y contratos de anexo y entrega. |
| `docs/adr/` y `docs/seguimiento/indice.md` | Decisiones y trazabilidad. Consultar el estado y la fecha de cada registro. ADR-010 está **Propuesto** y ADR-011 sigue como borrador. |

## Orientación para el próximo responsable

1. **Identificar el corte recibido.** Ejecutar lecturas locales como `git --no-optional-locks status --short --branch`, `git branch -vv` y `git log -1 --oneline develop` y repetir esta última consulta para `origin/main`. Comparar los SHA con la tabla y registrar cualquier diferencia. Las referencias de seguimiento reflejan lo disponible en el clon.
2. **Ubicar el documento vigente.** Empezar por `docs/seguimiento/indice.md` §§1–2, consultar el maestro en el commit allí citado y contrastar su estado con G0 §§5–7. Los README describen contratos y operación. Leer los ADR con su estado y fecha, y las bitácoras como registros de su momento. Para H1 y el PR #21 aplicar la cronología del [informe de cierre](02-informe-cierre-tecnico.md).
3. **Confirmar la custodia y los entornos.** Identificar responsable y suplente, comprobar acceso institucional y distinguir los tres ámbitos de la tabla de entornos antes de tramitar intervenciones.
4. **Revisar los pendientes.** Usar el [registro consolidado](01-registro-consolidado.md) para identificar evidencias faltantes y acordar con la institución el alcance de cada operación futura.

## Custodia y accesos

Para cada servicio, la institución debe consignar unidad propietaria, custodio, suplente, permisos necesarios, fecha de comprobación y canal institucional de recuperación. Los campos están por confirmar. Las credenciales se gestionan por el canal designado por la institución.

| Servicio | Confirmación requerida |
| --- | --- |
| GitHub | Custodia del repositorio, administración de ramas y revisores. G0 §7 registra dependencia de cuentas individuales. |
| Proyecto documental | Propietario, acceso de consulta y capacidad de recuperar los maestros a partir de Git. G0 §§5–7. |
| Supabase | Custodia separada de la base principal de demostración y la base desechable, permisos por función y acceso a evidencias de respaldo y recuperación. Backend README §§2.1 y 4.1. |
| Google OAuth | Administración institucional del proyecto y responsables del registro de aplicaciones y orígenes autorizados. Backend README §2 y frontend README §1. |
| Alojamiento, si existe | Confirmar servicio, propietario, entorno y referencias que se despliegan. El workflow versionado no acredita el estado de integraciones externas. |

## Estado de H1 y límites operativos

H1 queda como aplicación reportada el 23 de noviembre en la base principal de demostración, con verificación integral pendiente. El [informe de cierre](02-informe-cierre-tecnico.md#base-principal-de-demostración) detalla el alcance y la desviación reportados. Antes de decidir cualquier operación futura, el custodio necesita evidencia del entorno y del estado efectivo, historial y checksum de H1, compatibilidad y plan de recuperación. El orden documentado es esquema → backend → frontend (backend README §2.1). Una nueva ejecución de la migración exige una decisión propia basada en el estado constatado.

La base desechable tiene evidencia reportada de H1 e I-46 (ADR-012 §6.1). Los runners de integración pueden escribir y truncar datos, incluido el que omite migraciones (backend README §4.1). El navegador real y la matriz de compatibilidad permanecen pendientes. Las verificaciones operativas requieren alcance, entorno y responsable definidos por la institución.

| Entorno | Alcance |
| --- | --- |
| Base principal de demostración | Entorno al que se refiere la aplicación reportada de H1. Estado integral pendiente de verificación. |
| Base desechable de integración | Entorno separado al que se atribuyen los ensayos de integración reportados. |
| Eventual operación institucional | Entorno, despliegue, accesos y versiones por acreditar. La evidencia de demostración e integración conserva su alcance original. |

## Comprobaciones y autorizaciones antes de intervenir

| Operación | Confirmaciones previas |
| --- | --- |
| Migración | Identificar el entorno y custodio y documentar el historial y checksum, precheck, impacto, respaldo verificable, criterios de interrupción y recuperación y alcance del postcheck. Obtener autorización específica para el entorno y la operación. Backend README §2.1 y bitácora de identidad §5. |
| Despliegue | Identificar responsable, entorno, versiones compatibles, evidencia de CI, validación manual y plan de reversión. Obtener autorización específica de despliegue y las aprobaciones institucionales que apliquen al alcance visual. Backend README §14.4 y bitácora de ampliación §§6–7. |
| Integración | Confirmar ramas base y origen, SHA, diff y árbol esperado, revisión y autorización expresa para la rama de destino. Resolver de forma documentada el efecto de `edffe3d`. G0 §4 y registro del incidente §3. |

## Riesgo previo a una futura integración en main

El PR #19 (`29f6132`) incorporó cambios de G0 y R9-3 en main. El revert `edffe3d`, integrado por PR #20 (`ddeee6d`), restauró el árbol previo y conservó el historial de los cambios. El PR #21 (`545a24d`) documenta la integración posterior en develop. Como los commits revertidos ya son ancestros de main, una integración posterior puede omitir su contenido aunque figure su historial. Llevar main a develop también puede propagar la reversión.

Antes de una integración autorizada, el responsable debe comparar las referencias vigentes y el árbol esperado, incluir en la revisión la presencia de G0 y R9-3 según el alcance autorizado y documentar qué se decide respecto de `edffe3d`. La incorporación oficial de R9-3 sigue sujeta a la aprobación del escudo y a la revisión visual. Fuentes: registro del incidente §§2–4 y bitácora de ampliación §§6–7.

## Conservación de evidencias

Para cada decisión o resultado registrar fecha, commit, ruta y sección, alcance, entorno y responsable. Identificar las pruebas históricas como reportadas hasta contar con evidencia corroborada. G0 §7 describe cómo recuperar un maestro desde Git y §5 regula sus copias de consulta. El índice permite rastrear las versiones publicadas cuando exista evidencia.

De `sesiones_locales/` es transferible una síntesis revisada de decisiones, verificaciones, límites y lecciones de recuperación. Respaldos, logs crudos, configuración, datos personales y borradores privados quedan bajo su custodia local. Los pendientes operativos y la deuda histórica están en el [registro consolidado](01-registro-consolidado.md).
