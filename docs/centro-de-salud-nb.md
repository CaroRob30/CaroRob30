# Centro-de-Salud-NB

Plataforma interna para organizar procesos clínicos, de inventario y administrativos de una unidad de salud. Reúne registros que antes se consultaban en papel o en archivos separados. El código institucional es privado.

## Mi participación

Desde mi trabajo en la unidad, he participado en el desarrollo backend y en traducir necesidades operativas a reglas dentro de la aplicación. En Referencias trabajé en el consecutivo anual, la captura clínica, el seguimiento de Trabajo Social y la generación del formato imprimible. También he trabajado en la integración de cambios de esquema, la revisión de permisos y la separación de entornos de prueba. El alcance de la plataforma incluye módulos con distintos niveles de uso y validación.

## Alcance de la plataforma

| Área | Qué resuelve |
| --- | --- |
| Recetario y folios | Asignación y control de folios, captura de recetas e historial. |
| Referencias y contrarreferencia | Captura médica, seguimiento por Trabajo Social, bitácora y formato PDF para el trámite. |
| Farmacia | Dispensación de recetas, existencias por lote, movimientos, salidas registradas en Kardex y consulta de caducidades. |
| Almacén | Control de insumos, entradas, existencias por lote, solicitudes y reportes. |
| Activo fijo | Padrón, resguardos, conciliación y revisión de propuestas de baja. |
| Gestión y control | Registro de incidencias, consulta de bitácoras, reportes y herramientas de conciliación de datos. |

## Arquitectura y decisiones

La aplicación está organizada por módulos dentro de un mismo servicio. Usa **Java 17**, **Spring Boot**, **Spring MVC** y **Thymeleaf** para los flujos web. **Spring Security** aplica las reglas de acceso, **Spring Data JPA** y **PostgreSQL** almacenan los registros y **Flyway** versiona el esquema. El despliegue se ejecuta en **Railway**.

- **Folios anuales.** El consecutivo de referencias conserva el año para que pueda cotejarse con la libreta física y reiniciarse al cambiar de ejercicio sin perder el historial.
- **Responsabilidades por área.** El personal médico registra la referencia y Trabajo Social continúa el seguimiento en el mismo expediente. Las acciones se controlan en el servidor, de acuerdo con el rol que las ejecuta.
- **Recetas y movimientos de farmacia.** La dispensación vincula la receta con los movimientos que actualizan existencias. El Kardex permite distinguir las salidas registradas de otros registros de consulta.
- **Migraciones y verificación.** Los cambios de esquema se registran con Flyway. El repositorio incluye pruebas sobre el formato y control de folios, las restricciones de acceso, la salida PDF, la dispensación y el Kardex.

La demostración pública se prepara como un servicio separado, con datos sintéticos y un perfil fijo de consulta para recetas, folios, existencias y lotes. El acceso público sigue pendiente de validación externa.

## English summary

Centro-de-Salud-NB is an internal Java and Spring Boot application for a healthcare unit. It covers prescriptions and folios, referrals, pharmacy, supplies, fixed assets, and administrative records. My work includes referral numbering, role-based intake and follow-up, printable documents, and work on database migrations and environment separation. The institutional repository is private.

[Volver al portafolio](../README.md).
