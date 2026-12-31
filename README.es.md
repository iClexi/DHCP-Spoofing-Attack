[English](README.md) &nbsp; / &nbsp; **Español**

<h1 align="center">Límites de confianza del servidor DHCP</h1>

Una concesión válida debe proceder del servidor previsto y entregar la puerta de enlace y el DNS esperados. Compara la renovación de un cliente con la ruta del servidor autorizado.

Revisé las capturas que ya acompañaban a este laboratorio. Las observaciones corresponden al material original. La revisión del 27 de diciembre de 2026 no incluyó tráfico en vivo.

## 1. Distinguir el enlace del servidor y los puertos de cliente

En el conmutador revisé la VLAN 1. `GigabitEthernet0/0` figura como enlace de confianza. Los otros dos puertos aparecen con `no ip dhcp snooping trust`. La consola confirma que se guardó la configuración.

![Distinguir el enlace del servidor y los puertos de cliente](images/dhcp_snooping_config.png)

## 2. Conservar la renovación fallida

En PC1 se borraron los datos anteriores y se solicitó una concesión. El cliente respondió `Can't find dhcp server`. La comprobación quedó abierta. En un ensayo posterior habría que identificar el servidor que responde y cotejar puerta de enlace y DNS antes de dar por recuperado el servicio.

![Conservar la renovación fallida](images/dhcp_after_mitigation.png)

## Registro de verificación

Para una nueva medición, guarda una copia privada de la hoja. Usa el mismo equipo, la misma VLAN y el mismo intervalo. Incluye la fuente y la fecha de cada observación y deja sin rellenar lo que no hayas comprobado.

| Observación | Estado inicial | Después del control | Evidencia, origen y fecha |
| --- | --- | --- |
| Identificador del servidor | | | |
| Puerta de enlace y DNS | | | |
| Ruta de confianza | | | |
| Resultado de la renovación | | | |

Ten en cuenta los agentes de retransmisión autorizados. El primer salto visible y el servidor lógico de DHCP pueden tener direcciones distintas.

[Descargar la hoja CSV](docs/observaciones.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/csbss/CBS220/CLI-Guide/b_220CLI/ip_dhcp_snooping_commands.pdf#page=8)

---

[MIT](LICENSE) · [Traducción](docs/LICENSE.es.md) para las aportaciones originales de Michael Robles. Las dependencias, marcas y obras de terceros conservan sus propias condiciones.
