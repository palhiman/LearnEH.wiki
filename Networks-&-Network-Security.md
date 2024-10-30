# M1: Network Architecture

## Structure of a Network
+ **Network**- group of _connected devices_.
+ These connected devices need to _find each other on a network_ so that they can talk to each other. To do so they require some kind of addresses which ensures that communication happens with the right device. We call them **IP and MAC addresses**.
+ Communication between connected devices can occur using two type of networks:
1) Local Area Network (LAN) - small area.
2) Wide Area Network (WAN) - large area.

- Network traffic analysis - focus is on **Application and Network Layers**.

## Standard Networking Tools
- **Hub** - a _network device_ -> **broadcast** packets/information **to every device on the network**.
- **Switch** - an _intelligent_ _network device_ that establishes connections between specific devices on a network. -> passes data to the intended destination.

- **Router** - a _network device_ -> connects **multiple networks** together.

- **Modem** - device that **connects router to the internet**. 


![network_diagram](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/s-oBYPbLT42rx92K21cvxQ_611ef444b75147a5a6e61d82c34b0df1_9i07czTUt71fHdJt2WJV-5cS3YvI7Y1YQdOBF4c19c2wYkhrIu_6f5gYEgtzAKr8DArrVLx6QY6AQNHpMTmD410f6kyDVYNdP1x36o6lrmsv_CRG8iTBfcIZz4FA-g01ceMoYuXTJjCbvwf38YBSWVwB?expiry=1728518400000&hmac=asfM-UI7LS3gBEnqLo0nCoDbHblQgwAWwYlMdgkTk6o)


## Cloud Networks
- **Cloud Computing**, the practice of using remote servers, applications and network services that are hosted on the internet instead of on any physical devices.

- **Cloud network**, collection of server or computers that store resources and data in a remote data center and can be access via the internet.

 - 3 main categories of services provided by the Cloud Service Providers (CSP) such as Google, Microsoft, Amazon, etc.
1) **SaaS** - suite of application -> hosted on the Cloud server
2) **IaaS** - **virtual computer components** offered by the CSP that includes _virtual containers_ and _storage_ which are configured remotely through CSP's **API** or **web console**. 
3) **PaaS** - tools that application developers can use to design custom applications.

![service_of_csp](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/oFV1OH67RJOjAed1pXzAuw_6b34b3019d4d448b9c662ebb39970df1_CS_R-042_iass-paas-and-saas.png?expiry=1728518400000&hmac=6x3fY-pBvIdQIAb6Seuosk2TD6ODXaESdMrDGbXw5EM)

## The OSI Model (Open System Interconnection)

