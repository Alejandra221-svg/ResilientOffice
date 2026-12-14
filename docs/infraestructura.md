# Infraestructura del laboratorio

## Máquinas y recursos

| Equipo | Sistema | RAM | vCPU | Disco |
|---|---|---:|---:|---:|
| CLI01 | Ubuntu (anfitrión) | 8 GB físicos | — | — |
| DC01 | Ubuntu Server | 1,5 GB | 1–2 | 15 GB dinámicos |
| APP01 | Ubuntu Server | 2,5 GB | 2 | 30 GB dinámicos |

Total de RAM asignada a las máquinas virtuales: 4 GB. Las dos VM comparten el anfitrión físico. No se contempla alta disponibilidad física.

## Direccionamiento

| Equipo | Red solo-anfitrión | WireGuard |
|---|---|---|
| CLI01 | 192.168.56.1/24 | 10.77.0.2/24 |
| DC01 | 192.168.56.10/24 | — |
| APP01 | 192.168.56.20/24 | 10.77.0.1/24 |

Dominio: `oficina.test`. Portal: `portal.oficina.test`. DNS: DC01. Un adaptador NAT por VM proporciona salida a Internet.

## Matriz de acceso departamental

| Grupo | Cuentas | Administración | RR. HH. | Informática | Comercial |
|---|---|---|---|---|---|
| Administración | adm01, adm02 | Lectura y escritura | Denegado | Denegado | Denegado |
| RR. HH. | rrhh01, rrhh02 | Denegado | Lectura y escritura | Denegado | Denegado |
| Informática | it01, it02 | Denegado | Denegado | Lectura y escritura | Denegado |
| Comercial | com01, com02 | Denegado | Denegado | Denegado | Lectura y escritura |

El rol de soporte del portal corresponde a it01 y no concede acceso a las carpetas de otros departamentos.

## Política de comunicaciones del portal y VPN

| Origen | Destino | Protocolo | Acción |
|---|---|---|---|
| CLI01 por LAN | APP01 | TCP 443 (HTTPS) | Permitir |
| CLI01 por LAN | APP01 | TCP 445 (SMB) | Permitir; sujeto a ACL |
| CLI01 por LAN | APP01 | UDP 51820 (WireGuard) | Permitir |
| CLI01 por VPN | APP01 | TCP 443 (HTTPS) | Permitir |
| CLI01 por VPN | APP01 | TCP 445 (SMB) | Denegar |
| APP01 por LAN | DC01 | TCP 636 (LDAPS) | Permitir |
| CLI01 y APP01 por LAN | DC01 | TCP/UDP 53 (DNS) | Permitir |
| Red LAN y VPN | APP01 | MariaDB | Denegar; escucha local |

Esta matriz delimita los flujos del portal y VPN. Las comunicaciones de unión al dominio, Kerberos, RPC, administración y monitorización se detallarán en la matriz completa de UFW antes de su aplicación. Estado: diseño; sin validación de conectividad.
