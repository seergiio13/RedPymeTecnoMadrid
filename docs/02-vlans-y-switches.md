# 02 · VLANs y switches

[← Volver al índice](../README.md)

## Por qué VLANs

Cada departamento va en su propia VLAN. Así el tráfico de difusión de un departamento no llega a los demás, y el router puede decidir con ACLs quién habla con quién. Además, si un día Ventas cambia de planta, basta con cambiar la VLAN del puerto, sin recablear.

## VLANs creadas

| VLAN | Nombre | Switches donde existe | Uso |
| --- | --- | --- | --- |
| 10 | ADMINISTRACION | SW-CORE, SW-PLANTA1 | PCs de administración |
| 20 | VENTAS | SW-CORE, SW-PLANTA1 | PCs de ventas |
| 30 | IT | SW-CORE, SW-PLANTA1 | PCs del departamento de IT |
| 40 | SERVIDORES | SW-CORE, SW-PLANTA1 | Servidores internos |
| 50 | WIFI | SW-CORE, SW-PLANTA1 | Punto de acceso, clientes wifi, RADIUS e IoT |
| 60 | TOLEDO-OFICINA | SW-TOLEDO | Oficina de Toledo |
| 70 | TOLEDO-ALMACEN | SW-TOLEDO | Almacén de Toledo |
| 99 | GESTION | SW-CORE, SW-PLANTA1 | Administración remota de los switches |
| 999 | NO-USADA | Los tres switches | Puertos sin uso, todos apagados |

## Cableado y puertos

### SW-CORE · Madrid planta baja · 192.168.99.2

| Puerto | Conectado a | Modo | VLAN | Seguridad |
| --- | --- | --- | --- | --- |
| Gi0/1 | R-TECNO Gi0/0 | Troncal | Todas | No aplica |
| Gi0/2 | SW-PLANTA1 Gi0/1 | Troncal | Todas | No aplica |
| Fa0/1 | PC-ADMIN1 | Acceso | 10 | Port-security sticky |
| Fa0/2 | PC-ADMIN2 | Acceso | 10 | Port-security sticky |
| Fa0/3 a Fa0/22 | Sin uso | Acceso | 999 | Apagados con `shutdown` |
| Fa0/23 | SRV-CENTRAL | Acceso | 40 | Sin port-security |
| Fa0/24 | SRV-WEB | Acceso | 40 | Sin port-security |

### SW-PLANTA1 · Madrid planta 1 · 192.168.99.3

| Puerto | Conectado a | Modo | VLAN | Seguridad |
| --- | --- | --- | --- | --- |
| Gi0/1 | SW-CORE Gi0/2 | Troncal | Todas | No aplica |
| Gi0/2 | Sin uso | Acceso | 999 | Apagado |
| Fa0/1 | PC-VEN1 | Acceso | 20 | Port-security sticky |
| Fa0/2 | PC-VEN2 | Acceso | 20 | Port-security sticky |
| Fa0/3 y Fa0/4 | Sin uso | Acceso | 999 | Apagados |
| Fa0/5 | PC-IT1 | Acceso | 30 | Port-security sticky |
| Fa0/6 | PC-IT2 | Acceso | 30 | Port-security sticky |
| Fa0/7 a Fa0/22 | Sin uso | Acceso | 999 | Apagados |
| Fa0/23 | SRV-RADIUS | Acceso | 50 | Sin port-security |
| Fa0/24 | AP-WIFI | Acceso | 50 | Sin port-security |

### SW-TOLEDO · Toledo

| Puerto | Conectado a | Modo | VLAN | Seguridad |
| --- | --- | --- | --- | --- |
| Gi0/1 | R-TOLEDO Gi0/0 | Troncal | Todas | No aplica |
| Fa0/1 | PC-TOL1 | Acceso | 60 | Sin port-security |
| Fa0/2 | PC-TOL2 | Acceso | 70 | Sin port-security |
| Fa0/3 a Fa0/24 | Sin uso | Acceso | 999 | Apagados |

## Configuración clave

Puerto de acceso de un PC con port-security, en SW-PLANTA1:

```
interface FastEthernet0/1
 switchport access vlan 20
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
```

Troncal hacia el router o hacia el otro switch:

```
interface GigabitEthernet0/1
 switchport mode trunk
```

Puerto sin uso:

```
interface FastEthernet0/3
 switchport access vlan 999
 switchport mode access
 shutdown
```

VLAN de gestión para administrar el switch en remoto:

```
interface Vlan99
 ip address 192.168.99.2 255.255.255.0
ip default-gateway 192.168.99.254
```

## Spanning Tree

Los tres switches usan **PVST**, una instancia de Spanning Tree por VLAN. En esta topología no hay enlaces redundantes entre switches, así que STP no bloquea ningún puerto, pero queda activo por si en el futuro se añade un segundo enlace entre SW-CORE y SW-PLANTA1.

## Comandos para comprobarlo

| Comando | Qué muestra |
| --- | --- |
| `show vlan brief` | VLANs creadas y qué puertos tiene cada una |
| `show interfaces trunk` | Troncales activas y VLANs que dejan pasar |
| `show port-security` | Puertos protegidos, MAC máximas y violaciones |
| `show port-security address` | MAC aprendidas de forma sticky |
| `show ip interface brief` | Estado de todas las interfaces y la IP de la VLAN 99 |

La configuración completa de cada switch está en [configs/](../configs/).
