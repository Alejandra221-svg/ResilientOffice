# ResilientOffice

Proyecto intermodular de Administración de Sistemas Informáticos en Red (ASIR). Infraestructura corporativa de laboratorio con gestión centralizada de identidades, compartición de archivos, portal de incidencias, VPN, monitorización y recuperación de datos.

## Estado

Fase de planificación y diseño. Los servicios descritos son objetivos previstos, no instalaciones validadas.

## Arquitectura prevista

- DC01: Ubuntu Server, Samba AD, DNS y Kerberos.
- APP01: Ubuntu Server, Samba SMB, Apache, PHP, MariaDB, WireGuard, UFW y Netdata.
- CLI01: equipo anfitrión con VirtualBox y acceso a la red privada de laboratorio.
- Copias versionadas y cifradas en un destino separado; restauración mediante pruebas documentadas.

El laboratorio utiliza dos máquinas virtuales con 4 GB de RAM asignada en total. No constituye un clúster de alta disponibilidad; se documentarán los puntos únicos de fallo y la recuperación.

## Organización

| Directorio | Contenido |
|---|---|
| [docs](docs/) | Documentación técnica |
| [diagrams](diagrams/) | Diagramas editables y exportaciones |
| [scripts](scripts/) | Automatización y respaldos |
| [config](config/) | Configuraciones de ejemplo |
| [sql](sql/) | Modelo y esquema de datos |
| [web](web/) | Portal corporativo de laboratorio |
| [tests](tests/) | Plan de pruebas y evidencias anonimizadas |

## Seguridad

No publicar contraseñas, claves privadas, tokens, datos personales, copias de bases de datos ni configuraciones reales que contengan secretos. Usar valores ficticios y revisar los cambios antes de cada commit. `.gitignore` es una ayuda, no sustituye esta revisión.
