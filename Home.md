This is the HayCAN 2026 Library Wiki, which lists how we interpret the addresses and data packets transmitted by the CAN communication protocol.

[Picture of CAN Packet, color coded]

# Domains 🔴 
The biggest update for our 2026 CAN rover protocol is to group not by devices, but by **domains**. 

We classify 3 domains - Power 🔋, Motor 💨, and Peripheral 🥽 Domains. Any device that identifies as belonging to a domain must implement all packets belonging to that domain's API.

Any device can belong to any combination of the above domains, which will be indicated by a 1 for that bit. Any “master” (only the Jetson at the moment) will belong to no domains. 

A full system broadcast can be done by setting all domain bits high and all UUID to 0. 

A domain broadcast can be done by addressing a single domain and setting the UUID to all 0s. 

When sending a message to an individual device, it will only check the UUID bits. Therefore you can send a message to a device without knowing all its domains.

# UUID 🔵 
The UUID’s will be assigned according to the following convention. This is a purely organizational concept. Note lower groups are higher priority as 0s win arbitration in the CAN protocol.

| First 3 bits | Device Types, 4 bits (up to 15 devices per type) |
|:----------:|:------------:|
| 0x0X        | Master           |
| 0x1X    | High Priority Reserve |
| 0x2X        | Power Distro / Battery Management Boards |
| 0x3X    | BLDC Motor Boards |
| 0x4X        | DC Motor Boards   |
| 0x5X    | Sensor Boards|
| 0x6X        | Miscellaneous   |
| 0x7X    | Low Priority Reserve|

> Examples: Jetson = 0x01 | BMS = 0x21 | Chassis Power Distro = 0x22


# Command ID 🟢 

[Command ID breakdown picture, 1 bit ACK request, 7 bit packetID]

> If 1 bit ACK request is high, the receiver must respond. The packetID describes what the command does, specified by each domain.

The 1st byte of every packet (after address bits) will be the command ID. Commands will be sorted by domain, each domain will have a set of commands that all boards in that domain must respond to. There will also be a universal set of commands. 

All commands will have a corresponding acknowledgement possible. The response packet format will be specified in the wiki. If the sender sets the ACK bit high, the receiver must respond (assuming they belong to the domain corresponding to that command).

