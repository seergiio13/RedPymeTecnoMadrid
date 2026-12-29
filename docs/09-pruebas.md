# 09 · Pruebas

[← Volver al índice](../README.md)

Cada función de la red tiene una prueba que demuestra que funciona. Las de bloqueo son tan importantes como las de conectividad: una ACL solo está bien si deja pasar lo que debe **y** corta lo que no debe.

**Estado:** ✅ probada con captura · 🔲 pendiente de captura

## Matriz de pruebas

| N.º | Área | Prueba | Desde | Resultado esperado | Estado |
| --- | --- | --- | --- | --- | --- |
| 1 | DHCP | `ipconfig` | PC-ADMIN1 | IP 192.168.10.10 y puerta de enlace 192.168.10.254 | ✅ [Captura 1](#1-dhcp-en-la-vlan-de-administración) |
| 2 | DHCP relay por la WAN | `ipconfig /renew` | PC-TOL1 | IP 192.168.60.x recibida desde Madrid | 🔲 |
| 3 | Enrutamiento entre VLANs | `ping 192.168.20.10` | PC-ADMIN1 | Responde | 🔲 |
| 4 | OSPF | `show ip route` | R-TECNO | Rutas O hacia 192.168.60.0 y 192.168.70.0 vía 10.0.0.2 | ✅ [Captura 4](#4-tabla-de-rutas-de-r-tecno-con-ospf) |
| 5 | OSPF | `show ip ospf neighbor` | R-TECNO | Vecino 2.2.2.2 en estado FULL | 🔲 |
| 6 | Conectividad entre sedes | `tracert 192.168.60.10` | PC-ADMIN1 | Pasa por 192.168.10.254 y 10.0.0.2 | 🔲 |
| 7 | DNS | `nslookup www.tecnomadrid.es` | PC-VEN1 | Responde 192.168.40.3 | 🔲 |
| 8 | Web interna | Navegador a www.tecnomadrid.es | PC-VEN1 | Se abre la intranet | 🔲 |
| 9 | Correo | Enviar un correo de ana a luis | PCs de Madrid | El correo llega | 🔲 |
| 10 | NAT e Internet | Navegador a www.internet.com | PC de Madrid | Se abre la web externa | ✅ [Captura 10](#10-salida-a-internet-con-nat) |
| 11 | NAT | `show ip nat translations` | R-TECNO | Traducciones a 200.0.0.1 con puertos distintos | 🔲 |
| 12 | Internet desde Toledo | `ping 100.100.100.10` | PC-TOL1 | Responde | 🔲 |
| 13 | ACL Ventas e IT | `ping 192.168.30.10` | PC-VEN1 | **Falla**, Ventas no llega a IT | 🔲 |
| 14 | ACL Ventas e IT | `ping 192.168.40.3` | PC-VEN1 | Responde, Ventas sí llega a servidores | 🔲 |
| 15 | ACL Ventas e IT | `show access-lists` | R-TECNO | Coincidencias en la línea deny de VENTAS-SIN-IT | 🔲 |
| 16 | Wifi y RADIUS | `ipconfig` | LAPTOP1 | IP 192.168.50.x tras autenticarse con empleado1 | 🔲 |
| 17 | ACL de la wifi | `ping 192.168.30.10` | LAPTOP1 | **Falla**, la wifi no llega a IT | 🔲 |
| 18 | ACL de la wifi | Navegador a www.tecnomadrid.es | LAPTOP1 | Se abre, la web interna está permitida | 🔲 |
| 19 | ACL de la wifi | Navegador a www.internet.com | LAPTOP1 | Se abre, Internet está permitido | 🔲 |
| 20 | IoT | Acercar TARJETA-IT al lector | CPD | La puerta se desbloquea y la cámara se enciende | ✅ [Captura 20](#20-cpd-con-la-tarjeta-de-it-en-el-lector) |
| 21 | IoT | Acercar TARJETA-VISITA al lector | CPD | La puerta sigue bloqueada | 🔲 |
| 22 | SSH desde IT | `ssh -l admin 192.168.99.2` | PC-IT1 | Pide contraseña, la conexión se acepta | 🔲 |
| 23 | SSH desde otra VLAN | `ssh -l admin 192.168.99.2` | PC-VEN1 | **Conexión rechazada** por la ACL 10 | 🔲 |
| 24 | Telnet deshabilitado | `telnet 192.168.99.2` | PC-IT1 | **Conexión rechazada**, solo se acepta SSH | 🔲 |
| 25 | VLANs | `show vlan brief` | SW-PLANTA1 | Puertos en las VLANs 20, 30, 50 y 999 | 🔲 |
| 26 | Troncales | `show interfaces trunk` | SW-CORE | Gi0/1 y Gi0/2 en troncal | 🔲 |
| 27 | Port-security | `show port-security` | SW-PLANTA1 | 4 puertos protegidos y 0 violaciones | 🔲 |

## Capturas

### 1. DHCP en la VLAN de Administración

PC-ADMIN1 recibe por DHCP la primera IP de su pool, 192.168.10.10, con la puerta de enlace de su subinterfaz, 192.168.10.254. Demuestra que el relay `ip helper-address` funciona, porque el servidor está en otra VLAN.

![DHCP](../capturas/dhcp.png)

### 4. Tabla de rutas de R-TECNO con OSPF

R-TECNO conoce las redes de Toledo, 192.168.60.0 y 192.168.70.0, marcadas con **O** de OSPF y aprendidas a través de 10.0.0.2. Además tiene la ruta por defecto **S\*** hacia el proveedor, 200.0.0.2.

![OSPF](../capturas/ospf.png)

### 10. Salida a Internet con NAT

Desde un PC de Madrid se abre www.internet.com, que está en SRV-INTERNET, 100.100.100.10. El nombre se resuelve con el DNS interno y la conexión sale traducida a la IP pública 200.0.0.1.

![Internet](../capturas/internet.png)

### 20. CPD con la tarjeta de IT en el lector

La tarjeta TARJETA-IT, con ID 1001, está sobre el lector. La regla «abrir» del servidor IoT desbloquea la puerta y enciende la cámara.

![CPD](../capturas/cpd.png)
