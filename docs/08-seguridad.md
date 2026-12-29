# 08 · Seguridad

[← Volver al índice](../README.md)

## Resumen de medidas

| Medida | Dónde | Qué protege |
| --- | --- | --- |
| ACL VENTAS-SIN-IT | R-TECNO, Gi0/0.20 de entrada | Ventas no puede llegar a los equipos de IT |
| ACL WIFI-LIMITADA | R-TECNO, Gi0/0.50 de entrada | La wifi solo usa DHCP, DNS, web y correo internos |
| ACL 10 en las líneas VTY | R-TECNO, SW-CORE y SW-PLANTA1 | Solo IT puede administrar los equipos en remoto |
| SSH versión 2 | R-TECNO, SW-CORE y SW-PLANTA1 | Administración remota cifrada, sin Telnet |
| Usuario local y `login local` | R-TECNO, SW-CORE y SW-PLANTA1 | Cada acceso remoto pide usuario y contraseña |
| `enable secret` | R-TECNO, SW-CORE y SW-PLANTA1 | Contraseña del modo privilegiado guardada con hash |
| `service password-encryption` | R-TECNO, SW-CORE y SW-PLANTA1 | Ninguna contraseña se ve en claro en la configuración |
| Port-security sticky | SW-CORE y SW-PLANTA1, puertos de PCs | Solo el PC original puede usar su puerto |
| Puertos sin uso en VLAN 999 y apagados | Los tres switches | Nadie puede conectarse a una toma libre |
| Banner MOTD | R-TECNO, SW-CORE y SW-PLANTA1 | Aviso legal de acceso solo para personal autorizado |

## ACL VENTAS-SIN-IT

```
ip access-list extended VENTAS-SIN-IT
 permit icmp 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255 echo-reply
 permit tcp 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255 established
 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
 permit ip any any
!
interface GigabitEthernet0/0.20
 ip access-group VENTAS-SIN-IT in
```

| Línea | Efecto |
| --- | --- |
| `permit icmp ... echo-reply` | Deja pasar las respuestas de Ventas a los ping que hace IT |
| `permit tcp ... established` | Deja pasar las respuestas de las conexiones TCP que abre IT hacia Ventas |
| `deny ... 192.168.20.0 ... 192.168.30.0` | Bloquea todo lo demás que va de Ventas a IT |
| `permit ip any any` | Todo lo demás pasa, servidores, Administración, Toledo e Internet |

Se aplica **de entrada en la subinterfaz de Ventas**, lo más cerca posible del origen, para que el tráfico bloqueado no llegue a recorrer el router.

### Corrección: IT no podía llegar a Ventas

En la primera versión la ACL solo tenía el `deny` y el `permit ip any any`. Al probar un ping de PC-IT1 a PC-VEN1 salió *Request timed out* en los 4 paquetes. El ping llegaba a Ventas, pero la respuesta salía de la red 192.168.20.0 hacia la 192.168.30.0 y el `deny` la descartaba. En la práctica el bloqueo funcionaba en los dos sentidos.

Para que solo se bloquee lo que **empieza** en Ventas se añadieron las dos líneas `permit` antes del `deny`. La primera deja pasar los `echo-reply` del ping. La segunda, con `established`, deja pasar los segmentos TCP que llevan el bit ACK, que son las respuestas a conexiones abiertas desde IT. Una conexión nueva desde Ventas lleva solo SYN, así que sigue bloqueada. La prueba 28 de [09 Pruebas](09-pruebas.md) muestra el antes y el después.

## ACL WIFI-LIMITADA

```
ip access-list extended WIFI-LIMITADA
 permit udp any any eq bootps
 permit udp 192.168.50.0 0.0.0.255 host 192.168.40.2 eq domain
 permit tcp 192.168.50.0 0.0.0.255 host 192.168.40.3 eq www
 permit tcp 192.168.50.0 0.0.0.255 host 192.168.40.3 eq smtp
 permit tcp 192.168.50.0 0.0.0.255 host 192.168.40.3 eq pop3
 deny ip 192.168.50.0 0.0.0.255 192.168.0.0 0.0.255.255
 permit ip any any
!
interface GigabitEthernet0/0.50
 ip access-group WIFI-LIMITADA in
```

