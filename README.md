# ResilientOffice

**Diseño e implementación de una infraestructura informática empresarial segura con gestión centralizada, automatización y continuidad de servicio.**

Proyecto intermodular de Administración de Sistemas Informáticos en Red (ASIR).

## Descripción

Laboratorio empresarial virtualizado para cuatro departamentos: Administración, Recursos Humanos, Informática y Comercial. Centraliza identidades, recursos compartidos, incidencias, monitorización y recuperación de datos.

## Justificación

La administración de una infraestructura requiere controlar los accesos, detectar interrupciones y recuperar la información ante fallos. La integración de estos servicios permite aplicar procedimientos de administración y seguridad en un entorno controlado.

## Objetivos

1. Implantar dos servidores virtualizados y una red privada con resolución DNS.
2. Centralizar ocho cuentas ficticias y cuatro grupos departamentales.
3. Restringir los recursos compartidos mediante permisos por grupo.
4. Configurar acceso remoto protegido mediante WireGuard.
5. Implantar un portal de incidencias con autenticación centralizada y MariaDB.
6. Supervisar cinco servicios y medir la detección y recuperación ante fallos.
7. Programar copias cifradas y comprobar la restauración de archivos y datos.
8. Aplicar firewall, HTTPS y automatización de comprobaciones y copias.

## Tecnologías

| Componente | Tecnología |
|---|---|
| Virtualización y sistemas | VirtualBox, Ubuntu Server |
| Identidades y red | Samba AD, DNS, Kerberos, LDAP/LDAPS |
| Recursos compartidos | Samba SMB, ACL |
| Acceso protegido | WireGuard, UFW, TLS |
| Portal | Apache, PHP, HTML, CSS |
| Datos | MariaDB, SQL |
| Supervisión | Netdata, Bash |
| Respaldo | cron, rsync, mariadb-dump, almacenamiento externo cifrado |
| Organización | Git, GitHub, Jira, Figma, Draw.io |

Los servicios se instalarán directamente en las dos máquinas virtuales. Docker no forma parte del despliegue inicial.

## Funcionalidades previstas

- Autenticación centralizada y acceso a carpetas departamentales.
- Registro y seguimiento de incidencias según el rol del usuario.
- Acceso HTTPS a través de VPN.
- Monitorización de DNS, LDAP, SMB, HTTPS y MariaDB.
- Copias versionadas, cifradas y restauración en un entorno aislado.

## Planificación

| Fase | Semanas | Horas |
|---|---|---:|
| Planificación inicial | 1–2 | 11 |
| Análisis y diseño | 3 | 11 |
| Desarrollo e implementación | 4–8 | 45 |
| Pruebas y validación | 9–10 | 16 |
| Despliegue | 11 | 7 |
| Mantenimiento y soporte | 12 | 9 |
| **Total** | **12** | **99** |

Las 30 tareas, dependencias, estimaciones y criterios de cierre se registran en [Jira](https://carolinacrease4.atlassian.net/jira/software/projects/RO/boards/3).

## Estado actual

Planificación y diseño. Repositorio, diagramas, especificación técnica y prototipo inicial preparados. La instalación y validación de los servicios están pendientes.

## Diseño técnico

| Equipo | Dirección privada | RAM |
|---|---|---|
| CLI01 | 192.168.56.1 | 8 GB físicos |
| DC01 | 192.168.56.10 | 1,5 GB |
| APP01 | 192.168.56.20 | 2,5 GB |

El laboratorio comparte un único anfitrión físico. Su alcance es la continuidad mediante detección y recuperación, no la alta disponibilidad física.

- [Arquitectura de red](diagrams/arquitectura.drawio)
- [Modelo entidad-relación](diagrams/modelo-datos.drawio)
- [Autenticación](diagrams/autenticacion.drawio)
- [Copias y recuperación](diagrams/recuperacion.drawio)
- [Infraestructura](docs/infraestructura.md) y [firewall](docs/firewall.md)
- [Prototipo del portal en Figma](https://www.figma.com/design/SvYonPFyIKsQR6wEnaPF3x) · [Versión web navegable](https://alejandra221-svg.github.io/ResilientOffice/prototipo.html)
- [Plan de validación](tests/plan-validacion.md)
- [Galería de diagramas](docs/diagramas/)
- [Presupuesto](docs/presupuesto.md), [mejoras futuras](docs/mejoras-futuras.md) y [referencias técnicas](docs/referencias.md)

## Organización

| Directorio | Contenido |
|---|---|
| [docs](docs/) | Documentación técnica y presentación |
| [diagrams](diagrams/) | Diseños editables |
| [scripts](scripts/) | Automatización |
| [config](config/) | Configuraciones de ejemplo |
| [sql](sql/) | Modelo y esquema de datos |
| [web](web/) | Portal corporativo |
| [tests](tests/) | Pruebas y evidencias anonimizadas |

## Enlaces

- [Presentación del proyecto](https://alejandra221-svg.github.io/ResilientOffice/)
- [Seguimiento en Jira](https://carolinacrease4.atlassian.net/jira/software/projects/RO/boards/3)

## Seguridad del repositorio

Los archivos públicos no contienen credenciales, claves privadas ni datos reales de empleados. Las configuraciones utilizan valores de laboratorio.
