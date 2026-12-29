# 04 · Servicios de red

[← Volver al índice](../README.md)

Los servicios internos están en la VLAN 40 de servidores, en la planta baja de Madrid.

| Servidor | IP | Servicios |
| --- | --- | --- |
| SRV-CENTRAL | 192.168.40.2 | DHCP y DNS |
| SRV-WEB | 192.168.40.3 | HTTP y correo SMTP/POP3 |

## DHCP centralizado

Un único servidor reparte IPs a **todas las VLANs de las dos sedes**. Es más fácil de mantener que tener un DHCP en cada router.

### Pools configurados en SRV-CENTRAL

| Pool | Red | Puerta de enlace | Primera IP | Última IP | DNS |
| --- | --- | --- | --- | --- | --- |
| ADMINISTRACION | 192.168.10.0/24 | 192.168.10.254 | 192.168.10.10 | 192.168.10.109 | 192.168.40.2 |
| VENTAS | 192.168.20.0/24 | 192.168.20.254 | 192.168.20.10 | 192.168.20.109 | 192.168.40.2 |
| IT | 192.168.30.0/24 | 192.168.30.254 | 192.168.30.10 | 192.168.30.109 | 192.168.40.2 |
| WIFI | 192.168.50.0/24 | 192.168.50.254 | 192.168.50.10 | 192.168.50.109 | 192.168.40.2 |
| TOLEDO-OFICINA | 192.168.60.0/24 | 192.168.60.254 | 192.168.60.10 | 192.168.60.109 | 192.168.40.2 |
| TOLEDO-ALMACEN | 192.168.70.0/24 | 192.168.70.254 | 192.168.70.10 | 192.168.70.109 | 192.168.40.2 |

### Cómo llega el DHCP a otras redes

Las peticiones DHCP son difusiones y un router no las deja pasar. Por eso cada subinterfaz tiene un **DHCP relay**:

```
ip helper-address 192.168.40.2
```

El router recibe la difusión del PC, la convierte en un mensaje dirigido a 192.168.40.2 y le añade la IP de su subinterfaz. Con esa IP, el servidor sabe de qué pool tiene que dar la dirección. En Toledo funciona igual: R-TOLEDO reenvía la petición y viaja por OSPF hasta Madrid.

## DNS

SRV-CENTRAL resuelve los nombres de la empresa y el de la web externa.

| Nombre | Tipo | IP |
| --- | --- | --- |
| tecnomadrid.es | A | 192.168.40.3 |
| www.tecnomadrid.es | A | 192.168.40.3 |
| www.internet.com | A | 100.100.100.10 |

Todos los clientes reciben este DNS por DHCP, así que pueden abrir las webs por nombre.

## Web interna

SRV-WEB publica la intranet de la empresa por **HTTP** en http://www.tecnomadrid.es.

## Correo

SRV-WEB también es el servidor de correo del dominio **tecnomadrid.es**.

| Servicio | Puerto | Estado |
| --- | --- | --- |
| SMTP, para enviar | TCP 25 | Activado |
| POP3, para recibir | TCP 110 | Activado |

| Cuenta |
| --- |
| ana@tecnomadrid.es |
| luis@tecnomadrid.es |
| marta@tecnomadrid.es |

## Comandos para comprobarlo

| Prueba | Desde | Resultado esperado |
| --- | --- | --- |
| `ipconfig /all` | Cualquier PC | IP del rango de su VLAN, su puerta de enlace .254 y DNS 192.168.40.2 |
| `ipconfig /release` y `ipconfig /renew` | PC-TOL1 | Vuelve a recibir IP desde Madrid a través del enlace WAN |
| `nslookup www.tecnomadrid.es` | Cualquier PC | Responde 192.168.40.3 |
| Navegador a http://www.tecnomadrid.es | Cualquier PC | Se abre la intranet |
| Cliente de correo, enviar de ana a luis | PCs de Madrid | El mensaje llega al buzón de luis |
