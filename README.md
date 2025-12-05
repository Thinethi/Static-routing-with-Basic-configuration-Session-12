**Static Routing Network Project – Packet Tracer**

This repository contains a Cisco Packet Tracer project demonstrating a **multi-router static routing network** with multiple LANs, subnets, and serial inter-router connections.
The goal of the project is to configure **end-to-end connectivity** across four routers using **static routing**, enabling all PCs in the network to communicate.

---

 **Project Overview**

The network includes:

* **4 Routers** (R-01, R-02, R-03, R-04)
* **7 LAN Networks** connected via switches
* **Point-to-Point Serial Connections** between routers
* **Multiple end devices (PC-01 to PC-10)**
* **IPv4 addressing for all network segments**
* **Full static routing configuration on all routers**

The project demonstrates how static routes propagate traffic between networks that are not directly connected.

---

 **Network Topology**

Topology includes:

 **Router R-01 Networks**

* 192.168.1.0/24
* 192.168.2.0/24
* 192.168.3.0/24
* 192.168.4.0/24
* 192.168.5.0/24
* 192.168.6.0/24
* 192.168.7.0/24
* 192.168.10.0/24

 **Router R-02 Networks**

* 192.168.4.0/24
* 192.168.6.0/24
* 192.168.8.0/24
* 192.168.9.0/24
* 192.168.10.0/24

 **Router R-03 Networks**

* 192.168.7.0/24
* 192.168.8.0/24
* 192.168.3.0/24

 **Router R-04 Networks**

* 192.168.9.0/24
* 192.168.10.0/24
* 192.168.8.0/24


 **What This Project Covers**

###  Configuring Router Interfaces (Gigabit & Serial)

Example:

```bash
R1(config)# interface gig0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
```

###  Static Route Configuration

Example:

```bash
R1(config)# ip route 192.168.4.0 255.255.255.0 192.168.3.2
```

###  LAN Connectivity via Switches

Each router connects to access switches with PCs assigned static IPs.

###  Testing with Ping

End-to-end communication tested using:

```bash
ping 192.168.X.X
```



 **How to Use This Project**

1. Open the `.pkt` file in **Cisco Packet Tracer**
2. View router and PC IP configurations
3. Check interface statuses (`show ip interface brief`)
4. View static routes (`show ip route`)
5. Test connectivity between networks using `ping`

---

 **Learning Outcomes**

By completing this project, you will learn:

* How static routing works across multiple routers
* How to configure serial and Gigabit interfaces
* How to design a scalable subnetted network
* How routers forward packets between different networks
* How to verify routing tables and troubleshoot connectivity


