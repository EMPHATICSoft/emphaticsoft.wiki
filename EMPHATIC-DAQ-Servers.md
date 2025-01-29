# Documentation for EMPHATIC DAQ Servers

## Overview
The EMPHATIC DAQ (Data Acquisition) system consists of five servers, **daq-05 to daq-09**, designed for efficient data handling and experiment operations. The servers are part of a private DAQ network and can only be accessed remotely through a gateway.

---

## Accessing the DAQ Servers

### Gateway Access
To access a DAQ server, use the following SSH command:
```bash
ssh -J emdaq@ftbf-mc7-gw01.fnal.gov emdaq@emphatic-daq-<server-number>.fnal.gov
```


Replace `<server-number>` with the desired server number (e.g., 05, 06, 07, 08, or 09).

Example for accessing **daq-09**:
```bash
ssh -J emdaq@ftbf-mc7-gw01.fnal.gov emdaq@emphatic-daq-09.fnal.gov
```

**Kerberos-Based Access Control**: Only users with Kerberos principles listed in the `.k5login` file on the server can access it. Currently, access is limited to **Geoff**, **Teresa**, and **Aayush**. To request access, contact **Teresa** or **Aayush**.

---
## Network Architecture

### Setup Overview
The EMPHATIC DAQ system architecture is illustrated in the attached diagram:

<img width="642" alt="daqArch" src="https://github.com/user-attachments/assets/a36adf60-ab43-4941-af12-0fe770f0b8ea" />

1. **Gateway Server**:
   - `ftbf-mc7-gw01.fnal.gov`and `ftbf-mc7-gw02.fnal.gov` acts as the access point for connecting to the DAQ network from external systems.
2. **DAQ Servers**:
   - Five servers (**daq-05 to daq-09**) connected via a private network on the `192.168.xxx.xxx` subnet.
3. **Switch**:
   - A central network switch connects all servers, enabling data transmission between them via the private subnet.

### Data Flow
- Data from the detectors flows through the DAQ servers via the private subnet.
- The **switch** facilitates communication between the servers.

### Server IP Addresses

| Server  | Public IP (eno1)    | Private IP (eno2)   | Speed on eno2 |
|---------|---------------------|---------------------|---------------|
| daq-05  | 131.225.150.209     | 192.168.192.5       | 10 Gbps       |
| daq-06  | 131.225.150.206     | 192.168.192.6       | 1 Gbps        |
| daq-07  | 131.225.150.207     | 192.168.192.7       | 1 Gbps        |
| daq-08  | 131.225.150.208     | 192.168.192.8       | 1 Gbps        |
| daq-09  | 131.225.150.199     | 192.168.192.9       | 1 Gbps        |

**Note**: The 10 Gbps speed on `daq-05` is due to the **10G SFP module** installed in its `eno2` interface and a 10G-capable switch port.


---
### Useful Definitions

- **NIC (Network Interface Card)**: A hardware component that allows a device to connect to a network.
  - **eno1**:
    - Public-facing NIC for connecting to the public network via the gateway.
    - Standard 1 Gbps speed across all servers.
  - **eno2**:
    - Private NIC for inter-DAQ server communication via the private subnet.
    - **daq-05** has 10 Gbps speed due to a 10G SFP module, while other servers operate at 1 Gbps.

- **Gateway**: A server that acts as an access point for connecting to a private network from an external network. In this setup, `ftbf-mc7-gw01.fnal.gov` and `ftbf-mc7-gw02.fnal.gov` are the gateways.
- **Switch**: A device that connects multiple devices on a local network, enabling efficient communication between them.
- **IP Address**: A unique identifier assigned to a device on a network.
- **Subnet**: A subdivision of a network that groups devices together for better management and communication.
- **Ping**: A command-line tool used to test the connectivity between devices.
  - Example:
    ```bash
    ping 192.168.192.8
    ```
- **ifconfig**: A command-line tool used to display or configure network interfaces.
  - Example:
    ```bash
    ifconfig eno2
    ```

---
## Troubleshooting

- **No IP Address on eno2**:
  - Check the NIC configuration using `ifconfig` or `ip addr show eno2`.
  - Verify the NIC is enabled and assigned an IP address.
- **No Physical Connection**:
  - Ensure the Ethernet cable is securely connected between the server and the switch.
  - Use `sudo ethtool eno2` to check the link status (`Link detected: yes`).
- **Ping Failures**:
  - Use the `ping` command to verify connectivity. If it fails, check the IP configuration and physical connections.