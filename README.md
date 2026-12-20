# Network Scanning and Service Enumeration

> **Environment:** Kali Linux and an isolated Windows 7 virtual machine.
> **Scope:** Authorized laboratory systems only.

---

## 1. Network Scanning Using Nmap

### 1.1 Basic Network Scanning

Check whether the local host is active.

```bash
nmap -sn localhost
```

Identify running services and their versions.

```bash
nmap -sV localhost
```

Attempt operating system detection.

```bash
sudo nmap -O localhost
```

### 1.2 Nmap Scripting Engine (NSE)

List all installed NSE scripts.

```bash
ls /usr/share/nmap/scripts/
```

Display NSE script documentation.

```bash
nmap --script-help http-title
```

### 1.3 HTTP Enumeration

Retrieve the local website title.

```bash
nmap -p 80,443 --script=http-title localhost
```

Retrieve HTTP response headers.

```bash
nmap -p 80,443 --script=http-headers localhost
```

### 1.4 FTP Enumeration

Identify the local FTP service and version.

```bash
nmap -sV -p 21 localhost
```

### 1.5 SMB Enumeration

Identify the local SMB service version.

```bash
nmap -sV -p 139,445 localhost
```

Display SMB operating system discovery documentation.

```bash
nmap --script-help smb-os-discovery
```

---

## 2. WebMap Setup and Report Visualization

### 2.1 Install Docker

Update the package repository.

```bash
sudo apt update
```

Install Docker.

```bash
sudo apt install -y docker.io
```

Enable and start the Docker service.

```bash
sudo systemctl enable --now docker
```

Verify the Docker service status.

```bash
sudo systemctl status docker
```

### 2.2 Configure WebMap

Create a directory for XML reports.

```bash
mkdir -p /tmp/webmap
```

Start the WebMap container using the original image.


```bash
sudo docker pull reborntc/webmap
sudo docker run -d \
    --name webmap \
    -h webmap \
    -p 127.0.0.1:8000:8000 \
    -v /tmp/webmap:/opt/xml \
    reborntc/webmap
```

Verify the running container.

```bash
sudo docker ps
```

### 2.3 Generate an XML Report

Save local service scan results in XML format.

```bash
nmap -sT -sV -oX /tmp/webmap/myscan.xml localhost
```

### 2.4 Access the WebMap Dashboard

Generate an authentication token.

```bash
sudo docker exec -it webmap /root/token
```

Open the WebMap dashboard.

```text
http://localhost:8000
```

Enter the generated token to access the dashboard.

### 2.5 Manage the WebMap Container

Stop the WebMap container.

```bash
sudo docker stop webmap
```

Start the existing WebMap container.

```bash
sudo docker start webmap
```

---

## 3. SNMP Enumeration and Information Disclosure

### 3.1 Configure SNMP on Windows 7

1. Open **Control Panel**.
2. Navigate to **Programs and Features**.
3. Select **Turn Windows features on or off**.
4. Enable **Simple Network Management Protocol (SNMP)**.
5. Click **OK**.
6. Press `Windows + R`.
7. Enter `services.msc`.
8. Locate **SNMP Service**.
9. Open **Properties → Security**.
10. Click **Add** under Accepted community names.
11. Set Community Rights to **READ ONLY**.
12. Enter a unique laboratory community name.
13. Select **Accept SNMP packets from these hosts**.
14. Add the authorized Kali Linux VM address.
15. Click **Apply → OK**.
16. Restart the **SNMP Service**.

> **Security:** Avoid default community strings and unrestricted write access.

### 3.2 SNMP Protocol Information

| Parameter | Value |
|---|---|
| Protocol | SNMP |
| Full Form | Simple Network Management Protocol |
| Transport Protocol | UDP |
| SNMP Agent Port | 161 |
| SNMP Trap Port | 162 |
| Laboratory Version | SNMPv2c |
| Community Rights | READ ONLY |
| MIB | Management Information Base |
| OID | Object Identifier |

### 3.3 Install SNMP Utilities on Kali Linux

Update the package repository.

```bash
sudo apt update
```

Install SNMP client utilities.

```bash
sudo apt install -y snmp
```

Install the MIB downloader.

```bash
sudo apt install -y snmp-mibs-downloader
```

Download available MIB definitions.

```bash
sudo download-mibs
```

### 3.4 Verify SNMP Service Configuration

Check the local SNMP UDP port.

```bash
sudo nmap -sU -p 161 localhost
```

Check the local SNMP service version.

```bash
sudo nmap -sU -sV -p 161 localhost
```

Display SNMP NSE script documentation.

```bash
nmap --script-help snmp-info
```

> **Note:** The `snmp-info` script uses an SNMPv3 probe.

### 3.5 Configure SNMP MIBs

Open the SNMP configuration file.

```bash
sudo nano /etc/snmp/snmp.conf
```

Locate and comment out the following entry.

```text
# mibs :
```

Add the required MIB modules.

```text
mibs +SNMPv2-MIB:SNMPv2-SMI:SNMPv2-TC
```

Save and exit the configuration file.

```text
Ctrl + O → Enter → Ctrl + X
```

Verify MIB translation.

```bash
snmptranslate -On SNMPv2-MIB::sysUpTime.0
```

### 3.6 Perform Read-Only SNMP Verification

Start a Bash session.

```bash
bash
```

Enter the authorized Windows laboratory VM address.

```bash
read -rp "Windows VM IP: " WIN_IP
```

Enter the configured read-only community name.

```bash
read -rsp "Community name: " COMMUNITY
echo
```

Retrieve the SNMP agent uptime.

```bash
snmpget -v2c -c "$COMMUNITY" "$WIN_IP" SNMPv2-MIB::sysUpTime.0
```

Perform a read-only SNMP walk of the uptime object.

```bash
snmpwalk -v2c -c "$COMMUNITY" "$WIN_IP" SNMPv2-MIB::sysUpTime
```

Clear the temporary session variables.

```bash
unset COMMUNITY WIN_IP
```

### 3.7 Verify the Windows Hostname

Open Command Prompt on the Windows virtual machine.

```cmd
hostname
```

### 3.8 SNMP Security Recommendations

- Use read-only community permissions.
- Avoid default community names.
- Restrict access to authorized management hosts.
- Block unnecessary UDP ports.
- Disable unused SNMP services.
- Prefer SNMPv3 where supported.
- Keep Windows 7 isolated from production networks.

---

## 4. Command Reference

| Command / Option | Description |
|---|---|
| `-sn` | Host discovery |
| `-sT` | TCP Connect scan |
| `-sV` | Service version detection |
| `-sU` | UDP scan |
| `-O` | Operating system detection |
| `-p` | Specify port numbers |
| `-oX` | Save XML output |
| `--script` | Execute NSE scripts |
| `--script-help` | Display NSE documentation |
| `snmpwalk` | Retrieve an SNMP subtree |
| `snmpget` | Retrieve an individual SNMP value |
| `snmptranslate` | Translate MIB names and OIDs |
| `-v2c` | Select SNMP version 2c |
| `-c` | Specify the community name |
| `docker ps` | List running containers |

---
