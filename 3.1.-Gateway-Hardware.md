<h2>Gateway Hardware</h2>

## Overview:
The gateway hardware is divided into two categories: 
- Local Radio Module
- Network Radio Module

Here we have the local radio which communicates with the node modules over a given radio protocol (such as LoRa), this is a generally a long range, but low bandwidth connection. This means it can transmit data far and for a low "cost", but not much data is sent via this. This is fine, since each node on its own does not produce much data. However, together, the network of them produces significant data, which we wish to get back to the end user.

The network radio module on the other hand, is a high bandwidth but short range radio system and data processor. This unit contains a processor (much more powerful than those on the node modules), which reads the data from all of the nodes, combines it and processes it, then sends it back out on a more accessible (and higher bandwidth) radio system (such as WiFi or directly onto hardwired Ethernet depending on the situation) which gets it to somewhere on the internet where it is easily accessible.

## Modules:
For our purposes these are some of the systems we will use for the categories outlined in the overview.

#### Local Radio Module:
<b>BSFrance LoRa 32u4</b>
- Use: Receive LoRa radio signals from node stations, send data to Network Radio Module
- [Manufacturer Info](https://bsfrance.fr/lora-long-range/1345-LoRa32u4-II-Lora-LiPo-Atmega32u4-SX1276-HPD13-868MHZ-EU-Antenna.html)

#### Network Radio Module:
<b>Raspberry Pi 3B+</b>
- High power compute system with highly flexible data processing and Internet hosting capabilities 
- [General Info](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/)
