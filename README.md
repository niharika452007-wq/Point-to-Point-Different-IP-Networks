#  Point-to-Point Connection with Different IP Networks

## 1. Introduction

A **Point-to-Point Connection** is a network connection in which two devices are directly connected through a communication link.

In this experiment, two computers are connected directly using an Ethernet cable. Each computer is assigned an IP address belonging to a different network.

## 2. Objective

To establish a direct connection between two computers with different IP networks using Cisco Packet Tracer and understand the importance of routing in network communication.

## 3. Components Used

| Component | Description |
|---|---|
| PC0 | First computer |
| PC1 | Second computer |
| Ethernet Cable | Connects both computers |
| Cisco Packet Tracer | Network simulation software |

## 4. Network Topology

Two computers are connected directly using an Ethernet cable.

## 5. IP Address Configuration

The following IP addresses are assigned to the computers.

| Configuration | PC0 | PC1 |
|---|---|---|
| IP Address | `192.168.1.10` | `10.0.0.2` |
| Subnet Mask | `255.255.255.0` | `255.0.0.0` |
| Network ID | `192.168.1.0` | `10.0.0.0` |
| Default Gateway | Not Configured | Not Configured |

## 6. Working Procedure

### Step 1: Add Devices
- Open Cisco Packet Tracer.
- Add two PCs (PC0 and PC1).

### Step 2: Connect Devices
- Select an appropriate Ethernet cable.
- Connect PC0 and PC1 directly.

### Step 3: Configure PC0
- Click PC0.
- Open Desktop → IP Configuration.
- Enter:
  - IP Address: `192.168.1.10`
  - Subnet Mask: `255.255.255.0`

### Step 4: Configure PC1
- Click PC1.
- Open Desktop → IP Configuration.
- Enter:
  - IP Address: `10.0.0.2`
  - Subnet Mask: `255.0.0.0`

### Step 5: Test Connectivity
- Open PC0 → Desktop → Command Prompt.
- Execute:

```bash
ping 10.0.0.2
```

## 7. Expected Output

The ping command fails because both computers belong to different IP networks and no router is configured.

**Result:** Destination is unreachable or the ping request times out.

## 8. Reason for Communication Failure

- PC0 belongs to network `192.168.1.0/24`.
- PC1 belongs to network `10.0.0.0/8`.
- Both computers are connected physically.
- However, there is no router to forward packets between the two networks.

Therefore, direct IP communication is unsuccessful.

## 9. How to Establish Communication

To enable communication between different IP networks, a router must be added between the two computers.

The router should be configured with suitable IP addresses on both interfaces, and the PCs should be assigned the corresponding default gateways.

## 10. Advantages

1. Helps understand different IP networks.
2. Demonstrates the importance of IP addressing.
3. Useful for learning routing concepts.
4. Easy to create and test in Packet Tracer.

## 11. Applications

- Network connectivity experiments.
- Understanding IP addressing.
- Learning subnetting concepts.
- Studying communication between different networks.
- Practising router configuration.

## 12. Conclusion

Successfully created a Point-to-Point connection between two computers using Cisco Packet Tracer with different IP network configurations. The ping test demonstrated that physical connectivity alone is not sufficient for communication between different IP networks. A router is required to enable communication between them.

