*This project has been created as part of the 42 curriculum by nildruon.*

# NetPractice

## Description

**NetPractice** is an introductory practical networking project in the 42 curriculum designed to teach the fundamentals of TCP/IP networking through 10 progressively complex simulated network exercises.

In each level, a non-functioning network topology composed of hosts, switches, routers, and the Internet is presented with missing or misconfigured interfaces and routing tables. The goal is to analyze the topology and objectives, compute valid IPv4 addresses, subnet masks, and routing entries, and configure the editable fields so that all required devices can communicate properly.

### Overview of Completed Levels

All 10 training levels have been solved and exported to the root of this repository (`level1.json` through `level10.json`), covering:

- **Levels 1–2:** Direct host-to-host communication within a single subnet and matching subnet masks.
- **Levels 3–4:** Multi-host LANs connected through switches and proper subnet sizing.
- **Levels 5–6:** Routing between multiple subnets through a router, default gateways, and connecting to the Internet.
- **Levels 7–10:** Multi-router topologies, CIDR/VLSM subnetting, static routing tables, default routes (`0.0.0.0/0`), and public vs. private IP addressing.

## Instructions

This project does not require compilation. All exercises are completed using the simulated web-based training interface provided with the subject.

### 1. Running the Training Interface

1. Download and extract the NetPractice archive attached to the 42 project page into a local folder.
2. Launch the local web server and open the interface in your web browser by running the provided script from that folder:
   ```bash
   ./run.sh
   ```

### 2. Completing Levels and Exporting Configurations

1. On the welcome page, enter your **42 login** (`nildruon`) to load your personal network configurations (the **Evaluation** tab can be used to generate random configurations for practice or peer evaluation).
2. For each level (1 to 10), modify the unshaded IP address, subnet mask, and routing table fields to satisfy the objectives displayed at the top of the page.
3. Click **`[Check again]`** to validate your configuration. Use the logs at the bottom of the interface to diagnose issues such as invalid IP addresses, subnet mismatches, or missing gateways.
4. Once a level is solved, click **`[Get my config]`** to download its exported JSON configuration file before moving on to the next level.

### 3. Submission Requirements

- **10 exported configuration files** one per level (`level1.json`, `level2.json`, `level3.json`, `level4.json`, `level5.json`, `level6.json`, `level7.json`, `level8.json`, `level9.json`, and `level10.json`) must be placed directly at the **root of the Git repository**, along with this `README.md`.
- Make sure your 42 login was entered in the training interface before exporting each file, as the configurations are tied to your login.
- **Defense note:** During peer evaluation, you must solve three random levels within a limited time without external tools (only a basic calculator such as `bc` is permitted).

## Resources

### Networking Concepts Studied

- **TCP/IP Addressing (IPv4):** 32-bit addresses divided into network and host portions, network IDs, broadcast addresses, usable host ranges, and private address blocks (RFC 1918: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) vs. public IP addresses.
- **Subnet Masks & CIDR Notation:** Representing network boundaries in dotted-decimal notation (e.g., `255.255.255.0`) and CIDR prefix length (e.g., `/24`), binary AND operations to determine network membership, and Variable Length Subnet Masking (VLSM) to partition networks without overlap.
- **Default Gateways & Routing Tables:** Forwarding packets outside a local subnet via a default gateway, configuring specific static routes and default routes (`0.0.0.0/0`), and understanding longest-prefix match routing decisions.
- **Routers and Switches:** Distinguishing between **switches** (which forward frames within the same local network/subnet without needing IP configuration) and **routers** (which connect distinct subnets/networks, hold an IP address on each interface, and route packets between networks).
- **OSI Model Layers:** Understanding how the **Data Link Layer (Layer 2)** handles local switching within a broadcast domain and how the **Network Layer (Layer 3)** handles IP addressing and end-to-end packet routing across networks.

### References

- [TCP/IP addressing](https://www.geeksforgeeks.org/computer-networks/tcp-ip-model/)
- [subnet masks](https://www.geeksforgeeks.org/computer-networks/role-of-subnet-mask/)
- [default gateways](https://www.geeksforgeeks.org/computer-networks/default-gateway-in-networking/)
- [routers and switches](https://www.geeksforgeeks.org/computer-networks/difference-between-router-and-switch/)
- [OSI layers](https://www.geeksforgeeks.org/computer-networks/open-systems-interconnection-model-osi/)

### AI Usage

AI assistance was used for the following specific tasks:

- **Documentation:** Structuring and drafting this `README.md` file to ensure compliance with the 42 NetPractice subject requirements (first-line attribution, project description, instructions, submission details, and networking concepts/resources).
- **Conceptual Review:** Clarifying networking terminology and reviewing subnetting/routing explanations where needed.

All 10 network level configurations (`level1.json`–`level10.json`) were worked through and verified independently in the NetPractice training interface to ensure full understanding of the underlying addressing and routing logic for peer evaluation.
