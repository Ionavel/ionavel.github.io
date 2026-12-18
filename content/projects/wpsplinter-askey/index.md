---
title: "WPSplinter-askey"
summary: "Port of the public WPSplinter proof of concept to the Askey RTF3505VW, the GPON router Movistar deploys in Spain."
tags: ["wireless", "router", "wps"]
status: "Published"
weight: 2
showToc: false
ShowReadingTime: false
links:
  - { name: "GitHub", url: "https://github.com/Ionavel/WPSplinter-askey" }
  - { name: "Writeup", url: "/posts/wps-rce-on-movistar-router/" }
---

A port of [WPSplinter](https://github.com/ricardojoserf/WPSplinter) to a different hardware
target: my own Askey RTF3505VW. The underlying Broadcom WPS vulnerability was found and reported
by [Quentin Kaiser](https://github.com/qkaiser), and the original proof of concept was written
by Ricardo José RF; this project adapts that public work to another router and is not a new
vulnerability disclosure.

The full process, from getting a shell on the device to adapting the proof of concept, is
documented in the writeup:
[WPS RCE on Movistar Router](/posts/wps-rce-on-movistar-router/).

> [!warning] Research on my own device
> Everything here was done on my own router, on my own network, for educational purposes.
