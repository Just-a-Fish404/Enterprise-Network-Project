# Enterprise Network Project



A simulated multi-site enterprise network built in Cisco Packet Tracer. Demonstrates VLAN segmentation, inter-VLAN routing, OSPF routing, Centralized DHCP, and network redundancy through HSRP and STP.



## Objectives



* Build a multi-site enterprise network.
* Implement redundant routers and switches using STP, HSRP, and OSPF.
* Configure separate VLANs and subnets for individual departments.
* Configure OSPF and inter-VLAN routing to allow communication between sites and departments.
* Automate IP address allocation with a central DHCP server.
* Verify communication between VLANs, subnets, and sites.



## Network Overview



* Two sites: HQ and Remote.
* Redundant HQ routers, multilayer core switches, and three access switches.
* Remote router, multilayer core switch, and access switch.
* Centralized DHCP server hosted at HQ.
* Department based VLAN segmentation at both sites.



## Network Addressing



|Department|HQ VLAN/Subnet|Remote VLAN/Subnet|
|-|-|-|
|IT|10/10.10.10.0/24|10/10.10.110.0/24|
|Marketing|20/10.10.20.0/24|20/10.10.120.0/24|
|Finance|30/10.10.30.0/24|20/10.10.130.0/24|
|Servers|40/10.10.40.0/24|20/10.10.140.0/24|
|IOT/Printers|50/10.10.50.0/24|50/10.10.150.0/24|



## Technologies



* Cisco Packet Tracer
* OSPF: Dynamic routing between sites and router failover.
* HSRP: Redundant gateways at HQ.
* Rapid PVST+: Layer 2 loop preventions and redundant link management.
* DHCP Relay: Allows devices to obtain IP addresses regardless of subnet or site.
* VLANs: Separates departments into individual broadcast domains.
* Inter-VLAN Routing: Enables communication between VLANS.



## Skills Demonstrated



* VLAN configuration

  * Inter-VLAN routing
* Subnetting
* OSPF routing configuration
* Redundant technologies

  * Spanning-tree (STP) Rapid PVST+ configuration
  * Hot Standby Router Protocol (HSRP) Configuration
* DHCP configuration

