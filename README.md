# Red empresarial multisede TecnoMadrid · Cisco Packet Tracer

Diseño, configuración y pruebas de la red de **TecnoMadrid S.L.**, una empresa ficticia con sede central en Madrid de dos plantas, una sucursal en Toledo y salida a Internet a través de un proveedor.

El proyecto reúne en una sola red lo que he trabajado en **Planificación y Administración de Redes** de 1º de ASIR: VLANs, enrutamiento entre VLANs, OSPF, DHCP centralizado, NAT, servicios de red, wifi empresarial con RADIUS, IoT y seguridad con ACLs, port-security y SSH.

![Topología completa](capturas/topologia.png)

## Qué incluye

| Área | Qué hay configurado | Documentación |
| --- | --- | --- |
| Direccionamiento | 11 redes IPv4, plan de IPs fijas y rangos DHCP | [01 Direccionamiento](docs/01-direccionamiento.md) |
| Conmutación | 9 VLANs, troncales 802.1Q, VLAN de gestión y VLAN para puertos sin uso | [02 VLANs y switches](docs/02-vlans-y-switches.md) |
| Enrutamiento | Router-on-a-stick en las dos sedes, OSPF área 0 y ruta por defecto propagada | [03 Enrutamiento](docs/03-enrutamiento.md) |
| Servicios | DHCP central con relay, DNS, web y correo SMTP/POP3 | [04 Servicios](docs/04-servicios.md) |
| Internet | NAT con sobrecarga, PAT, con una sola IP pública | [05 NAT e Internet](docs/05-nat-internet.md) |
| Wifi | WPA2-Enterprise con autenticación contra un servidor RADIUS | [06 Wifi y RADIUS](docs/06-wifi-radius.md) |
| IoT | Control de acceso al CPD con lector RFID, puerta y cámara | [07 IoT en el CPD](docs/07-iot-cpd.md) |
| Seguridad | ACLs extendidas, port-security sticky, puertos apagados, SSH solo desde IT | [08 Seguridad](docs/08-seguridad.md) |
| Pruebas | Matriz de pruebas con el resultado esperado y el obtenido | [09 Pruebas](docs/09-pruebas.md) |
| Configuraciones | Running-config completa de los 6 equipos Cisco | [configs/](configs/) |

## Resumen de la red

| Sede | Equipos |
| --- | --- |
| Madrid planta baja | R-TECNO, SW-CORE, PC-ADMIN1, PC-ADMIN2, SRV-CENTRAL, SRV-WEB y el CPD |
| Madrid planta 1 | SW-PLANTA1, PC-VEN1, PC-VEN2, PC-IT1, PC-IT2, SRV-RADIUS, AP-WIFI, LAPTOP1 y MOVIL1 |
| Toledo | R-TOLEDO, SW-TOLEDO, PC-TOL1 y PC-TOL2 |
| Internet | R-ISP y SRV-INTERNET |

| VLAN | Nombre | Sede | Red | Puerta de enlace |
| --- | --- | --- | --- | --- |
| 10 | ADMINISTRACION | Madrid | 192.168.10.0/24 | 192.168.10.254 |
| 20 | VENTAS | Madrid | 192.168.20.0/24 | 192.168.20.254 |
| 30 | IT | Madrid | 192.168.30.0/24 | 192.168.30.254 |
| 40 | SERVIDORES | Madrid | 192.168.40.0/24 | 192.168.40.254 |
| 50 | WIFI | Madrid | 192.168.50.0/24 | 192.168.50.254 |
| 60 | TOLEDO-OFICINA | Toledo | 192.168.60.0/24 | 192.168.60.254 |
| 70 | TOLEDO-ALMACEN | Toledo | 192.168.70.0/24 | 192.168.70.254 |
| 99 | GESTION | Madrid | 192.168.99.0/24 | 192.168.99.254 |
| 999 | NO-USADA | Todas | Sin red | Puertos apagados |

## Cómo abrirlo

1. Descarga `RED_PYME_TECNOMADRID.pkt`.
2. Ábrelo con Cisco Packet Tracer 8.2 o superior.
3. Pulsa el botón de avanzar el tiempo unas cuantas veces para que converjan STP y OSPF antes de probar.

Las contraseñas de los equipos son de laboratorio y no se publican en esta documentación.

## Lo que aprendí

- Que cada parte funcione por separado no basta. Una VLAN bien creada no sirve si la ACL del router bloquea el tráfico que sí debe pasar, así que hay que probar cada camino de extremo a extremo.
- Con DHCP centralizado, el `ip helper-address` tiene que estar en cada subinterfaz y también en el router de Toledo, si no, la sucursal se queda sin IP.
- Las ACLs extendidas se aplican lo más cerca posible del origen y el orden de las líneas importa, porque la primera que coincide es la que se aplica.

## Autor

Sergio Infantes Ramos · 1º ASIR DUAL · Digitech FP Madrid
