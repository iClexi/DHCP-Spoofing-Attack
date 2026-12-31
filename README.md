**English** &nbsp; / &nbsp; [Español](README.es.md)

<h1 align="center">DHCP server trust boundaries</h1>

A valid lease should come from the intended server and include the expected gateway and DNS settings. Compare a client renewal with the approved server path.

I reviewed the screenshots included in this lab. The observations refer to the original material. The December 27, 2026 review involved no live network traffic.

## 1. Identify the server link and the client ports

I inspected VLAN 1 on the switch. `GigabitEthernet0/0` is the trusted link. Both remaining ports show `no ip dhcp snooping trust`. The console confirms that the configuration was saved.

![Identify the server link and the client ports](images/dhcp_snooping_config.png)

## 2. Keep the failed lease request

PC1 cleared the previous settings and requested a lease. The client reported `Can't find dhcp server`. The check remains open. A follow-up test should identify the responding server and compare the gateway and DNS settings before reporting recovery.

![Keep the failed lease request](images/dhcp_after_mitigation.png)

## Verification record

Keep a private copy of the worksheet for new measurements. Use the same device, VLAN and time window. Include the source and date of each observation and leave unverified fields blank.

| Observation | Baseline | After control | Evidence, source and date |
| --- | --- | --- |
| Server identifier | | | |
| Gateway and DNS | | | |
| Trusted path | | | |
| Renewal result | | | |

Account for any legitimate relay. The first visible hop and the logical DHCP server need not have the same address.

[Download the CSV worksheet](docs/observations.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/csbss/CBS220/CLI-Guide/b_220CLI/ip_dhcp_snooping_commands.pdf#page=8)

---

[MIT](LICENSE) for original contributions by Michael Robles. Third-party code, brands and assets retain their own terms.
