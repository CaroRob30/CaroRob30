# Centro-de-Salud-NB

**Caso de estudio técnico · Java Backend y seguridad de aplicaciones**

Plataforma web para digitalizar flujos administrativos y operativos de una unidad de salud. Este caso se centra en el módulo de referencias, que vincula la captura inicial con el seguimiento y la contrarreferencia.

## Mi contribución

Trabajé en el desarrollo backend y la integración de flujos de la plataforma. En referencias, participé en el control de folios, la captura, el seguimiento por área y la generación de documentos. También trabajé en la evolución del esquema de datos y en la separación de entornos.

## Arquitectura

| Capa | Tecnología | Responsabilidad |
| --- | --- | --- |
| Presentación | Thymeleaf y Spring MVC | Formularios, consultas y vistas de seguimiento. |
| Aplicación | Java y Spring Boot | Reglas de negocio para captura, folios y seguimiento. |
| Seguridad de aplicación | Spring Security | Autenticación y autorización por rol. |
| Persistencia | Spring Data JPA y PostgreSQL | Registro de referencias y conservación de su historial. |
| Evolución del esquema | Flyway | Migraciones versionadas de base de datos. |

## Decisiones técnicas

| Reto | Decisión | Resultado funcional |
| --- | --- | --- |
| Mantener la continuidad entre el registro físico y el digital | Modelar un consecutivo anual para los folios y conservar el año en su identificación. | El folio digital puede cotejarse con el registro físico y el consecutivo puede reiniciarse con el cambio de año. |
| Separar la captura del seguimiento | Distribuir las acciones por rol y registrar el seguimiento en una bitácora. | Las áreas pueden continuar el trámite desde el mismo expediente de referencia, con un historial de actuaciones. |
| Dar continuidad al trámite en papel | Generar un PDF que reúne la referencia, el talón y la contrarreferencia. | La salida impresa mantiene vinculadas las partes del trámite. |
| Probar cambios y evolucionar el esquema | Versionar las migraciones con Flyway y trabajar con una base de demostración separada. | El esquema puede evolucionar de forma ordenada y el flujo de demostración se puede revisar con datos de prueba. |

## Seguridad aplicada

- **Autorización por rol.** Las acciones de captura, seguimiento y consulta responden a responsabilidades distintas. La autorización en el backend complementa los menús y las vistas por rol.
- **Separación de privilegios.** La aplicación y el proceso de migración de base de datos tienen responsabilidades distintas, con permisos acordes a cada función.
- **Configuración por entorno.** La configuración de ejecución se administra por entorno. La base de demostración se mantiene separada de producción.

El código institucional es privado. El caso de estudio documenta el diseño a nivel funcional.

## English summary

Centro-de-Salud-NB is a Spring Boot web application supporting administrative and operational workflows at a healthcare unit. I worked on backend development and workflow integration, including annual referral numbering, role-specific intake and follow-up, and PDF generation.

The referral workflow preserves continuity with paper records through annual identifiers and printable documents. Spring Security supports role-based authorization, PostgreSQL stores workflow records, and Flyway versions database schema changes. The demo database is separate from production, and application runtime and schema migrations use distinct database privileges.

[Volver al portafolio](https://github.com/CaroRob30).
