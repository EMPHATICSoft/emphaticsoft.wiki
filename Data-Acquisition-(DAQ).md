# Documentation for EMPHATIC DAQ Servers

## Overview
The EMPHATIC DAQ (Data Acquisition) system consists of four servers, **emphatic-daq-0{5,6,7,9}**, designed for efficient data handling and experiment operations. The servers are part of a private DAQ network and can only be accessed remotely through a gateway.

Additionally, the EMPHATIC online computing infrastructure includes storage, cybersecurity measures, and networking configurations managed under Fermilab's security policies. The system runs **AlmaLinux 9**, with maintenance and updates handled by **Scientific Linux System Engineering (SLAM)**.

---

## Accessing the DAQ Servers

### Gateway Access
The EMPHATIC DAQ system is accessed through two **gateways**: `ftbf-mc7-gw01.fnal.gov` and `ftbf-mc7-gw02.fnal.gov`.
To access a DAQ server, use the following SSH command:
```bash
ssh -J emdaq@ftbf-mc7-gw01.fnal.gov emdaq@emphatic-daq-<server-number>.fnal.gov
```
Replace `<server-number>` with the desired server number (e.g., 05, 06, 07, or 09).

Example for accessing **daq-05**:
```bash
ssh -J emdaq@ftbf-mc7-gw01.fnal.gov emdaq@emphatic-daq-05.fnal.gov
```

In addition to our main group account `emdaq`, we also have additional group users for DAQ development and testing (`emdaqdev` and `emexp`).

**Kerberos-Based Access Control**: Only users with Kerberos principles listed in the `.k5login` file on the server can access it. To request access, contact **Teresa** or **Aayush**.

Users can also request root access by opening a **ServiceNow ticket**. 

---
## Network Architecture

### Setup Overview
The EMPHATIC DAQ system architecture is illustrated in the attached diagram:

<img width="642" alt="daqArch" src="https://github.com/user-attachments/assets/a14130cb-528f-4415-a1dc-a50c5001056e" />

1. **Network Firewell (ACL)**:
   - Direct access to DAQ servers is **prohibited**; all connections must go through a gateway.

2. **Gateway Server**:
   - `ftbf-mc7-gw01.fnal.gov`and `ftbf-mc7-gw02.fnal.gov` acts as the access point for connecting to the DAQ network from external systems.
   - These gateways are shared with **ArCS**

3. **DAQ Servers**:
   - Four servers (**daq-05, daq-06, daq-07, daq-09**) connected via a private network on the `192.168.xxx.xxx` subnet.
   - These servers were originally from **uBoone (mid-2018)**.
   - Each server has **two 10Gb network ports:**
     - One port servers as the **public network interface**.
     - The second port is configured for a **private network managed by EMPHATIC**

**Note**: emphatic-daq-08 was removed from the rack on July 29th 2025.

4. **Switch**:
   - A central network switch connects all servers, enabling data transmission between them via the private subnet.

---
# Networking

- **Managed network (by Fermilab networking)**
  - **VLAN 1233** – Fermilab public connections
    - `131.225.150.192/27`
  - **VLAN 2018** – FTBF-private – if needed

- **Network monitoring**
  - [MRTG SiteMap - Fixed Target](https://mrtg-prod.fnal.gov/MRTG-SiteMap/FixedTarget.html)
  - `s-ftbf-mc7b-1` – EMPHATIC (end of MC7)
  - `s-ftbf-daq-mc7-1` – Lariat (front of MC7)

- **EMPHATIC managed DAQ network**
  - 48-port network switch with 10 Gb uplink available
  - 10 Gb uplink requested for SSD readout

---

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

**Note**: emphatic-daq-08 no longer available. Removed from the rack on July 29th 2025.


---

## Storage & Data Management

### Shared Storage for Operations:

* **emdaq** group account: **150 GB** space (`/exp/emph/daq/emdaq`).
* Controlled access via `~emdaq/.k5login`.
* **Group account for operations**
  * Home area in **NFS (ceph) space**
  * Available on **DAQ and gateway servers**

### Local Disk Array:

* `/data` partition: **15TB RAID10** for raw data and log files.

---

# Operating System and Security

- The DAQ servers run **AlmaLinux 9** with Fermilab context.

- The system is managed by **Scientific Linux System Engineering (SLAM).**

- **Fermilab system administrators ensure the OS meets the Fermilab cybersecurity baseline.**

- **Gateways receive OS patches every ~90 days** by system administrators.  
  - **Best practice**: Do not run anything on the gateways.

- **OS upgrades on DAQ servers are applied only when EMPHATIC agrees.**

- **ACL (Access Control List) governs network access policies.**

- **SLF7 computers (SSD) may be placed on the public network with an exemption.**

---

## Virtual Network Computing (VNC) Access

Currently we have 3 VNC sessions running for the three group users. To securely access DAQ servers with **VNC**, use the following SSH tunnels:

```bash
ssh -J emdaq@ftbf-mc7-gw01.fnal.gov emdaq@emphatic-daq-05.fnal.gov -L 9443:localhost:443
```

```bash
ssh -J emexp@ftbf-mc7-gw01.fnal.gov emexp@emphatic-daq-06.fnal.gov -L 9444:localhost:443
```

```bash
ssh -J emdaqdev@ftbf-mc7-gw01.fnal.gov emdaqdev@emphatic-daq-07.fnal.gov -L 9445:localhost:443
```

Then, open a web browser and navigate to:
```bash
https://localhost:944{3,4,5}
```
VNC sessions are managed using websockify (noVNC). To check VNC status:
```bash
systemctl status vncserver@\:1.service
```
To restart a VNC session:
```bash
systemctl restart vncserver@\:1.service
```

To start/stop a VNC session:
```bash
systemctl start/stop vncserver@\:1.service
```

### Assigned VNC ports and users

Users and ports are assigned in `/etc/tigervnc/vncserver.users`:

| Server | User  | Port | 
|--------|-------|------|
| daq-05 | emdaq |  5901  |
| daq-05 | emdaqdev | 5902 |
| daq-05 | emexp | 5903 |
| daq-06 | emdaqdev | 5904 |
| daq-06 | emexp | 5905 |
| daq-07 | emdaqdev | 5906 |
| daq-07 | emexp | 5907 |
| daq-09 | emdaqdev | 5908 |
| daq-09 | emexp | 5909 |

Configuration and logs are stored in *~emdaq/.vnc*.

**ICEWM preferences go in `~emdaq/.icewm/preferences`**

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
  - Use `ethtool eno2` to check the link status (`Link detected: yes`).
- **Ping Failures**:
  - Use the `ping` command to verify connectivity. If it fails, check the IP configuration and physical connections.

---
## ServiceNow Ticket Requests

For administrative changes, submit a ServiceNow ticket:

- **Configure 2nd network interface**: `RITM2339363`
- **Enable VNC on daq-05**: `RITM2338548`
- **Setup DAQ firewall**: `RITM2336400`
- **Install Linux servers at FTBF MC7**: `RITM2295943`
- **New group users and VNCs**: RITM2530288

For further assistance, contact **Teresa** or **Aayush**.


