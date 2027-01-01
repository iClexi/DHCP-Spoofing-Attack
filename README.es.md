[English](README.md) &nbsp; / &nbsp; **Español**

# DHCP Spoofing y protección con DHCP Snooping

PC1 recibió una dirección válida para la red del laboratorio, pero la puerta de enlace y el DNS no eran los de R-1. El último intento de renovación terminó con `Can't find dhcp server`. Aquí se comparan la configuración del servidor, la respuesta que recibió PC1 y los puertos de confianza en SW-1.

> Práctica en una red virtual aislada. Las capturas y los resultados pertenecen al laboratorio original. Los identificadores se han omitido en los ejemplos que los contenían.

## Objetivo del laboratorio

Distinguir una concesión del servidor autorizado de otra que suministra parámetros distintos. Para comprobar el origen revisé la configuración entregada al cliente y la ruta que siguen las respuestas hasta su puerto.

## Topología del laboratorio

La topología utilizada está compuesta por un router R-1, un switch SW-1, una máquina Kali Linux atacante y una víctima PC1/VPCS.

```text
           R-1 (Fa0/0)
                |
              Gi0/0
               SW-1
              /    \
      Gi0/1  /      \  Gi0/2
           Kali     PC1
```

| Dispositivo | Función | Interfaz | Parámetro que se compara |
| --- | --- | --- | --- |
| R-1 | Servidor DHCP de la LAN | FastEthernet0/0 | Red, direcciones excluidas, router y DNS |
| SW-1 | Conmutador de capa 2 | Gi0/0, Gi0/1 y Gi0/2 | Confianza del puerto de entrada |
| Kali | Equipo de prueba | eth0 | Origen alternativo observado |
| PC1 / VPCS | Cliente DHCP | e0 | IP recibida, puerta de enlace y DNS |

## Configuración básica del DHCP legítimo

Antes del ataque, R-1 funciona como servidor DHCP legítimo de la red. Esta configuración permite que los clientes reciban una dirección IP válida, gateway y DNS desde el router.

### 1. Revisar el servicio y el conjunto de direcciones

El nombre del conjunto y el dominio originales contenían un identificador personal. En el ejemplo se sustituyeron por `LAN_LAB` y `lab.example`. Los marcadores representan los extremos de los dos intervalos excluidos, la subred y las direcciones del laboratorio.

```cisco
service dhcp

interface fastEthernet0/0
ip address <IP_R1> 255.255.255.0
no shutdown

ip dhcp excluded-address <RANGE_1_START> <RANGE_1_END>
ip dhcp excluded-address <RANGE_2_START> <RANGE_2_END>

ip dhcp pool LAN_LAB
network <SUBNET> 255.255.255.0
default-router <IP_R1>
dns-server <IP_DNS>
domain-name lab.example
lease 0 1
```

### 2. Identificar las opciones que debe recibir PC1

| Parámetro en R-1 | Lectura del laboratorio |
| --- | --- |
| `service dhcp` | El servicio se habilita en el router. |
| `ip dhcp excluded-address` | Dos intervalos quedan fuera de las asignaciones dinámicas. |
| `network` | La máscara del conjunto es /24. |
| `default-router` | La dirección coincide con la interfaz de R-1. |
| `dns-server` | En la configuración original coincide con la dirección de R-1. |
| `lease 0 1` | La duración configurada es de una hora. |

## Configuración recibida en PC1

### 3. Revisar la concesión y los parámetros

En VPCS se registraron estas consultas.

```text
dhcp
show ip
```

La respuesta se transcribe con los campos de dirección sustituidos.

```text
DORA IP <IP_PC1>/24 GW <GW_RECEIVED>
```

El prefijo /24 coincidía con el esperado. El valor `GW` identificaba al otro equipo del laboratorio. El informe también documenta el cambio del servidor DNS. La línea `DORA IP` por sí sola no muestra ese segundo campo.

### 4. Interpretar el proceso DORA

| Fase | Qué se busca en el registro |
| --- | --- |
| Discover | El cliente solicita una configuración. |
| Offer | Un servidor ofrece una dirección e identifica la oferta. |
| Request | El cliente solicita la dirección elegida. |
| ACK | El servidor confirma la asignación y sus opciones. |

El resultado de VPCS resume el intercambio. Para atribuirlo a un servidor concreto hay que contrastar su identificador y las opciones aceptadas.

## Impacto observado

