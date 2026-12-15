# Mejoras futuras

| Mejora | Descripción |
|---|---|
| Redundancia de identidades | Incorporar un segundo controlador Samba AD en otro anfitrión físico y validar la replicación del directorio y DNS. |
| Alta disponibilidad del portal | Separar los nodos web en equipos independientes, configurar dos balanceadores con Keepalived y una IP virtual, y resolver la disponibilidad del almacenamiento y de MariaDB. |
| Respaldo 3-2-1 | Añadir una copia externa desconectada o fuera de la ubicación principal, cifrada, con pruebas periódicas de restauración. |
| Recuperación del directorio | Incorporar copias específicas de Samba AD y verificar su recuperación en un entorno aislado. |
| Monitorización centralizada | Centralizar métricas y alertas de varios servidores y conservar históricos de disponibilidad. |

Estas ampliaciones quedan fuera de la implementación inicial del laboratorio de dos VM.
