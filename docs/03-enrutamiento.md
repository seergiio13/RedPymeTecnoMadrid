# 03 · Enrutamiento

[← Volver al índice](../README.md)

## Enrutamiento entre VLANs con router-on-a-stick

Los switches 2960 son de capa 2 y no enrutan. Para que las VLANs se hablen entre sí, cada router tiene **una sola interfaz física** conectada al switch en modo troncal, dividida en **subinterfaces**, una por VLAN. Cada subinterfaz etiqueta el tráfico con 802.1Q y es la puerta de enlace de su VLAN.

R-TECNO, para la VLAN de Ventas:

```
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.254 255.255.255.0
 ip helper-address 192.168.40.2
 ip nat inside
 ip access-group VENTAS-SIN-IT in
```

| Línea | Para qué sirve |
| --- | --- |
| `encapsulation dot1Q 20` | La subinterfaz atiende las tramas etiquetadas con la VLAN 20 |
| `ip address ...254` | Puerta de enlace de la VLAN 20 |
| `ip helper-address 192.168.40.2` | Reenvía las peticiones DHCP al servidor central |
| `ip nat inside` | Esta red sale a Internet traducida por NAT |
| `ip access-group VENTAS-SIN-IT in` | Filtra lo que entra desde Ventas |

R-TECNO tiene subinterfaces para las VLANs 10, 20, 30, 40, 50 y 99. R-TOLEDO tiene la 60 y la 70.

## OSPF entre Madrid y Toledo

Las dos sedes se conectan por la red 10.0.0.0/30. Las rutas se aprenden con **OSPF de área única**, área 0, en lugar de rutas estáticas. Así, si se añade una red nueva en cualquier sede, el otro router la aprende solo.

R-TECNO:

```
router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.0.0 0.0.255.255 area 0
 default-information originate
```

R-TOLEDO:

```
router ospf 1
 router-id 2.2.2.2
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.60.0 0.0.0.255 area 0
 network 192.168.70.0 0.0.0.255 area 0
```

| Decisión | Motivo |
| --- | --- |
| Router-ID fijo 1.1.1.1 y 2.2.2.2 | Identifica a cada router de forma clara en `show ip ospf neighbor`, sin depender de sus IPs |
| `network 192.168.0.0 0.0.255.255` en R-TECNO | Un solo comando anuncia todas las VLANs de Madrid |
| `default-information originate` | R-TECNO anuncia por OSPF su ruta por defecto, así Toledo sale a Internet a través de Madrid sin configurar nada en R-TOLEDO |

## Ruta por defecto hacia Internet

R-TECNO envía a R-ISP todo lo que no conoce:

```
ip route 0.0.0.0 0.0.0.0 200.0.0.2
```

R-ISP no conoce las redes privadas de TecnoMadrid y no las necesita, porque gracias a NAT solo ve la IP pública 200.0.0.1.

## Tabla de rutas esperada

En R-TOLEDO, con `show ip route`, deben aparecer:

| Tipo | Red | Aprendida por |
| --- | --- | --- |
| C | 10.0.0.0/30, 192.168.60.0/24, 192.168.70.0/24 | Conectadas |
| O | 192.168.10.0, 20.0, 30.0, 40.0, 50.0, 99.0 | OSPF, vía 10.0.0.1 |
| O*E2 | 0.0.0.0/0 | OSPF, ruta por defecto que inyecta R-TECNO |

## Comandos para comprobarlo

| Comando | Qué muestra |
| --- | --- |
| `show ip ospf neighbor` | Vecino OSPF en estado FULL |
| `show ip route` | Rutas conectadas, OSPF y la ruta por defecto |
| `show ip route ospf` | Solo las rutas aprendidas por OSPF |
| `tracert 192.168.60.10` desde un PC de Madrid | El camino pasa por 192.168.10.254 y luego por 10.0.0.2 |