![image](https://github.com/user-attachments/assets/6cbd9ffd-7020-4207-b345-3966a7e8ead2)

![image](https://github.com/user-attachments/assets/7ce4b349-6647-4ca6-9368-0b7f48b9a142)

![image](https://github.com/user-attachments/assets/cfc32d6e-c5eb-4fe6-af7c-608945460d43)

![image](https://github.com/user-attachments/assets/b2f863ee-8709-4c1f-95c2-f897f4eef06e)


![image](https://github.com/user-attachments/assets/538481a7-c3a2-4b56-8837-555fd8b4608a)


![image](https://github.com/user-attachments/assets/73f737b8-3f24-4591-85df-474414b49ee4)


![image](https://github.com/user-attachments/assets/7446f353-18be-4ef7-ab3b-14ef0a3ee261)


![image](https://github.com/user-attachments/assets/f907d71b-e162-4e42-a872-a1fab31a8fb3)


## TCP/IP Model (Transmission Control Protocol/Internet Protocol)
- Data packets - a **basic unit of information** traveling from one device to another within a network.
- **Movement** of data packets **indicates** how network is performing. Network performance is **measured** by bandwidth.
- **Bandwidth**is the _amount of data a device receives per unit time_.

- TCP - an **internet communication protocol** allowing _two devices to form a connection and stream data_.
- IP - comprised of set of standards used for **routing and addressing data packets** between devices on the network.
- **Ports** - a _software based location_ which organizes the **sending & receiving** of data between devices on a network.
- **Ports** also _**divide** network traffic into segments **based** on the service that is being used between two devices_.
- Data packets consists of **instructions** telling the _receiving device_ what to do with the information. 
- **Instructions** comes in form of a _port number_. 

- 4 Layers of TCP/IP model



+ Layer-1: Network Access - deals with **creation of data packets** & **transmission** of these packets across a network.
+ Layer-2: Internet - in this layer where **IP addresses** are attached to data packets to indicate the location of sender & receiver. 
- deals with _how networks connect to each other_.
+ Layer-3: Transport - it ** controls the flow of traffic **; _permit or deny communication with other devices_; **keeps information about status of the connection**; also ** error control of packets**.
+ Layer-4: Application - protocols determine how the data packets interact with receiving devices.

![image](https://github.com/user-attachments/assets/6922005c-3b8e-40ca-8991-a1f58aec8ef4)

## Common ports & protocols

![image](https://github.com/user-attachments/assets/9e01baf2-40fc-42a7-9514-4b3792d1b16e)


1. Network layer does following operations:
- organizes the _addressing_ & _delivery_ of data packets across the network from *source* to *destination* device.
- destination IP address is embedded within  the header of each data packet.
- Header information communicates following information:
i) source IP address
ii) size of the packet
iii) which protocol is used

![image](https://github.com/user-attachments/assets/dca71d08-1c8e-4bd9-a133-31da2e8c62e5)

![image](https://github.com/user-attachments/assets/c95620f4-1a23-4830-b359-b1f7bcf5b9b6)

![image](https://github.com/user-attachments/assets/82e96ea9-76c3-415b-bcd9-749c57d87115)


# M2: Network Operations

## Common Network Protocol
### 1. Communication Protocols
- TCP
- UDP
- HTTP
- DNS

### 2. Management Protocols
- SNMP
- ICMP

### 3. Security Protocols
- HTTPS
- SFTP

## *Network Address Translation* (NAT)
- NAT is part of Layer 2 and Layer 3 of the TCP/IP Model.

![image](https://github.com/user-attachments/assets/30f9038c-12c7-4fa4-a6ef-91148b184b71)

## *Dynamic Host Configuration Protocol* (DHCP)
- A *management* protocol.
- an application layer protocol
- works with the router to assign a unique IP address to each device and provide the addresses of the appropriate DNS and default gateway for each device.
- _DHCP server_ operates on *UDP port 67*.
- _DHCP Client_ operates on *UDP port 68*.

## *Address Resolution Protocol* (ARP)
- a network access layer protocol in TCP/IP model.
- translate the IP addresses that are found in data packets into the MAC address of the hardware device.
- Each device on the network performs ARP.
- Each device on the network keeps track of matching IP and MAC addresses in an ARP cache.

## *Post Office Protocol* (POP)
- an application layer protocol
- used for managing and retrieving email from a mail server.

# Wireless Communication Protocols
- Wireless Ethernet Compatibility Alliance (WECA)
- Wi-Fi standards & protocols are based on IEEE 802.11.
 
## Wired Equivalent Privacy (WEP)
- it is wireless security protocol developed in 1999 that provide same level of privacy as any wired network would provide.
- **FLAW** how the encryption was used as it was vulnerable to basic brute force attack.

## Wi-Fi Protected Access (WPA)
- developed in 2003, addressed the **encryption** issues that was present in WEP by using a protocol called **_Temporal Key Integrity Protocol_**(TKIP).
- it included __message integrity check__ that includes __message authentication tag with each transmission__. So, if any _malicious actor_ tries to alter the transmission in any way or resend, WPA's integrity check mechanism will identify the attack and will reject the transmission.
- **FLAW** vulnerable to __KRACK attack__ i.e. malicious actors use key re-installation attack to decrypt transmissions using WPA by inserting themselves in the **WPA Handshake process** and then inserts a new encryption key.

## Wi-Fi Protected Access 2 (WPA2)
- released in 2004 with some improvements over WPA by using Advanced Encryption Standards (AES).
- also improves use of TKIP.
- uses the **Counter Mode Cipher Block Chain Message Authentication Protocol (CCMP)** as it provide **encapsulation** and ensures **message authentication & integrity**.
- **FLAW** also vulnerable to __KRACK attack__.

## Wi-Fi Protected Access 3 (WPA3)
- released in 2018.
- it addresses the authentication handshake vulnerability to KRACK attacks of WPA2.
- uses **Simultaneous Authentication of Equal (SAE)**, which is a **password-authenticated, cipher-key-sharing agreement**.

# M3: Secure against network intrusions
# M4: Security Hardening


