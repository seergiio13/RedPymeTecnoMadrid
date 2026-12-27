# Red empresarial multisede en Packet Tracer

Diseño y configuración de la red de TecnoMadrid S.L., una empresa ficticia con sede central en Madrid, sucursal en Toledo y salida a Internet.

## Qué incluye
- 9 VLANs con router-on-a-stick en las dos sedes
- OSPF entre la central y la sucursal
- DHCP central con DHCP relay para las dos sedes
- NAT con sobrecarga para salir a Internet con una sola IP pública
- DNS, web interna y correo
- Wifi WPA2-Enterprise con autenticación RADIUS
- CPD con IoT: puerta, cámara y lector RFID controlados por reglas
- ACLs extendidas para aislar Ventas de IT y limitar la wifi
- Port-security y puertos libres apagados en los switches
- Administración por SSH solo desde IT

## Topología
![Topología](topologia.png)

## Direccionamiento
| VLAN | Nombre | Sede | Red |
| --- | --- | --- | --- |
| 10 | Administración | Madrid | 192.168.10.0/24 |
| 20 | Ventas | Madrid | 192.168.20.0/24 |
| 30 | IT | Madrid | 192.168.30.0/24 |
| 40 | Servidores | Madrid | 192.168.40.0/24 |
| 50 | Wifi | Madrid | 192.168.50.0/24 |
| 60 | Oficina | Toledo | 192.168.60.0/24 |
| 70 | Almacén | Toledo | 192.168.70.0/24 |
| 99 | Gestión | Madrid | 192.168.99.0/24 |

## Pruebas
![DHCP](dhcp.png)
![OSPF](ospf.png)
![Internet](internet.png)
![CPD](cpd.png)

## Cómo abrirlo
Descarga el archivo .pkt y ábrelo con Cisco Packet Tracer 8 o superior.

## Autor
Sergio Infantes Ramos · 1º ASIR DUAL · Digitech FP Madrid