| Orden | Línea | Efecto |
| --- | --- | --- |
| 1 | `permit udp any any eq bootps` | Deja pasar el DHCP, si no, los dispositivos wifi no tendrían IP |
| 2 | `... host 192.168.40.2 eq domain` | DNS al servidor central |
| 3 | `... host 192.168.40.3 eq www` | Web interna |
| 4 y 5 | `... eq smtp` y `eq pop3` | Correo, enviar y recibir |
| 6 | `deny ... 192.168.0.0 0.0.255.255` | Bloquea cualquier otra cosa hacia las redes internas |
| 7 | `permit ip any any` | Lo que queda, es decir Internet, pasa |

El **orden importa**. Si la línea 6 estuviera la primera, bloquearía también el DNS y la web, porque la primera línea que coincide es la que manda.

## Administración remota solo por SSH y solo desde IT

```
ip domain-name tecnomadrid.es
ip ssh version 2
username admin secret <oculto>
access-list 10 permit 192.168.30.0 0.0.0.255
!
line vty 0 4
 access-class 10 in
 login local
 transport input ssh
```

| Línea | Efecto |
| --- | --- |
| `ip domain-name` y las claves RSA | Necesarias para generar el certificado de SSH |
| `transport input ssh` | Solo se acepta SSH, Telnet queda deshabilitado |
| `login local` | Pide el usuario y la contraseña creados en el propio equipo |
| `access-class 10 in` | Solo se aceptan conexiones que vengan de la red de IT, 192.168.30.0/24 |

## Port-security

```
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
```

El switch aprende la MAC del primer equipo que se conecta y la guarda en la configuración. Con los valores por defecto, solo se permite **1 MAC por puerto** y, si se conecta otro equipo, el puerto pasa a **err-disabled**, es decir, se apaga.

MAC aprendidas en el proyecto:

| Switch | Puerto | Equipo | MAC sticky |
| --- | --- | --- | --- |
| SW-CORE | Fa0/1 | PC-ADMIN1 | 0001.42E9.D90D |
| SW-CORE | Fa0/2 | PC-ADMIN2 | 000C.CF34.8E17 |
| SW-PLANTA1 | Fa0/1 | PC-VEN1 | 0090.2B55.4EAC |
| SW-PLANTA1 | Fa0/2 | PC-VEN2 | 0001.43AD.074C |
| SW-PLANTA1 | Fa0/5 | PC-IT1 | 0060.7002.DA80 |
| SW-PLANTA1 | Fa0/6 | PC-IT2 | 0060.5C9E.8747 |

## Matriz de tráfico permitido

| Origen ↓ · Destino → | Admin 10 | Ventas 20 | IT 30 | Servidores 40 | Toledo 60 y 70 | Internet |
| --- | --- | --- | --- | --- | --- | --- |
| **Admin 10** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Ventas 20** | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ |
| **IT 30** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Wifi 50** | ❌ | ❌ | ❌ | Solo DNS, web y correo | ❌ | ✅ |
| **Toledo 60 y 70** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

## Mejoras pendientes

Revisando la configuración completa he encontrado puntos que todavía se pueden reforzar:

| Equipo | Qué falta | Mejora |
| --- | --- | --- |
| R-TOLEDO | No tiene `enable secret`, ni SSH, ni usuario local, y sus líneas VTY tienen `login` sin contraseña | Aplicar el mismo bloque de seguridad que en R-TECNO |
| SW-TOLEDO | No tiene IP de gestión ni SSH | Crear una VLAN de gestión en Toledo y configurar SSH |
| Líneas VTY 5 a 15 de los switches | Tienen `login` sin restricciones | Aplicarles también `access-class 10`, `login local` y `transport input ssh` |
| Port-security | Usa los valores por defecto | Indicar `maximum 1` y `violation restrict` para que quede explícito y registre los intentos |
| Puertos de servidores y del AP | No tienen port-security | Fijar su MAC con sticky |
