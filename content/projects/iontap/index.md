---
title: "IonTap"
summary: "A pocket-sized device for authorized network audits: plug it into a port for automatic reconnaissance, or place it inline as a transparent tap."
tags: ["hardware", "networking", "pentesting"]
status: "In development"
weight: 1
showToc: false
ShowReadingTime: false
links:
  - { name: "iontap.net", url: "https://iontap.net" }
---

IonTap is a small network auditing device I'm building for penetration testers, red teams and
IT teams who audit their own networks. It works in two modes:

- **Recon** — plug it into a network port and it runs an automatic reconnaissance of what it finds.
- **Inline** — place it between a machine and the network and it behaves as a transparent tap.

It is still a prototype. The product page is at [iontap.net](https://iontap.net), and I'll
write about the hardware and the design decisions on this blog as it moves forward.

> [!warning] Authorized use only
> IonTap is built for security testing on networks you own or have written permission to audit.
