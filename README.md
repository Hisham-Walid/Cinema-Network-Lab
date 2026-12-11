# Cinema Network Lab

A Computer Networks course project demonstrating DNS, HTTP and NAT overload (PAT) in Cisco Packet Tracer.

## Network topology

```mermaid
flowchart LR
 PC["PC0: 192.168.1.10"] --- S0[Inside switch]
 S0 --- R["Cisco 1941 router / PAT"]
 R --- S1[Outside switch]
 S1 --- DNS["DNS: 203.0.113.5"]
 S1 --- HTTP["HTTP: 203.0.113.10"]
```

## Addressing plan

All interfaces use a /24 subnet mask.

| Device | IPv4 address | Gateway |
|---|---|---|
| PC0 | 192.168.1.10 | 192.168.1.1 |
| Router G0/0 | 192.168.1.1 | — |
| Router G0/1 | 203.0.113.1 | — |
| DNS server | 203.0.113.5 | 203.0.113.1 |
| HTTP server | 203.0.113.10 | 203.0.113.1 |

The outside network uses documentation-only addresses (TEST-NET-3), not real public Internet connectivity.

## Configuration

See [router-config.txt](router-config.txt) for Cisco IOS commands. Enable DNS on Server0 and add an A record mapping `cinema.local` to `203.0.113.10`. Enable HTTP on Server1 and use [index.html](index.html) as the sample page. Set PC0's DNS server to 203.0.113.5.

## Verification

Open the simulation in Cisco Packet Tracer, then use PC0's command prompt to ping 203.0.113.10 and resolve cinema.local using nslookup. Browse to `http://cinema.local` inside the simulator. On the router, run `show ip nat translations` to inspect active translations.

The original project documentation reports successful end-to-end browsing. The simulation has not been independently rerun for this repository.

## Scope

Educational simulation of IPv4 routing, DNS resolution, HTTP and source address/port translation. The ACL selects traffic for NAT; it is not a firewall policy. The sample page is not a functional ticket-booking application.
