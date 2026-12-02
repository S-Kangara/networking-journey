# Client/Server, Internet vs Intranet, Network Topologies

*Week 1 · Networking foundations · Networking Journey*

## 1. Client / Server model

| Role | What it does | Example |
|---|---|---|
| **Client** | Requests a service or data | Your phone's browser asking for a web page |
| **Server** | Receives requests and replies with the service or data | A web server sending the page back |

How it works:

```
Client  ── request ──▶  Server
Client  ◀── response ──  Server
```

A single device can be both. A PC is a client when browsing, and a server when it shares a folder with others.

Common servers: web, email, file, DNS, DHCP.

## 2. Internet vs Intranet

| | Internet | Intranet |
|---|---|---|
| Access | Open to everyone | Private, only authorised users |
| Scope | Global network of networks | One organisation (company, university) |
| Owned by | No single owner | The organisation |
| Example | Websites, YouTube | Staff portal, internal HR system |

**Extranet** (bonus): an intranet partly opened to trusted outsiders, such as suppliers or partners.

## 3. Network topologies

A **topology** is the layout of how devices are connected. It can be **physical** (real cables and devices) or **logical** (how data flows).

| Topology | Layout | Pros | Cons |
|---|---|---|---|
| **Star** | Every device connects to a central switch | Easy to add or remove devices, one failure does not break the others | The central switch is a single point of failure |
| **Bus** | All devices share one main cable | Cheap, simple | One cable fault stops everything, performance drops as devices grow |
| **Ring** | Devices form a loop | Orderly data flow | One break can disrupt the ring |
| **Mesh** | Devices connect to many others | Very reliable, many alternate paths | Expensive, complex |
| **Hybrid** | A mix of two or more topologies | Flexible for large networks | More complex to manage |

**Most common today:** Star (LANs with a switch).
**Mesh** is used where reliability matters, such as the core of service provider networks.

## 4. Lab: Star topology in Packet Tracer

1. Add 3 PCs and 1 switch (2960).
2. Connect each PC to the switch with copper straight-through cables.
3. Set IPs: `192.168.1.1`, `192.168.1.2`, `192.168.1.3`, all with mask `255.255.255.0`.
4. From PC1 open Command Prompt and run `ping 192.168.1.2` and `ping 192.168.1.3`.
5. Expected result: replies from both. Save the `.pkt` file to the repo.

## 5. Self-check

- [ ] I can explain client and server with a real example
- [ ] I can state two differences between the internet and an intranet
- [ ] I can name the 5 topologies and one pro and con of each
- [ ] I know which topology is most common in modern LANs, and why
- [ ] I built the star topology lab and the pings worked
