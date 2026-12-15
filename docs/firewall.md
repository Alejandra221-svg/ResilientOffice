# Firewall y segmentación del laboratorio

## Política general

UFW en DC01 y APP01: denegar conexiones entrantes no autorizadas y tráfico reenviado; permitir salida y respuestas a conexiones establecidas. Las reglas LAN se limitan al adaptador solo-anfitrión y a las direcciones indicadas. No se publican puertos mediante NAT. La VPN termina en APP01 y no permite reenviar tráfico a DC01.

## DC01 · 192.168.56.10

| Origen LAN | Puerto de destino | Transporte | Servicio |
|---|---|---|---|
| CLI01 | 22 | TCP | SSH de administración |
| CLI01, APP01 | 53 | TCP/UDP | DNS |
| APP01 | 88, 464 | TCP/UDP | Kerberos y cambio de contraseña |
| APP01 | 389 | TCP/UDP | LDAP de dominio y localización del DC |
| APP01 | 636 | TCP | LDAPS del portal |
| APP01 | 135, 445 | TCP | RPC y SMB de dominio |
| APP01 | 49152–65535 | TCP | RPC dinámico de Samba AD |
| APP01 | 3268, 3269 | TCP | Catálogo global |
| APP01 | 123 | UDP | NTP, si DC01 actúa como servidor horario |
| CLI01 | 19999 | TCP | Netdata, acceso de administración |

Los puertos LDAP de dominio no sustituyen LDAPS en la autenticación del portal. El rango RPC se limita a APP01 en la interfaz privada. NTP y catálogo global se comprobarán según los servicios efectivamente utilizados; no se habilita NetBIOS heredado en el diseño inicial.

## APP01 · 192.168.56.20 / 10.77.0.1

| Origen e interfaz | Puerto | Transporte | Acción |
|---|---|---|---|
| CLI01 · LAN | 22 | TCP | Permitir SSH |
| CLI01 · LAN | 443 | TCP | Permitir HTTPS |
| CLI01 · LAN | 445 | TCP | Permitir SMB sujeto a ACL |
| CLI01 · LAN | 51820 | UDP | Permitir WireGuard |
| CLI01 · LAN | 19999 | TCP | Permitir Netdata |
| 10.77.0.2 · wg0 | 443 | TCP | Permitir HTTPS |
| wg0 | 445 | TCP | Denegar SMB |
| LAN, VPN y NAT | 3306 | TCP | Denegar MariaDB |
| wg0 | Resto | — | Denegar |
| NAT | Conexiones nuevas entrantes | — | Denegar |

MariaDB escucha únicamente en la interfaz local. Para la prueba VPN, CLI01 resolverá `vpn.oficina.test` a 10.77.0.1 mediante el fichero hosts; el certificado TLS incluirá `portal.oficina.test` y `vpn.oficina.test`. No se abre DNS por el túnel. Se comprobará la ruta efectiva para excluir accesos por LAN. El acceso a Netdata queda restringido al anfitrión administrativo.

## Validación

| Prueba | Resultado esperado |
|---|---|
| DNS y unión al dominio desde APP01 | Resolución y pertenencia al dominio correctas |
| Inicio de sesión en el portal | Certificados HTTPS y LDAPS válidos |
| SMB por LAN | Acceso según grupo |
| HTTPS por wg0 | Acceso permitido |
| SMB y MariaDB por wg0 | Acceso denegado |
| MariaDB desde LAN | Acceso denegado |
| SSH y Netdata | Solo desde CLI01 por LAN |

## Referencias

- Samba, documentación de smb.conf: https://www.samba.org/samba/docs/current/man-html/smb.conf.5
- Samba, puertos de AD DC: https://wiki.samba.org/index.php/Samba_AD_DC_Port_Usage
- Ubuntu, firewall: https://documentation.ubuntu.com/security/security-features/network/firewall/
