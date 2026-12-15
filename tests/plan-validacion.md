# Plan de validación

Las pruebas se ejecutarán en el laboratorio de dos máquinas virtuales con cuentas ficticias. Los resultados esperados no constituyen evidencias de ejecución.

| ID | Área | Procedimiento | Criterio de aceptación | Evidencia |
|---|---|---|---|---|
| PV-01 | Red y DNS | Reiniciar ambas VM y resolver dc01.oficina.test y portal.oficina.test desde CLI01. | IP persistentes; resolución a 192.168.56.10 y .20. | Configuración y consultas DNS |
| PV-02 | Directorio | Autenticar una cuenta de cada departamento; repetir con una clave errónea. | Cuentas válidas aceptadas; clave incorrecta rechazada. | Registro anonimizado |
| PV-03 | SMB | Leer y escribir en la carpeta propia; intentar acceder a la carpeta ajena. | Cuatro accesos permitidos y cuatro rechazos; ACL correctas. | Matriz y capturas |
| PV-04 | VPN | Conectar WireGuard; comprobar la ruta a 10.77.0.1; consultar vpn.oficina.test por HTTPS e intentar SMB. | HTTPS permitido por túnel, SMB bloqueado, certificado válido. | Ruta y registro UFW |
| PV-05 | Portal | Crear una incidencia como empleado y modificarla y cerrarla como soporte. | Aislamiento por usuario; historial conservado. | Identificador e historial |
| PV-06 | Supervisión | Detener Apache en una ventana de prueba y volver a iniciarlo. | Alerta y recuperación registradas con marcas horarias. | Registro de detección y recuperación |
| PV-07 | Copias | Restaurar un fichero y una base de datos en destinos alternativos. | Coincidencia de hash, ACL, recuentos y relaciones SQL. | Informe de restauración |
| PV-08 | Automatización | Revisar certificado, reglas UFW y ejecución programada de comprobaciones y copias. | TLS válido, reglas activas y fallos registrados. | Bitácoras y configuración anonimizada |

## Registro de ejecución

Para cada caso se documentarán fecha, responsable, versión del servicio, resultado obtenido, estado y enlace a la evidencia. La repetición de pruebas fallidas se vinculará a la incidencia correspondiente.

## Medición de continuidad

- Detección: instante de alerta menos instante de interrupción.
- Recuperación: primera respuesta válida menos instante de arranque.
- Indisponibilidad: primera respuesta válida menos instante de interrupción.

## Estado

Pendiente de implementación y ejecución de las pruebas.
