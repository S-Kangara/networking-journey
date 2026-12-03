# Network Devices

*Week 1 · Networking foundations · Networking Journey*

## 1. Overview

| Device | OSI layer | Main job | Uses which address |
|---|---|---|---|
| Hub | 1 (Physical) | Repeats incoming signals out of every other port | None |
| **Switch** | 2 (Data Link) | Forwards frames only to the correct port | MAC address |
| **Router** | 3 (Network) | Connects different networks, chooses the best path | IP address |
| Access Point | 1–2 | Lets wireless devices join the wired LAN | MAC address |
| Modem | 1 (Physical) | Converts signals between the ISP line and your network | None |
| Firewall | 3–7 | Allows or blocks traffic using rules | IP, ports, applications |

## 2. Hub

- Receives a signal on one port and **repeats it out of all other ports**
- No intelligence: it does not know who the data is for
- All ports share one collision domain, so performance drops as devices increase
- Mostly obsolete, replaced by switches

## 3. Switch ★

- Learns the **MAC address** of the device on each port and stores it in a **MAC address table**
- Forwards a frame **only to the port** where the destination lives
- Each port is its own collision domain
- Connects devices inside one LAN: PCs, printers, servers, access points
- A **Layer 3 switch** can also route between VLANs

## 4. Router ★

- Connects **different networks** (for example, your LAN to the internet)
- Reads the **destination IP address** and uses its **routing table** to pick the best path
- Does not forward broadcasts, so it separates **broadcast domains**
- Acts as the **default gateway** for devices in a LAN

## 5. Access Point (AP)

- Provides **Wi-Fi** so wireless devices can join the wired network
- Usually connects to a switch with a cable
- **Wireless router** at home = router + switch + access point in one box

## 6. Modem

- Converts between the signal type used by the ISP (fibre, cable, DSL) and the digital signal used inside your network
- Home "ISP boxes" are often a modem and router combined

## 7. Firewall

- Filters traffic between networks using **rules** (allow or deny)
- Can be **hardware** (a dedicated box) or **software** (on a PC or server)
- A **stateful** firewall tracks connections and allows replies to traffic that was started from inside
- Typically sits between the inside network and the internet

## 8. Typical home or small office path

```
Internet ── ISP line ── Modem ── Router/Firewall ── Switch ── PCs
                                        │
                                  Access Point ── Phones, laptops
```

## 9. Lab idea (Packet Tracer)

1. Build one LAN with a **hub** and 3 PCs, and another with a **switch** and 3 PCs.
2. Use **Simulation mode** and send a ping from PC1 to PC2 in both.
3. Observe: the hub sends the packet out of every port, the switch (after learning) sends it only to the right port.

## 10. Self-check

- [ ] I can explain the difference between a hub and a switch
- [ ] I can explain the difference between a switch and a router
- [ ] I know which layer and address each device uses
- [ ] I can explain what an access point, modem and firewall do
- [ ] I can draw the typical home network path from memory
