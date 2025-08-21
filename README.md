# Site-to-Site OpenVPN Configuration Using SSL/TLS

This repository documents a hands-on project to configure a **site-to-site OpenVPN tunnel using SSL/TLS** between two pfSense firewalls. The project demonstrates secure interconnection between two LAN networks.

---

## **Project: Site-to-Site OpenVPN with SSL/TLS**
### **Overview**
Configured a site-to-site OpenVPN connection between two pfSense firewalls:  
- **King (Server)** with LAN: `172.16.237.0/24`  
- **Site B (Client)** with LAN: `192.168.237.0/24`  

The VPN uses SSL/TLS certificates to authenticate both firewalls and establish a secure encrypted tunnel for communication.

---

## Organizational Application

### Importance to Companies
This SSL/TLS-based OpenVPN implementation is vital for creating secure, encrypted connections between geographically dispersed offices. It provides a flexible and scalable solution for integrating branch networks while ensuring data confidentiality and integrity over public internet links.

### Use Case Scenario
A law firm uses this to securely connect its main office and satellite branches, ensuring all inter-office client communications and document transfers are encrypted to maintain attorney-client privilege and meet data protection compliance requirements.

---

### **Configuration & Screenshots**

#### **Step 1: Certificate Authority Setup**
- Created a new Certificate Authority (CA) under **System > Certificates > Authorities**  
- Named it **KingCA** with RSA 2048 and SHA256  
- Valid for 10 years (2025–2035)  

![Certificate Authorities](screenshots/openvpn-01-certificate-authority.png)  
*KingCA created as the internal CA*

---

#### **Step 2: Server and Client Certificates**
- Generated **King_server_cert** (Server Certificate)  
- Generated **King_client_cert** (User Certificate)  
- Exported **KingCA** and **King_client_cert** for Site B  

![Certificates](screenshots/openvpn-02-certificates.png)  
*Server and client certificates created for SSL/TLS authentication*

---

#### **Step 3: OpenVPN Server Configuration (King)**
- Navigated to **VPN > OpenVPN > Servers**  
- Added a new server with:  
  - Mode: Peer-to-Peer (SSL/TLS)  
  - Interface: WAN (UDP/1194)  
  - Tunnel Network: 10.0.237.0/24  
  - Local Network: 172.16.237.0/24  
  - Remote Network: 192.168.237.0/24  

![OpenVPN Server Settings](screenshots/openvpn-03-server.png)  
*OpenVPN server configured on King with SSL/TLS mode*

---

#### **Step 4: Client-Specific Override**
- Added override for Site B:  
  - Common Name: **internal** (matching client certificate)  
  - IPv4 Remote Network: 192.168.237.0/24  

![Client-Specific Override](screenshots/openvpn-04-client-override.png)  
*Client-specific override created for Site B with matching CN*

---

#### **Step 5: Firewall Rules**
- **King (Server):** Allowed UDP/1194 on WAN and added pass rules on OpenVPN interface  
- **Site B (Client):** Allowed traffic from 172.16.237.0/24 via OpenVPN  

![Firewall Rules](screenshots/openvpn-05-firewall.png)  
*Firewall rules configured on both King and Site B for VPN traffic*

---

#### **Step 6: OpenVPN Client Configuration (Site B)**
- Imported **KingCA** and **King_client_cert**  
- Configured OpenVPN client:  
  - Server Address: 10.174.237.20 (King’s WAN)  
  - Peer CA: KingCA  
  - Client Certificate: King_client_cert  
  - TLS Key: Copied from King’s server  

![OpenVPN Client Settings](screenshots/openvpn-06-client.png)  
*Site B configured as OpenVPN client with King’s certificates and TLS key*

---

#### **Step 7: VPN Connection Status**
- Verified VPN connection under **Status > OpenVPN**  
- Observed **OVPNC1** showing as *Connected*  

![VPN Status](screenshots/openvpn-07-status.png)  
*Site-to-Site VPN successfully established between King and Site B*

---

#### **Step 8: Testing and Validation**
- Performed ping test:  
  - From **192.168.237.30 (desk02)** → **172.16.237.30 (desk01)**  
  - Ping successful, confirming tunnel routing worked  

![Ping Test](screenshots/openvpn-08-ping.png)  
*Ping test successful between Site B and King LAN across VPN tunnel*

---

### **Observations and Challenges**
1. **Certificate Mismatch:** Site B initially failed to connect due to a CN mismatch. Fixed by ensuring the Common Name matched in both client cert and server override.  
2. **Firewall Blocking Traffic:** Some packets were dropped until explicit pass rules were added on the OpenVPN interfaces.  

---

### **Key Takeaways**
- SSL/TLS provides flexibility and scalability compared to IPsec for multi-site VPN setups.  
- **Client-specific overrides** are essential for proper routing of remote subnets.  
- Always verify **certificate details (CN, validity)** before deployment.  

---

### **How to Reproduce**
```bash
# Step 1: Create Certificate Authority (King)
System > Certificates > Authorities > Add
- Name: KingCA
- Algorithm: RSA 2048, SHA256
- Validity: 10 years

# Step 2: Create Server and Client Certificates
System > Certificates > Add
- King_server_cert (Server Certificate)
- King_client_cert (User Certificate)

# Step 3: Configure OpenVPN Server (King)
VPN > OpenVPN > Servers > Add
- Mode: Peer-to-Peer (SSL/TLS)
- Interface: WAN, UDP/1194
- Tunnel: 10.0.237.0/24
- Local Net: 172.16.237.0/24
- Remote Net: 192.168.237.0/24

# Step 4: Add Client-Specific Override
VPN > OpenVPN > Client Specific Override
- CN: internal
- Remote Net: 192.168.237.0/24

# Step 5: Configure Firewall Rules
King: Allow UDP/1194 WAN, allow OpenVPN traffic
Site B: Allow 172.16.237.0/24 via OpenVPN

# Step 6: Configure Client (Site B)
VPN > OpenVPN > Clients
- Server: King’s WAN (10.174.237.20)
- CA: KingCA
- Cert: King_client_cert
- TLS Key: Copied from King

# Step 7: Verify VPN Connection
Status > OpenVPN > Check OVPNC1 (Connected)

# Step 8: Test Connectivity
Ping 172.16.237.30 from 192.168.237.30