En la prueba original, PC1 tomó la puerta de enlace y el DNS de la fuente no autorizada. Esto afectó tanto a la ruta de salida como a la resolución de nombres. El caso de `demo.local` del informe ilustra la consecuencia para una consulta de la maqueta.

## Mitigación con DHCP Snooping

La contramedida principal aplicada es **DHCP Snooping** en el switch. Esta protección permite definir qué puertos son confiables para enviar respuestas DHCP.

### 5. Marcar el enlace del servidor

| Puerto | Dispositivo conectado | Estado DHCP Snooping |
| --- | --- | --- |
| Gi0/0 | R-1, servidor autorizado | Confiable |
| Gi0/1 | Kali, equipo de prueba | No confiable |
| Gi0/2 | PC1, cliente | No confiable |

La configuración de SW-1 habilita el control en la VLAN 1 y conserva las descripciones originales de las interfaces.

```cisco
ip dhcp snooping
ip dhcp snooping vlan 1
no ip dhcp snooping information option

interface gigabitEthernet0/0
description Puerto_confiable_hacia_R1_DHCP_legitimo
ip dhcp snooping trust

interface gigabitEthernet0/1
description Puerto_no_confiable_hacia_Kali_DHCP_falso
no ip dhcp snooping trust

interface gigabitEthernet0/2
description Puerto_no_confiable_hacia_VPC_cliente
no ip dhcp snooping trust
```

![DHCP Snooping en la VLAN 1, puertos Gi0/0 a Gi0/2 y guardado de SW-1](images/dhcp_snooping_config.png)

En el conmutador revisé la VLAN 1. `GigabitEthernet0/0` figura como enlace de confianza. Los otros dos puertos aparecen con `no ip dhcp snooping trust`. La consola confirma que se guardó la configuración.

## Verificación posterior a la mitigación

### 6. Solicitar otra dirección en PC1

En el cliente de la maqueta se retiraron los valores anteriores y se solicitó una nueva asignación.

```text
clear ip
dhcp
```

![PC1 borra su configuración y termina sin encontrar un servidor DHCP](images/dhcp_after_mitigation.png)

En PC1 se borraron los datos anteriores y se solicitó una concesión. El cliente respondió `Can't find dhcp server`. La comprobación quedó abierta. En un ensayo posterior habría que identificar el servidor que responde y cotejar puerta de enlace y DNS antes de dar por recuperado el servicio.

| Comprobación | Resultado en la captura |
| --- | --- |
| Retirada de los valores anteriores | `IPv4 address/mask, gateway, DNS, and DHCP cleared` |
| Solicitud de una concesión | `DDD` y después `Can't find dhcp server` |
| IP, puerta de enlace y DNS de R-1 | Sin asignación visible en esa lectura. |

## Explicación técnica de la mitigación

DHCP Snooping protege la red al filtrar mensajes DHCP según el puerto por donde entran. Los mensajes DHCP Offer y DHCP ACK solo deben venir desde un servidor DHCP legítimo.

Por eso se marca como confiable el puerto hacia R-1:

```cisco
ip dhcp snooping trust
```

Y se dejan como no confiables los puertos hacia Kali y PC1:

```cisco
no ip dhcp snooping trust
```

## Conclusión

La configuración representa la separación entre los puertos de cliente y el enlace del servidor. La última respuesta de PC1 no permite distinguir por sí sola entre el descarte de una oferta y la falta de respuesta de R-1. Para cerrar la práctica hace falta una concesión posterior atribuible al servidor correcto.

## Registro de verificación

Para una nueva medición, guarda una copia privada de la hoja. Usa el mismo equipo, la misma VLAN y el mismo intervalo. Incluye la fuente y la fecha de cada observación y deja sin rellenar lo que no hayas comprobado.

| Observación | Estado inicial | Después del control | Evidencia, origen y fecha |
| --- | --- | --- | --- |
| Identificador del servidor | | | |
| Puerta de enlace y DNS | | | |
| Ruta de confianza | | | |
| Resultado de la renovación | | | |

Ten en cuenta los agentes de retransmisión autorizados. El primer salto visible y el servidor lógico de DHCP pueden tener direcciones distintas.

[Descargar la hoja CSV](docs/observaciones.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/csbss/CBS220/CLI-Guide/b_220CLI/ip_dhcp_snooping_commands.pdf#page=8)

---

[Licencia MIT](LICENSE) · [Traducción al español](docs/LICENSE.es.md)
