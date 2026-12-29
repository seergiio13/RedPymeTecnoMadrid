# 06 · Wifi y RADIUS

[← Volver al índice](../README.md)

## Diseño

| Elemento | Valor |
| --- | --- |
| Punto de acceso | AP-WIFI, Linksys WRT300N en modo punto de acceso |
| IP del punto de acceso | 192.168.50.1 |
| SSID | TECNOMADRID, visible |
| Seguridad | WPA2-Enterprise con cifrado AES |
| Servidor de autenticación | SRV-RADIUS, 192.168.50.2, puerto 1645 |
| VLAN | 50 WIFI |
| DHCP | Lo da SRV-CENTRAL a través del relay. El DHCP propio del Linksys está desactivado |

## Por qué WPA2-Enterprise y no una contraseña compartida

Con WPA2-Personal todos los empleados comparten la misma clave y, si alguien se va de la empresa, hay que cambiarla en todos los dispositivos. Con **WPA2-Enterprise** cada persona entra con su propio usuario. El punto de acceso no decide nada: pregunta al servidor RADIUS si el usuario y la contraseña son correctos. Para dar de baja a alguien basta con borrar su usuario en el servidor.

## Cómo funciona la autenticación

1. LAPTOP1 se conecta al SSID TECNOMADRID y manda su usuario, empleado1.
2. AP-WIFI reenvía la petición a SRV-RADIUS, protegida con una clave compartida entre los dos.
3. SRV-RADIUS comprueba el usuario y responde aceptar o rechazar.
4. Si se acepta, el portátil se asocia y pide IP por DHCP, y recibe una de la red 192.168.50.0/24.

## Configuración en SRV-RADIUS, servicio AAA

| Campo | Valor |
| --- | --- |
| Cliente | AP-WIFI, 192.168.50.1 |
| Tipo de servidor | RADIUS |
| Clave compartida | De laboratorio, no se publica |
| Usuarios | empleado1, empleado2 e iot |

| Usuario | Dispositivo que lo usa |
| --- | --- |
| empleado1 | LAPTOP1 |
| empleado2 | MOVIL1 |
| iot | Dispositivos IoT del CPD |

## La wifi tiene acceso limitado

Los dispositivos wifi pueden estar en manos de cualquiera, así que la VLAN 50 solo puede usar los servicios imprescindibles de la red interna y salir a Internet. El detalle está en la ACL WIFI-LIMITADA, en [08 Seguridad](08-seguridad.md).

## Comandos para comprobarlo

| Prueba | Resultado esperado |
| --- | --- |
| Pestaña PC Wireless de LAPTOP1 | Conectado a TECNOMADRID con buena señal |
| `ipconfig` en LAPTOP1 | IP 192.168.50.x, puerta de enlace 192.168.50.254 |
| Navegador a http://www.tecnomadrid.es en LAPTOP1 | Se abre, la web interna está permitida |
| `ping 192.168.30.10` desde LAPTOP1 | Falla, la wifi no llega a IT |
