# 09 · Pruebas

[← Volver al índice](../README.md)

Cada función de la red tiene una prueba que demuestra que funciona. Las de bloqueo son tan importantes como las de conectividad: una ACL solo está bien si deja pasar lo que debe **y** corta lo que no debe.

Todas las pruebas se hicieron en Packet Tracer 9.0.1 con el proyecto tal y como está en el repositorio, en modo Realtime y sin cambiar ninguna configuración. Los comandos de los routers y switches se lanzaron desde la consola en modo usuario, sin entrar en modo privilegiado.

**Estado:** ✅ probada con captura · ⚠️ comprobada de otra forma · 🔲 pendiente

## Matriz de pruebas

| N.º | Área | Prueba | Desde | Resultado esperado | Estado |
| --- | --- | --- | --- | --- | --- |
| 1 | DHCP | `ipconfig /all` | PC-ADMIN1 | IP 192.168.10.x, puerta de enlace 192.168.10.254 y DNS 192.168.40.2 | ✅ [Captura 1](#1-dhcp-en-la-vlan-de-administración) |
| 2 | DHCP relay por la WAN | `ipconfig /renew` | PC-TOL1 | IP 192.168.60.x recibida desde Madrid | ✅ [Captura 2 y 12](#2-y-12-toledo-dhcp-desde-madrid-y-salida-a-internet) |
| 3 | Enrutamiento entre VLANs | `ping 192.168.20.10` | PC-ADMIN1 | Responde | ✅ [Captura 3](#3-enrutamiento-entre-vlans) |
| 4 | OSPF | `show ip route` | R-TECNO | Rutas O hacia 192.168.60.0 y 192.168.70.0 vía 10.0.0.2 | ✅ [Captura 4](#4-tabla-de-rutas-de-r-tecno-con-ospf) |
| 5 | OSPF | `show ip ospf neighbor` | R-TECNO | Vecino 2.2.2.2 en estado FULL | ✅ [Captura 5](#5-vecino-ospf) |
| 6 | Conectividad entre sedes | `tracert 192.168.60.10` | PC-ADMIN1 | Pasa por 192.168.10.254 y 10.0.0.2 | ✅ [Captura 6](#6-camino-de-madrid-a-toledo) |
| 7 | DNS | `nslookup www.tecnomadrid.es` | PC-VEN1 | Responde 192.168.40.3 | ✅ [Captura 7 y 13](#7-y-13-dns-y-bloqueo-de-ventas-hacia-it) |
| 8 | Web interna | Navegador a www.tecnomadrid.es | PC-VEN1 | Se abre la intranet | ✅ [Captura 8](#8-intranet-desde-ventas) |
| 9 | Correo | Enviar un correo de luis a ana | PC-VEN1 y PC-ADMIN1 | El correo llega | ✅ [Captura 9](#9-correo-interno) |
| 10 | NAT e Internet | Navegador a www.internet.com | PC de Madrid | Se abre la web externa | ✅ [Captura 10](#10-salida-a-internet-con-nat) |
| 11 | NAT | `show ip nat translations` | R-TECNO | Traducciones a 200.0.0.1 | ✅ [Captura 11](#11-tabla-nat) |
| 12 | Internet desde Toledo | `ping 100.100.100.10` | PC-TOL1 | Responde | ✅ [Captura 2 y 12](#2-y-12-toledo-dhcp-desde-madrid-y-salida-a-internet) |
| 13 | ACL Ventas e IT | `ping 192.168.30.10` | PC-VEN1 | **Falla**, Ventas no llega a IT | ✅ [Captura 7 y 13](#7-y-13-dns-y-bloqueo-de-ventas-hacia-it) |
| 14 | ACL Ventas e IT | `ping 192.168.40.3` | PC-VEN1 | Responde, Ventas sí llega a servidores | ✅ [Captura 14](#14-ventas-sí-llega-a-los-servidores) |
| 15 | ACL Ventas e IT | `show access-lists` | R-TECNO | Coincidencias en la línea deny de VENTAS-SIN-IT | ⚠️ [Nota 15](#15-contadores-de-las-acl) |
| 16 | Wifi y RADIUS | `ipconfig` | LAPTOP1 | IP 192.168.50.x tras autenticarse con empleado1 | ✅ [Captura 16 y 17](#16-y-17-wifi-autenticada-y-limitada) |
| 17 | ACL de la wifi | `ping 192.168.30.10` | LAPTOP1 | **Falla**, la wifi no llega a IT | ✅ [Captura 16 y 17](#16-y-17-wifi-autenticada-y-limitada) |
| 18 | ACL de la wifi | Navegador a www.tecnomadrid.es | LAPTOP1 | Se abre, la web interna está permitida | ✅ [Captura 18 y 19](#18-y-19-la-wifi-sí-llega-a-la-web-interna-y-a-internet) |
| 19 | ACL de la wifi | Navegador a www.internet.com | LAPTOP1 | Se abre, Internet está permitido | ✅ [Captura 18 y 19](#18-y-19-la-wifi-sí-llega-a-la-web-interna-y-a-internet) |
| 20 | IoT | Acercar TARJETA-IT al lector | CPD | La puerta se desbloquea y la cámara se enciende | ✅ [Captura 20](#20-cpd-con-la-tarjeta-de-it-en-el-lector) |
| 21 | IoT | Acercar TARJETA-VISITA al lector | CPD | La puerta sigue bloqueada | 🔲 [Nota 21](#21-tarjeta-de-visita) |
| 22 | SSH desde IT | `ssh -l admin 192.168.99.2` | PC-IT1 | Pide contraseña, la conexión se acepta | ✅ [Captura 22 y 24](#22-y-24-ssh-desde-it-y-telnet-rechazado) |
| 23 | SSH desde otra VLAN | `ssh -l admin 192.168.99.2` | PC-VEN1 | **Conexión rechazada** por la ACL 10 | ✅ [Captura 23](#23-ssh-rechazado-desde-ventas) |
| 24 | Telnet deshabilitado | `telnet 192.168.99.2` | PC-IT1 | **Conexión cerrada**, solo se acepta SSH | ✅ [Captura 22 y 24](#22-y-24-ssh-desde-it-y-telnet-rechazado) |
| 25 | VLANs | `show vlan brief` | SW-PLANTA1 | Puertos en las VLANs 20, 30, 50 y 999 | ✅ [Captura 25](#25-vlans-de-sw-planta1) |
| 26 | Troncales | `show interfaces trunk` | SW-CORE | Gi0/1 y Gi0/2 en troncal | ✅ [Captura 26](#26-troncales-de-sw-core) |
| 27 | Port-security | `show mac address-table` | SW-PLANTA1 | Las MAC de los 4 puertos de usuario aprendidas como STATIC | ✅ [Captura 27](#27-port-security-con-mac-sticky) |
| 28 | ACL Ventas e IT en sentido contrario | `ping 192.168.20.10` | PC-IT1 | Responde, IT sí puede llegar a Ventas | ✅ [Captura 28](#28-it-sí-llega-a-ventas-fallo-encontrado-y-corregido) |

**Resultado:** 26 pruebas con captura, 1 comprobada de forma indirecta y 1 pendiente. La prueba 28 encontró un fallo en la ACL VENTAS-SIN-IT, que ya está corregido en el proyecto. Las demás dieron el resultado esperado a la primera.

## Capturas

### 1. DHCP en la VLAN de Administración

PC-ADMIN1 recibe por DHCP una IP de su pool con la puerta de enlace de su subinterfaz, 192.168.10.254, y como servidor DHCP y DNS a SRV-CENTRAL, 192.168.40.2. Demuestra que el relay `ip helper-address` funciona, porque el servidor está en otra VLAN.

En la primera prueba recibió 192.168.10.10 y al repetirla recibió 192.168.10.11. Es normal: el pool reparte desde la .10 y la IP concreta depende del orden en que los equipos piden su concesión al abrir el proyecto.

![DHCP primera prueba](../dhcp.png)

![DHCP con ipconfig /all](../capturas/01_dhcp_admin1.png)

### 2 y 12. Toledo: DHCP desde Madrid y salida a Internet

PC-TOL1 renueva su IP y recibe 192.168.60.10 con la puerta de enlace 192.168.60.254 y el DNS 192.168.40.2. La petición viaja por la WAN gracias al `ip helper-address` de R-TOLEDO hasta SRV-CENTRAL, que está en Madrid.

Después hace ping a SRV-INTERNET, 100.100.100.10, y responden los 4 paquetes. El tráfico de Toledo sale a Internet por el NAT de R-TECNO, porque Toledo no tiene salida propia. En el primer intento se perdieron 2 paquetes mientras se resolvían las direcciones ARP de todo el camino, y en el segundo respondieron todos.

![Toledo DHCP e Internet](../capturas/02_12_toledo_dhcp_internet.png)

### 3. Enrutamiento entre VLANs

PC-ADMIN1, en la VLAN 10, hace ping a PC-VEN1, 192.168.20.10, en la VLAN 20. Responden 3 de 4 paquetes. El primero se pierde mientras el router resuelve la MAC del destino con ARP, lo que es habitual en el primer ping. El router-on-a-stick de R-TECNO enruta entre las dos VLANs.

![Ping entre VLANs](../capturas/03_ping_admin_ventas.png)

### 4. Tabla de rutas de R-TECNO con OSPF

R-TECNO conoce las redes de Toledo, 192.168.60.0 y 192.168.70.0, marcadas con **O** de OSPF y aprendidas a través de 10.0.0.2. Además tiene la ruta por defecto **S\*** hacia el proveedor, 200.0.0.2.

![OSPF](../ospf.png)

### 5. Vecino OSPF

R-TECNO tiene como vecino a R-TOLEDO, con router-id 2.2.2.2, en estado **FULL** por la interfaz Gi0/1 y la dirección 10.0.0.2. FULL significa que ya han intercambiado toda la base de datos de rutas.

![Vecino OSPF](../capturas/05_ospf_neighbor.png)

### 6. Camino de Madrid a Toledo

El tracert de PC-ADMIN1 a PC-TOL1 muestra los tres saltos esperados: la puerta de enlace 192.168.10.254, R-TOLEDO en 10.0.0.2 y el equipo de destino 192.168.60.10.

![Tracert a Toledo](../capturas/06_tracert_toledo.png)

### 7 y 13. DNS y bloqueo de Ventas hacia IT

Desde PC-VEN1, `nslookup www.tecnomadrid.es` devuelve 192.168.40.3, la IP de SRV-WEB. El DNS de SRV-CENTRAL resuelve los nombres internos.

En la misma ventana, el ping a PC-IT1, 192.168.30.10, recibe *Destination host unreachable* desde 192.168.20.254 con un 100 % de pérdida. La respuesta llega del propio router, que es quien descarta el tráfico con la ACL VENTAS-SIN-IT.

![DNS y ACL Ventas IT](../capturas/07_13_dns_y_acl_ventas_it.png)

### 8. Intranet desde Ventas

El navegador de PC-VEN1 abre http://www.tecnomadrid.es y muestra la página «Intranet TecnoMadrid» servida por SRV-WEB.

![Intranet](../capturas/08_web_intranet.png)

### 9. Correo interno

luis envía un correo desde PC-VEN1 a ana@tecnomadrid.es y el cliente muestra *Send Success*. Después ana recibe el correo en PC-ADMIN1 con *Receive Mail Success*. El servidor SMTP y POP3 es SRV-WEB.

![Correo](../capturas/09_correo.png)

### 10. Salida a Internet con NAT

Desde un PC de Madrid se abre www.internet.com, que está en SRV-INTERNET, 100.100.100.10. El nombre se resuelve con el DNS interno y la conexión sale traducida a la IP pública 200.0.0.1.

![Internet](../internet.png)

### 11. Tabla NAT

Justo después de abrir www.internet.com desde LAPTOP1, la tabla NAT de R-TECNO muestra la traducción: la IP privada 192.168.50.11 sale como la pública 200.0.0.1 hacia 100.100.100.10 por el puerto 80. Es NAT con sobrecarga, que usa una sola IP pública y distingue las conexiones por el puerto.

![Tabla NAT](../capturas/11_nat_translations.png)

### 14. Ventas sí llega a los servidores

PC-VEN1 hace ping a SRV-WEB, 192.168.40.3, y responden 3 de 4 paquetes, el primero se pierde por ARP. La ACL VENTAS-SIN-IT solo bloquea la red de IT y deja pasar todo lo demás.

![Ventas a servidores](../capturas/14_ventas_servidores.png)

### 15. Contadores de las ACL

`show access-lists` no está disponible en modo usuario en Packet Tracer y para estas pruebas no se ha entrado en modo privilegiado. El funcionamiento de la ACL queda demostrado por las pruebas 13 y 14, que muestran que bloquea IT y deja pasar el resto, y su contenido está en [la configuración de R-TECNO](../configs/R-TECNO.txt).

### 16 y 17. Wifi autenticada y limitada

LAPTOP1 se conecta a la red TECNOMADRID con WPA2-Enterprise y el usuario empleado1 de SRV-RADIUS. Recibe 192.168.50.11 con la puerta de enlace 192.168.50.254.

El ping a PC-IT1, 192.168.30.10, falla con *Destination host unreachable* desde 192.168.50.254. El ping a SRV-WEB, 192.168.40.3, también falla y es lo correcto: la ACL WIFI-LIMITADA solo permite DHCP, DNS, web, SMTP y POP3 hacia los servidores, no el ping.

![Wifi ipconfig y ACL](../capturas/16_17_wifi_ipconfig_acl.png)

### 18 y 19. La wifi sí llega a la web interna y a Internet

Desde LAPTOP1 se abren http://www.tecnomadrid.es y http://www.internet.com. La ACL deja pasar el puerto 80 hacia SRV-WEB y todo el tráfico que no va a redes internas, por eso Internet funciona.

![Wifi web](../capturas/18_19_wifi_web.png)

### 20. CPD con la tarjeta de IT en el lector

La tarjeta TARJETA-IT, con ID 1001, está sobre el lector. La regla «abrir» del servidor IoT desbloquea la puerta y enciende la cámara.

![CPD](../cpd.png)

### 21. Tarjeta de visita

Pendiente de captura. La regla «cerrar» del servidor IoT bloquea la puerta para cualquier tarjeta con un ID distinto de 1001, y TARJETA-VISITA tiene el ID 1002. Para probarla hay que mover TARJETA-IT fuera del lector y acercar TARJETA-VISITA.

### 22 y 24. SSH desde IT y Telnet rechazado

Desde PC-IT1, `telnet 192.168.99.2` abre la conexión TCP pero SW-CORE, que es quien tiene esa IP de gestión, la cierra al momento con *Connection closed by foreign host*, porque las líneas VTY solo aceptan SSH.

Después `ssh -l admin 192.168.99.2` llega hasta *Password:*. Eso demuestra que la ACL 10 deja entrar a la VLAN de IT y que el servidor SSH responde. La contraseña no se escribió y la sesión se canceló.

![SSH y Telnet desde IT](../capturas/22_24_ssh_it_y_telnet.png)

### 23. SSH rechazado desde Ventas

El mismo `ssh -l admin 192.168.99.2` desde PC-VEN1 termina con *Connection to 192.168.99.2 closed by foreign host* sin pedir contraseña. La ACL 10 de las líneas VTY solo permite la red 192.168.30.0.

![SSH desde Ventas](../capturas/23_ssh_ventas_rechazado.png)

### 25. VLANs de SW-PLANTA1

`show vlan brief` muestra Fa0/1 y Fa0/2 en VENTAS, Fa0/5 y Fa0/6 en IT, Fa0/23 y Fa0/24 en WIFI y el resto de puertos libres en la VLAN 999 NO-USADA, que no tiene salida.

![VLANs](../capturas/25_vlan_brief.png)

### 26. Troncales de SW-CORE

Gi0/1 y Gi0/2 están en modo troncal 802.1Q y llevan las VLANs 1, 10, 20, 30, 40, 50, 99 y 999, todas en estado de reenvío.

![Troncales](../capturas/26_trunk_core.png)

### 27. Port-security con MAC sticky

`show port-security` no está disponible en modo usuario, así que se comprobó con `show mac address-table`. Las MAC de los puertos de usuario Fa0/1, Fa0/2, Fa0/5 y Fa0/6 aparecen como **STATIC** y no como DYNAMIC. Así es como se ven las direcciones aprendidas con `switchport port-security mac-address sticky`: el switch las ha fijado al puerto.

![MAC sticky](../capturas/27_mac_sticky.png)

### 28. IT sí llega a Ventas: fallo encontrado y corregido

La ACL VENTAS-SIN-IT tiene que impedir que Ventas abra conexiones hacia IT, pero IT sí debe poder llegar a Ventas, por ejemplo para dar soporte. En la primera versión el ping de PC-IT1 a PC-VEN1 fallaba con *Request timed out*: la petición llegaba, pero el router descartaba la respuesta de Ventas porque iba de la red 192.168.20.0 a la 192.168.30.0.

![IT a Ventas antes del arreglo](../capturas/28_it_a_ventas_antes.png)

Se añadieron a la ACL una línea para los `echo-reply` y otra con `established` para las respuestas TCP. Están explicadas en [08 Seguridad](08-seguridad.md#corrección-it-no-podía-llegar-a-ventas). Con el cambio, IT ya recibe respuesta de Ventas:

![IT a Ventas después del arreglo](../capturas/28_it_a_ventas_despues.png)

Y el bloqueo en el sentido que importa se mantiene, porque PC-VEN1 sigue sin llegar a PC-IT1:

![Ventas a IT sigue bloqueado](../capturas/28_ventas_a_it_sigue_bloqueado.png)
