# 05 · NAT e Internet

[← Volver al índice](../README.md)

## El problema

Las redes 192.168.x.x son privadas y no se pueden usar en Internet. El proveedor solo da a TecnoMadrid **una IP pública**, la 200.0.0.1, pero hay decenas de equipos que tienen que navegar.

## La solución: NAT con sobrecarga, o PAT

R-TECNO traduce la IP privada de cada equipo a la única IP pública y distingue cada conexión por el **puerto**. Así todos los equipos salen a la vez con la misma IP.

```
access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface GigabitEthernet0/2 overload
```

| Línea | Para qué sirve |
| --- | --- |
| `access-list 1 ...` | Define qué redes se traducen, todas las 192.168.x.x |
| `source list 1` | Traduce el tráfico que coincide con la ACL 1 |
| `interface GigabitEthernet0/2` | Usa como IP pública la de la interfaz hacia el proveedor |
| `overload` | Muchos equipos comparten una sola IP, distinguidos por puerto |

## Qué interfaces son inside y outside

| Interfaz | Rol |
| --- | --- |
| Gi0/0.10, .20, .30, .40 y .50 | `ip nat inside` |
| Gi0/1, enlace con Toledo | `ip nat inside` |
| Gi0/2, hacia R-ISP | `ip nat outside` |

Marcar Gi0/1 como inside es lo que permite que **Toledo también salga a Internet** a través de Madrid.

La VLAN 99 de gestión **no** es inside, así que los switches no tienen salida a Internet. No la necesitan.

## Simulación de Internet

| Equipo | IP | Papel |
| --- | --- | --- |
| R-ISP | 200.0.0.2 y 100.100.100.1 | Router del proveedor |
| SRV-INTERNET | 100.100.100.10 | Web externa www.internet.com |

## Comandos para comprobarlo

| Prueba | Resultado esperado |
| --- | --- |
| Navegador a http://www.internet.com desde PC-ADMIN1 | Se abre la web externa |
| `ping 100.100.100.10` desde PC-TOL1 | Responde, Toledo también sale a Internet |
| `show ip nat translations` en R-TECNO | Cada conexión aparece traducida a 200.0.0.1 con un puerto distinto |
| `show ip nat statistics` en R-TECNO | Interfaces inside y outside y número de traducciones |
