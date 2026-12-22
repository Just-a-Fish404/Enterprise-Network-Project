# TESTS



|Test|Expected Results|Pass/Fail/TBD|
|-|-|-|
|Communication within VLANs|Devices in the same VLAN can communicate.|Pass|
|Inter-VLAN communication|Devices in different VLANs can communicate.|Pass|
|Site to site communication|Devices can communicate across the WAN connection.|Pass|
|HQ and Remote DHCP allocation|All devices on both sites can obtain a DHCP address.|Pass|
|Switching failover|Connectivity is maintained in the event of a core switch failure.|Pass|
|HSRP failover|The standby core switch becomes the active gateway when the primary core switch fails.|Pass|
|Router/WAN failover|Traffic automatically reroutes through the alternative HQ router if the primary router fails.|TBD|



# Future considerations



## Switching Failover



Currently switching failover has been verified if an entire switch fails or if a redundant link is disconnected. However, more testing should be done to evaluate failover during partial fails.



## Router/WAN Failover

The HQ routers have redundant connections to the remote site. Router failover testing has not been completed. Future testing could validate if the alternative WAN path can be used to maintain connection when the primary path becomes unavailable.

