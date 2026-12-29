# 07 · IoT en el CPD

[← Volver al índice](../README.md)

## Objetivo

Controlar quién entra en el CPD, la sala donde están los servidores. Solo el personal de IT puede abrir la puerta, y cada vez que se abre se enciende la cámara.

## Dispositivos

| Dispositivo | Tipo | IP | Función |
| --- | --- | --- | --- |
| LECTOR-CPD | Lector RFID | 192.168.50.15 | Lee la tarjeta que se le acerca |
| PUERTA-CPD | Puerta | 192.168.50.13 | Se bloquea o desbloquea |
| CAMARA-CPD | Webcam | 192.168.50.14 | Graba cuando se abre la puerta |
| TARJETA-IT | Tarjeta RFID | No aplica | Tarjeta del personal de IT, ID 1001 |
| TARJETA-VISITA | Tarjeta RFID | No aplica | Tarjeta de visitas, ID 1002 |

Los tres dispositivos se conectan por wifi a la VLAN 50 y se registran en el **servidor IoT**, que está activado en SRV-RADIUS, en 192.168.50.2.

## Reglas del servidor IoT

| Regla | Condición | Acciones |
| --- | --- | --- |
| abrir | El lector lee la tarjeta con ID **1001** | El lector marca el acceso como válido, la puerta se **desbloquea** y la cámara se **enciende** |
| cerrar | El lector tiene una tarjeta con ID **distinto de 1001** y está en estado de espera | La puerta se **bloquea** y la cámara se **apaga** |

## Comportamiento esperado

| Prueba | Resultado |
| --- | --- |
| Acercar TARJETA-IT al lector | El lector marca acceso válido, la puerta se desbloquea y la cámara se enciende |
| Acercar TARJETA-VISITA al lector | La puerta sigue bloqueada y la cámara apagada |

En Packet Tracer se prueba manteniendo pulsada la tecla Alt y arrastrando la tarjeta hasta el lector.

## Por qué el IoT va en la VLAN 50

Los dispositivos IoT suelen ser poco seguros. Al estar en la VLAN de wifi, les afecta la ACL WIFI-LIMITADA y no pueden llegar a los PCs de Administración, Ventas ni IT. Si alguien comprometiera la cámara, no podría saltar desde ahí al resto de la red.

## Mejora prevista

Lo ideal sería una VLAN solo para IoT, separada también de la wifi de los empleados.
