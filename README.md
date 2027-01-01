**English** &nbsp; / &nbsp; [Español](README.es.md)

# DHCP spoofing and protection with DHCP snooping

PC1 received a valid address for the lab network, but the gateway and DNS settings did not match R-1. The last renewal attempt ended with `Can't find dhcp server`. This guide compares the server configuration, the response received by PC1 and the trusted ports on SW-1.

> This lab ran on an isolated virtual network. Screenshots and results come from the original session. Identifying details have been omitted from the affected examples.

## Lab objective

Distinguish a lease from the authorized server from one supplying different parameters. To check the source I reviewed the settings delivered to the client and the path taken by replies to its port.

## Lab topology

The topology consists of router R-1, switch SW-1, a Kali Linux test host and the affected PC1/VPCS client.

```text
           R-1 (Fa0/0)
                |
              Gi0/0
               SW-1
              /    \
      Gi0/1  /      \  Gi0/2
           Kali     PC1
```

| Device | Role | Interface | Parameter to compare |
| --- | --- | --- | --- |
| R-1 | LAN DHCP server | FastEthernet0/0 | Subnet, exclusions, router and DNS |
| SW-1 | Layer 2 switch | Gi0/0, Gi0/1 and Gi0/2 | Ingress port trust |
| Kali | Test host | eth0 | Alternative source observed |
| PC1 / VPCS | DHCP client | e0 | Assigned IP, gateway and DNS |

## Baseline DHCP server configuration

Before the incident, R-1 acts as the network's legitimate DHCP server. Its configuration lets clients receive an IP address, gateway and DNS settings from the router.

### 1. Inspect the service and address pool

The original pool and domain names included a personal identifier. This example uses `LAN_LAB` and `lab.example` in their place. The placeholders represent the endpoints of both excluded ranges, the subnet and the lab addresses.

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

### 2. Identify the settings PC1 should receive

| Parameter on R-1 | Lab interpretation |
| --- | --- |
| `service dhcp` | Enables the service on the router. |
| `ip dhcp excluded-address` | Excludes two ranges from dynamic allocation. |
| `network` | The pool uses a /24 mask. |
| `default-router` | The address matches the interface on R-1. |
| `dns-server` | The original setting uses the same address as R-1. |
| `lease 0 1` | The configured lease lasts one hour. |

## Settings received by PC1

### 3. Read the lease and its parameters

The lab recorded these commands on VPCS.

```text
dhcp
show ip
```

The following transcript replaces the address fields.

```text
DORA IP <IP_PC1>/24 GW <GW_RECEIVED>
```

The /24 prefix matched the expected mask. The `GW` value identified the other lab host. The report also documents the DNS server change. The `DORA IP` line alone does not show that second field.

### 4. Interpret the DORA exchange

| Phase | What to look for in the record |
| --- | --- |
| Discover | The client requests configuration. |
| Offer | A server offers an address and identifies the offer. |
| Request | The client requests the selected address. |
| ACK | The server confirms the lease and its options. |

The VPCS output summarizes the exchange. To attribute it to a particular server, compare the server identifier and the accepted options.

## Observed impact

In the original test, PC1 accepted gateway and DNS settings from the unauthorized source. This affected both the outbound path and name resolution. The report's `demo.local` example illustrates the effect on a lab query.

## Mitigation with DHCP snooping

The main countermeasure applied on the switch was **DHCP snooping**. It defines which ports are trusted to carry DHCP server replies.

### 5. Mark the server link

| Port | Connected device | DHCP snooping state |
| --- | --- | --- |
| Gi0/0 | R-1, authorized server | Trusted |
| Gi0/1 | Kali, test host | Untrusted |
| Gi0/2 | PC1, client | Untrusted |

The SW-1 configuration enables the control for VLAN 1 and keeps the original interface descriptions.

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

![DHCP snooping on VLAN 1, ports Gi0/0 through Gi0/2 and the SW-1 save confirmation](images/dhcp_snooping_config.png)

I inspected VLAN 1 on the switch. `GigabitEthernet0/0` is the trusted link. Both remaining ports show `no ip dhcp snooping trust`. The console confirms that the configuration was saved.

## Post-mitigation verification

### 6. Request another address on PC1

The lab client cleared its previous settings and requested another lease.

```text
clear ip
dhcp
```

![PC1 clears its settings and reports that it cannot find a DHCP server](images/dhcp_after_mitigation.png)

PC1 cleared the previous settings and requested a lease. The client reported `Can't find dhcp server`. The check remains open. A follow-up test should identify the responding server and compare the gateway and DNS settings before reporting recovery.

| Check | Result in the screenshot |
| --- | --- |
| Clearing the previous settings | `IPv4 address/mask, gateway, DNS, and DHCP cleared` |
| Requesting a lease | `DDD` followed by `Can't find dhcp server` |
| IP, gateway and DNS from R-1 | No assignment visible in that reading. |

## How the mitigation works

DHCP snooping protects the network by filtering DHCP messages according to their ingress port. DHCP Offer and DHCP ACK messages should originate from an authorized server.

This is why the port facing R-1 is marked trusted.

```cisco
ip dhcp snooping trust
```

The ports facing Kali and PC1 are left untrusted.

```cisco
no ip dhcp snooping trust
```

## Conclusion

The configuration separates client ports from the server link. The last PC1 response alone cannot distinguish a dropped offer from a missing response from R-1. A later lease attributable to the correct server is needed to complete the check.

## Verification record

Keep a private copy of the worksheet for new measurements. Use the same device, VLAN and time window. Include the source and date of each observation and leave unverified fields blank.

| Observation | Baseline | After control | Evidence, source and date |
| --- | --- | --- | --- |
| Server identifier | | | |
| Gateway and DNS | | | |
| Trusted path | | | |
| Renewal result | | | |

Account for any legitimate relay. The first visible hop and the logical DHCP server need not have the same address.

[Download the CSV worksheet](docs/observations.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/csbss/CBS220/CLI-Guide/b_220CLI/ip_dhcp_snooping_commands.pdf#page=8)

---

[MIT license](LICENSE)
