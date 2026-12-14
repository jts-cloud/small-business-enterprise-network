## Network Toplogy

The network consists of one router, one switch, and six endpoint devices.

![Network Topology]([Screenshots/01-network-topology.png](https://github.com/jts-cloud/small-business-enterprise-network/blob/e29088025b4f62d26c1f118b85286b32f103fc47/Screenshots/01-network-topology.png))

## IP Addressing Table

| Department           | VLAN    |                                     | Network              | Gateway      |
|----------------------|-----------------------------------------------|-------------------------------------|
| Administration       | 10      | Group members, orphaned principals  |192.168.10.0/24       | 192.168.10.1 |
| Azure CLI            | 20      | One scope per run                   |192.168.20.0/24       | 192.168.20.1 |
| Resource Graph (KQL) | 30      | Eligible assignments                |192.168.30.0/24       | 192.168.30.1 |

## Network Equipment
| Device            | Purpose                                |
| Cisco 2911        | Inter-VLAN routing and DHCP            |
| Cisco 2960        | VLAN segmentation and switching        |
| Six PCs           | Departmental endpoints                 |
