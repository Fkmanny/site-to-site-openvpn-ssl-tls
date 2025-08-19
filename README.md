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

### **Configuration & Screenshots**

#### **Step 1: Certificate Authority & Certificates (King - Server)**
- Created a Certificate Authority (**KingCA**)  
- Generated **Server Certificate (King_server_cert)** and **Client Certificate (King_client_cert)**  
- Exported **KingCA** and **King_client_cert** for Site B  

![Certificate Authority](screenshots/openvpn-01-ca.png)  
*Certificate Authority created on King firewall*

![Certificates](screenshots/openvpn-02-certificates.png)  
*Server and client certificates generated on King*

---

#### **Step 2: OpenVPN Server Configuration (King - Server)**
- Navigated to **VPN > OpenVPN > Servers**  
- Added a new server with:  
  - Mode: **Peer-to-Peer (SSL/TLS)**  
  - Interface: **WAN (UDP/1194)**  
  - Tunnel Network: `10.0.237.0/24`  
  - Peer CA: **KingCA**  
  - Server Certificate: **King_server_cert**  
  - IPv4 Local Network: `172.16.237.0/24`  
  - IPv4 Remote Network: `192.168.237.0/24`  

![OpenVPN Server Settings](screenshots/openvpn-03-server.png)  
*OpenVPN server configured on King with SSL/TLS*

---

#### **Step 3: Client-Specific Override (King - Server)**
- Added override for **Site B** with:  
  - Common Name: **internal** (matching client certificate CN)  
  - IPv4 Remote Network: `192.168.237.0/24`  

![Client-Specific Override](screenshots/openvpn-04-override.png)  
*Client-specific override for Site B network*

---

#### **Step 4: OpenVPN Client Configuration (Site B)**
- Imported **KingCA** and **King_client_cert** under **System > Certificates**  
- Configured OpenVPN client:  
  - Server Address: **10.174.237.20** (King’s WAN IP)  
  - Peer CA: **KingCA**  
  - Client Certificate: **King_client_cert**  
  - TLS Key: Copied from King’s server  

![OpenVPN Client Settings](screenshots/openvpn-05-client.png)  
*OpenVPN client configuration on Site B with imported certificates*

---

#### **Step 5: Firewall Rules**
- **King (Server):**  
  - Allowed UDP/1194 on WAN  
  - Added pass rule on OpenVPN interface for `192.168.237.0/24`  

- **Site B (Client):**  
  - Allowed traffic from `172.16.237.0/24` via OpenVPN  

![OpenVPN Firewall Rules](screenshots/openvpn-06-firewall.png)  
*Firewall rules configured on both King and Site B for OpenVPN traffic*

---

#### **Step 6: Testing & Validation**
- Verified VPN status: OVPNC1 shown as **connected**  
- Successfully pinged `172.16.237.30` (Desk01 on King LAN) from `192.168.237.30` (Desk02 on Site B LAN)  

![VPN Connection Status](screenshots/openvpn-07-status.png)  
*OpenVPN tunnel successfully established between King and Site B*

![Ping Test](screenshots/openvpn-08-ping.png)  
*Successful cross-LAN ping test between King and Site B networks*

---

### **Observations and Challenges**
1. **Certificate Mismatch:**  
   - Initial connection failed due to CN mismatch. Resolved by ensuring **Common Name (internal)** matched between server override and client certificate.  

2. **Firewall Blocking Traffic:**  
   - Packets were dropped until explicit **OpenVPN pass rules** were added on both sides.  

---

### **Key Takeaways**
- SSL/TLS provides flexibility and strong security for multi-site VPNs.  
- **Client-specific overrides** are critical for proper routing of remote subnets.  
- Always verify **certificate details (CN, validity, CA)** to avoid mismatches.  

---

### **How to Reproduce**
1. **Requirements:**  
   - Two pfSense firewalls (King = Server, Site B = Client)  
   - Each firewall with WAN/LAN interfaces configured  
   - Test VMs on both LANs  

2. **Steps:**  
   ```bash
   # Step 1: Certificates (King)
   System > Certificates > Authorities > Add KingCA
   Generate King_server_cert (Server) & King_client_cert (User)
   Export KingCA and King_client_cert to Site B

   # Step 2: OpenVPN Server (King)
   VPN > OpenVPN > Servers > Add
   Mode: Peer-to-Peer (SSL/TLS)
   Interface: WAN, Port: UDP/1194
   Tunnel: 10.0.237.0/24
   Local: 172.16.237.0/24
   Remote: 192.168.237.0/24
   Peer CA: KingCA
   Server Cert: King_server_cert

   # Step 3: Client-Specific Override (King)
   VPN > OpenVPN > Client Specific Overrides
   Add: CN=internal
   Remote Subnet: 192.168.237.0/24

   # Step 4: OpenVPN Client (Site B)
   Import KingCA & King_client_cert
   VPN > OpenVPN > Clients > Add
   Server: 10.174.237.20
   Peer CA: KingCA
   Client Cert: King_client_cert
   TLS Key: Copied from King

   # Step 5: Firewall Rules
   King: Allow UDP/1194 on WAN, allow OpenVPN traffic
   Site B: Allow OpenVPN traffic from 172.16.237.0/24

   # Step 6: Testing
   Status > OpenVPN > Verify OVPNC1 Connected
   Ping 172.16.237.30 from 192.168.237.30
