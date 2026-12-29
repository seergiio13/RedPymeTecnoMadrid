# 01 · Direccionamiento

[← Volver al índice](../README.md)

## Criterios del plan

- Cada VLAN de usuarios tiene su propia red /24, con el tercer octeto igual al número de VLAN. Así, viendo una IP se sabe a qué departamento pertenece.
- La puerta de enlace de cada red es siempre la **.254**.
- Las direcciones **.1 a .9** quedan para equipos fijos, como servidores, switches y el punto de acceso.
- Los clientes reciben IP por DHCP en el rango **.10 a .109**, 100 direcciones por red.
- Los enlaces entre routers usan redes **/30**, que solo tienen 2 IPs útiles.

## Redes de la empresa

| VLAN | Nombre | Red | Máscara | Puerta de enlace | Rango DHCP |
| --- | --- | --- | --- | --- | --- |
| 10 | ADMINISTRACION | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.254 | .10 a .109 |
| 20 | VENTAS | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.254 | .10 a .109 |
| 30 | IT | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.254 | .10 a .109 |
| 40 | SERVIDORES | 192.168.40.0/24 | 255.255.255.0 | 192.168.40.254 | Sin DHCP, IPs fijas |
| 50 | WIFI | 192.168.50.0/24 | 255.255.255.0 | 192.168.50.254 | .10 a .109 |
| 60 | TOLEDO-OFICINA | 192.168.60.0/24 | 255.255.255.0 | 192.168.60.254 | .10 a .109 |
| 70 | TOLEDO-ALMACEN | 192.168.70.0/24 | 255.255.255.0 | 192.168.70.254 | .10 a .109 |
| 99 | GESTION | 192.168.99.0/24 | 255.255.255.0 | 192.168.99.254 | Sin DHCP, IPs fijas |

## Enlaces WAN e Internet

| Enlace | Red | Extremo A | Extremo B |
| --- | --- | --- | --- |
| Madrid y Toledo | 10.0.0.0/30 | R-TECNO Gi0/1 · 10.0.0.1 | R-TOLEDO Gi0/1 · 10.0.0.2 |
| Madrid y proveedor | 200.0.0.0/30 | R-TECNO Gi0/2 · 200.0.0.1, IP pública | R-ISP Gi0/0 · 200.0.0.2 |
| Red de Internet | 100.100.100.0/24 | R-ISP Gi0/1 · 100.100.100.1 | SRV-INTERNET · 100.100.100.10 |

## Equipos con IP fija

| Equipo | IP | Máscara | Puerta de enlace | DNS | Función |
| --- | --- | --- | --- | --- | --- |
| SRV-CENTRAL | 192.168.40.2 | /24 | 192.168.40.254 | 192.168.40.2 | DHCP y DNS |
| SRV-WEB | 192.168.40.3 | /24 | 192.168.40.254 | Sin configurar | Web y correo |
| SRV-RADIUS | 192.168.50.2 | /24 | 192.168.50.254 | Sin configurar | RADIUS y servidor IoT |
| AP-WIFI | 192.168.50.1 | /24 | No aplica | No aplica | Punto de acceso wifi, con su DHCP propio desactivado |
| SW-CORE | 192.168.99.2 | /24 | 192.168.99.254 | No aplica | Switch planta baja |
| SW-PLANTA1 | 192.168.99.3 | /24 | 192.168.99.254 | No aplica | Switch planta 1 |
| SRV-INTERNET | 100.100.100.10 | /24 | 100.100.100.1 | No aplica | Web externa www.internet.com |

## Equipos con IP por DHCP

IPs que tenían asignadas los clientes al guardar el proyecto. Se comprueban con `ipconfig` en cada equipo.

| Equipo | VLAN | IP asignada | MAC |
| --- | --- | --- | --- |
| PC-ADMIN1 | 10 | 192.168.10.10 | 0001.42E9.D90D |
| PC-ADMIN2 | 10 | 192.168.10.11 | 000C.CF34.8E17 |
| PC-VEN1 | 20 | 192.168.20.10 | 0090.2B55.4EAC |
| PC-VEN2 | 20 | 192.168.20.11 | 0001.43AD.074C |
| PC-IT1 | 30 | 192.168.30.11 | 0060.7002.DA80 |
| PC-IT2 | 30 | 192.168.30.10 | 0060.5C9E.8747 |
| LAPTOP1 | 50 | 192.168.50.10 | 0009.7CB0.8564 |
| MOVIL1 | 50 | 192.168.50.12 | 0060.7035.39B6 |
| PUERTA-CPD | 50 | 192.168.50.13 | 0060.5C85.7565 |
| CAMARA-CPD | 50 | 192.168.50.14 | 00E0.F9BE.4D8D |
| LECTOR-CPD | 50 | 192.168.50.15 | 0060.2FEC.12BC |
| PC-TOL1 | 60 | 192.168.60.10 | 0002.1768.CB8C |
| PC-TOL2 | 70 | 192.168.70.10 | 000B.BEA9.28C1 |

## Interfaces de los routers

| Router | Interfaz | IP | Uso |
| --- | --- | --- | --- |
| R-TECNO | Gi0/0 | Sin IP | Troncal hacia SW-CORE, con subinterfaces |
| R-TECNO | Gi0/0.10 | 192.168.10.254/24 | VLAN 10 |
| R-TECNO | Gi0/0.20 | 192.168.20.254/24 | VLAN 20, con ACL VENTAS-SIN-IT |
| R-TECNO | Gi0/0.30 | 192.168.30.254/24 | VLAN 30 |
| R-TECNO | Gi0/0.40 | 192.168.40.254/24 | VLAN 40 |
| R-TECNO | Gi0/0.50 | 192.168.50.254/24 | VLAN 50, con ACL WIFI-LIMITADA |
| R-TECNO | Gi0/0.99 | 192.168.99.254/24 | VLAN 99 de gestión |
| R-TECNO | Gi0/1 | 10.0.0.1/30 | Enlace con Toledo |
| R-TECNO | Gi0/2 | 200.0.0.1/30 | Salida a Internet, NAT outside |
| R-TOLEDO | Gi0/0.60 | 192.168.60.254/24 | VLAN 60 |
| R-TOLEDO | Gi0/0.70 | 192.168.70.254/24 | VLAN 70 |
| R-TOLEDO | Gi0/1 | 10.0.0.2/30 | Enlace con Madrid |
| R-ISP | Gi0/0 | 200.0.0.2/30 | Enlace con TecnoMadrid |
| R-ISP | Gi0/1 | 100.100.100.1/24 | Red de Internet |
