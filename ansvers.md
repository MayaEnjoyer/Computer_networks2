<h1 align="center">
 <img src="images/intro1.png">
  <br />
Exploring Networking with Cisco Packet Tracer
</h1>

#### In this work, we will do laboratory work on computer networks. This work was created for the purpose of educational content, as an assignment for the discipline "Cloud Technologies" of the Kyiv College of Communications.

>The work was performed by: Bilous Maya, Hubar Maksym, Slyusarchuk Anton, Mykhalyov Vladislav

---

![Computer networks](images/Cloud_Computing1.gif)

#### Before we begin working on the lab assignment, let's compile a glossary of terms.

>Performed by Mykhalyov Vladislav:

<h1 align="center">

    Glossary of terms:

</h1>

| Term (EN)                      | Термін (укр.)                 | Definition (EN)                                                                                                                                                                                                                                                                     |
|--------------------------------|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Bit                            | Біт                           | The smallest indivisible unit of digital information representing a binary state of 0 or 1. All higher data structures are built from bits. Transmission systems ultimately move bits across media as voltage, light, or radio variations.                                          |
| Byte                           | Байт                          | A group of eight bits commonly used to encode a single character or small data unit. Memory and file sizes are usually measured in bytes and multiples (KB, MB, GB). Network protocols often count header sizes in bytes.                                                           |
| Bandwidth                      | Пропускна здатність           | The theoretical maximum capacity of a network link, usually expressed in bps (bits per second). It reflects how “wide” the pipe is, not how much data you actually moved. High bandwidth does not guarantee high throughput if latency, loss, or congestion exist.                  |
| Throughput                     | Пропускний потік              | The actual amount of useful data delivered per unit of time over a network path. It is affected by protocol overheads, retransmissions, congestion, and device performance. Measured under realistic conditions, it often trails behind nominal bandwidth.                          |
| Latency                        | Затримка                      | The time it takes for a data unit to travel from sender to receiver, typically measured in milliseconds. It includes propagation, processing, and queuing delays. Low latency is crucial for real-time applications such as VoIP and online gaming.                                 |
| Jitter                         | Джиттер                       | Variation in latency between successive packets. High jitter causes out-of-order playback in time-sensitive streams and is mitigated by buffering or QoS. Jitter is a key metric for voice and video quality.                                                                       |
| Topology (Physical)            | Топологія (фізична)           | The physical arrangement of cables, devices, and network interfaces. It dictates where wires run and how devices are physically connected. Common physical topologies include star, hybrid, and spine-leaf.                                                                         |
| Topology (Logical)             | Топологія (логічна)           | The flow of data across a network independent of its physical layout. It defines broadcast domains, VLANs, and routing paths. Logical and physical topologies often differ for scalability and manageability.                                                                       |
| Node / Host                    | Вузол / Хост                  | Any addressable device that can send and/or receive data on a network (PCs, servers, phones, IoT). Hosts typically have at least one IP address and a NIC. In IP networking, “host” often means an endpoint rather than a transit device.                                           |
| NIC (Network Interface Card)   | Мережева карта                | The hardware interface that connects a device to the network medium (copper, fiber, or wireless). It handles framing, MAC addressing, and link negotiation. Modern NICs offload tasks like checksums and segmentation to improve performance.                                       |
| Switch                         | Комутатор                     | A Layer-2 device that forwards Ethernet frames based on destination MAC addresses and learns source MACs dynamically. It limits collisions by providing dedicated segments and supports features like VLANs and port security. Switches operate at wire speed on modern hardware.   |
| Router                         | Маршрутизатор                 | A Layer-3 device that connects different IP networks and forwards packets based on routing tables and metrics. Routers enforce boundaries for broadcast domains and can apply NAT, ACLs, and QoS. They’re essential for inter-VLAN and WAN connectivity.                            |
| Access Point (AP)              | Точка доступу                 | A device that provides wireless connectivity (802.11) to clients and bridges them into a wired LAN. Enterprise APs support multiple SSIDs, authentication, roaming, and radio management. They rely on proper RF planning for coverage and capacity.                                |
| Modem                          | Модем                         | A device that converts digital signals to analog (and back) for transmission over traditional WAN media such as cable, DSL, or cellular. It interfaces the customer network to the provider’s line. In many consumer devices, modem, router, and AP are integrated.                 |
| ISP                            | Інтернет-провайдер            | A service provider that offers Internet access and often additional services like DNS, email, and hosting. ISPs allocate public IP addresses, manage peering, and route customer traffic to the global Internet.                                                                    |
| Ethernet                       | Ethernet                      | A family of wired LAN technologies defined by IEEE 802.3 supporting multiple speeds (10 Mbps to 400 Gbps+). Ethernet frames encapsulate higher-layer data and use MAC addressing for local delivery. It dominates enterprise and data-center networking.                            |
| Frame                          | Кадр                          | The Layer-2 PDU containing headers (MAC addresses, EtherType), payload, and trailer (FCS). Frames are used for local delivery within the same broadcast domain. Switches forward frames; routers decapsulate and re-encapsulate them.                                               |
| Packet                         | Пакет                         | The Layer-3 PDU that carries source/destination IP addresses and other control fields. Routers make forwarding decisions based on the packet’s destination IP. When crossing subnets, frames are rebuilt but the packet usually remains unchanged.                                  |
| Segment                        | Сегмент                       | The Layer-4 PDU used by transport protocols (TCP/UDP). A segment includes ports, sequence numbers, and checksums. It allows multiplexing multiple application flows across one IP link.                                                                                             |
| PDU (Protocol Data Unit)       | Протокольна одиниця даних     | A generic term for the data unit used at a given OSI layer (frame, packet, segment). Encapsulation adds headers as data moves down the stack; de-encapsulation removes them on the way up.                                                                                          |
| MAC Address                    | MAC-адреса                    | A 48-bit hardware address burned into NICs and used for Layer-2 delivery. It’s typically represented in hex pairs (e.g., 00:1C:42:2B:60:5A). Switches build CAM tables mapping MACs to ports to efficiently forward frames.                                                         |
| IPv4 Address                   | IPv4-адреса                   | A 32-bit logical address used to identify hosts on an IP network, usually written in dotted-decimal form (e.g., 192.168.1.10). Addressing is split into network and host portions using a subnet mask or CIDR prefix.                                                               |
| Subnet Mask / Prefix           | Маска підмережі / Префікс     | Defines which part of an IPv4 address is the network and which is the host (e.g., /24). Proper subnetting optimizes address usage and controls broadcast domains.                                                                                                                   |
| Default Gateway                | Шлюз за замовчуванням         | The router IP address that a host uses to reach destinations outside its local subnet. If the gateway is unreachable, off-subnet communication fails even if local connectivity works.                                                                                              |
| DNS                            | DNS (система доменних імен)   | Translates human-readable domain names into IP addresses via hierarchical queries. Caching accelerates repeated lookups. DNS underpins nearly all Internet services.                                                                                                                |
| DHCP                           | DHCP                          | Automatically assigns IP configuration (IP, mask, gateway, DNS) to clients using a lease mechanism. It reduces manual errors and supports options for advanced settings. DHCP servers and relays must be reachable for clients to obtain leases.                                    |
| ARP                            | ARP                           | Resolves an IPv4 address to a corresponding MAC address on the local network. Hosts broadcast ARP requests and cache replies to avoid repeated lookups. Inaccurate ARP entries cause delivery failures on the LAN.                                                                  |
| ICMP                           | ICMP                          | Provides control and diagnostic messages (e.g., echo request/reply for ping, destination unreachable). It’s essential for troubleshooting but can be filtered by security policies.                                                                                                 |
| TCP                            | TCP                           | A reliable, connection-oriented transport protocol that establishes a session (three-way handshake), orders segments, and retransmits lost data. It uses flow and congestion control to optimize throughput.                                                                        |
| UDP                            | UDP                           | A connectionless, best-effort transport protocol with minimal overhead. It’s suited for real-time applications (voice, video, gaming) where timeliness is more important than reliability.                                                                                          |
| HTTP/HTTPS                     | HTTP/HTTPS                    | Application protocols used by the web: HTTP on port 80 and HTTPS on port 443 with TLS encryption. HTTPS authenticates servers and protects integrity and confidentiality.                                                                                                           |
| FTP/SFTP                       | FTP/SFTP                      | FTP transfers files using TCP (ports 20/21) but is unencrypted; SFTP uses SSH for secure file transfer on port 22. Many environments prefer SFTP for security compliance.                                                                                                           |
| SSH/Telnet                     | SSH/Telnet                    | SSH provides encrypted remote command-line access (port 22); Telnet is plaintext (port 23) and generally deprecated. SSH supports key-based authentication and tunneling.                                                                                                           |
| VLAN                           | VLAN                          | Logical segmentation of a Layer-2 network into separate broadcast domains on the same switch infrastructure. Improves security and reduces broadcast noise. Inter-VLAN communication requires a Layer-3 device.                                                                     |
| Trunk (802.1Q)                 | Транк (802.1Q)                | A link that carries multiple VLANs by tagging frames with VLAN IDs. Trunks connect switches, APs, or routers that must pass multiple VLANs over one physical interface.                                                                                                             |
| Inter-VLAN Routing             | МіжVLAN-маршрутизація         | Routing between VLANs using a router-on-a-stick or Layer-3 switch SVIs. Enables policy enforcement and segmentation at Layer-3 boundaries.                                                                                                                                          |
| NAT / PAT                      | NAT / PAT                     | NAT translates private IPs to public IPs at network edges; PAT (NAT overload) maps many internal hosts to one public IP using different source ports. This conserves addresses and hides internal structure.                                                                        |
| ACL                            | ACL                           | Ordered rules that permit or deny traffic based on criteria (source/destination IP, ports, protocol). ACLs implement security policies, restrict access, and can shape flows when combined with QoS.                                                                                |
| QoS                            | QoS                           | Techniques to classify, mark, queue, and schedule traffic so critical applications get priority. QoS mitigates congestion and jitter for voice/video while preserving fairness for other flows.                                                                                     |
| OSI Model                      | Модель OSI                    | A seven-layer conceptual model (Physical → Application) that standardizes network functions. It helps isolate issues and map protocols to layers for troubleshooting.                                                                                                               |
| 802.11 (Wi-Fi)                 | 802.11 (Wi-Fi)                | Standards for wireless LANs specifying PHY and MAC operations, channels, and security. Performance depends on signal quality, channel planning, and client density.                                                                                                                 |
| SSID                           | SSID                          | The network name broadcast by an AP to identify a WLAN. SSIDs can be open or secured and map to VLANs in enterprise deployments.                                                                                                                                                    |
| WPA2/WPA3                      | WPA2/WPA3                     | Modern Wi-Fi security protocols providing authentication and encryption (AES). WPA3 improves robustness against offline attacks and offers better protections for open networks.                                                                                                    |


### Now after the dictionary we can move on to doing the laboratory work:

>Performed by Hubar Maksym:

<h1 align="center">

    Laboratory work #1:

</h1>

#### Topic: Packet Tracer - Wireless router and client setup

#### Objectives:
1) Connecting devices
2) Setting up a wireless router
3) Setting up an IP address and checking the connection

### In this lab, we will connect devices to a home wireless router and configure the router to provide IP addresses to network clients.

---

### The first thing we need to do is connect the coaxial cables.

#### To do this, we need to click Connections in the bottom panel of Network Components. Then find the Coaxial type, because it is used to connect the provider/splitter/modem/TV.

![Computer networks](images/Computer_networks1.png)

#### After that, we need to click on Cable Splitter, and select the Coaxial1 port, then click on Cable Modem a second time, and select Port 0.

![Computer networks](images/Computer_networks2.png)

#### Next, we need to select Coaxial again, then click on Cable Splitter and select Coaxial2, then click on TV and select Port 0.

![Computer networks](images/Computer_networks3.png)

#### After that, we need to click on TV and on the Status tab, click ON, after which, if all connections are made correctly, an image (TV program) will appear.

![Computer networks](images/Computer_networks4.png)

### Next, we need to connect the network (Ethernet) cables.

#### To do this, we need to select Copper Straight-Through in Connections. Then click on Cable Modem and select Port 1. And the second click on Home Wireless Router and select the Internet port.

![Computer networks](images/Computer_networks5.png)

#### Next, leave Connections Copper Straight-Through, then click on Office PC and select FastEthernet0 and drag it to Home Wireless Router where we select GigabitEthernet 1.

![Computer networks](images/Computer_networks6.png)

#### Then we do the same with the Bedroom PC where we select FastEthernet0 and drag it to the Home Wireless Router and select GigabitEthernet 2.

![Computer networks](images/Computer_networks7.png)

#### To check that everything is working, we need to check that the ports have a green indicator. But if they do not change from yellow to green for a long time, you need to press Fast Forward Time 1–2 times.

### Next, we need to configure access to the router's GUI.

#### To do this, we need to open Desktop on the Office PC and go to IP Configuration and select DHCP. After a few seconds, the fields should be filled in automatically, and the IPv4 Address should start with 192.*. But if it does not appear, then we need to click Fast Forward Time (under the topology at the bottom left) 1–2 times.

![Computer networks](images/Computer_networks8.png)

#### Next, we need to note the Default Gateway — this is the IP of the home router (this is where we will access the web interface), to do this, we need to close IP Configuration and open the Web Browser. Then enter the router's IP in the URL bar and click Go.

![Computer networks](images/Computer_networks9.png)

#### Next, we need to log in with the default credentials, namely:

- User Name: admin
- Password: admin

![Computer networks](images/Computer_networks10.png)

>After logging in, we will see the GUI of the home router.

![Computer networks](images/Computer_networks11.png)

### Next, we need to configure the basic parameters (DHCP pool = 10, administrator password).

#### To do this, we first need to find the Network Setup section on the Setup tab, then the Maximum Number of Users field and enter 10, after which we need to scroll down and click Save Settings.
This needs to be done because Natsumi expects no more than 10 simultaneous clients, so we reduce the pool so as not to distribute unnecessary addresses.

![Computer networks](images/Computer_networks12.png)

#### Next, we need to open the Administration tab and in the Router Password field enter and confirm: MyPassword1!. Then click Save Settings at the bottom. Next, a re-login request will appear — login, where we need to enter new data, namely:

- User Name: admin

- Password: MyPassword1!

It is important to remember that on real equipment, default passwords always need to be changed immediately.

![Computer networks](images/Computer_networks13.png)

### Next, we need to configure Wi-Fi (2.4 GHz, SSID).

#### To do this, we need to go to the Wireless tab in Basic Wireless Settings. For 2.4 GHz, we need to turn on the radio (Enable or Network Mode ≠ Disabled). And in the Network Name (SSID) field, enter MyHome and click Save Settings.

![Computer networks](images/Computer_networks14.png)

### After that we have Wi-Fi Security (WPA2 Personal)

#### To do this, we need to open Wireless Security on the Wireless tab. For 2.4 GHz, in the Security Mode field, select WPA2 Personal, and in the Passphrase (Pre-Shared Key) field, enter MyPassPhrase1! (case-sensitive!), Then click Save Settings.

![Computer networks](images/Computer_networks15.png)

After saving the Wi-Fi, the MyHome network is protected with WPA2-PSK and ready for clients to connect.

### Next we need to connect the Laptop to Wi-Fi.

#### To do this, we need to open Laptop, go to Desktop and click PC Wireless. Then go to the Connect tab and wait until the SSID MyHome appears.

![Computer networks](images/Computer_networks16.png)

#### Next, click on MyHome and go to Connect. In the Pre-shared Key field, enter MyPassPhrase1! and click Connect.

![Computer networks](images/Computer_networks17.png)

#### After that, go to Link Information, where the message “You have successfully connected to the access point” should appear.

![Computer networks](images/Computer_networks18.png)

#### Then you need to click More Information and check the following points:

- IP Address.

- the presence of Subnet Mask, Default Gateway (router IP) and DNS.

![Computer networks](images/Computer_networks19.png)

#### In order to check the Internet from the Laptop, you need to close PC Wireless, and open the Web Browser, then enter skillsforall.srv and click Go. After that, a page should load that confirms Internet access for the laptop.

![Computer networks](images/Computer_networks20.png)

### Next, you need to check your Internet access on your Office PC.

#### To do this, go to Office PC, click Desktop, and go to Web Browser, then enter skillsforall.srv and click Go. After that, the page should load - this confirms that the wired segment (LAN) and access to the network via the router are working.

![Computer networks](images/Computer_networks21.png)

### Next we need to configure Bedroom PC and DHCP and test it.

#### To do this, you need to go to Bedroom PC and click Desktop then go to IP Configuration and select DHCP. You also need to make sure that the IP Address starts with 192., Gateway and DNS appear.

![Computer networks](images/Computer_networks22.png)

#### Next, go to Bedroom PC → Desktop → Web Browser and enter skillsforall.srv, then click Go. The page should load, meaning that Bedroom PC also has access to the Internet.

![Computer networks](images/Computer_networks23.png)

---

>Performed by Slyusarchuk Anton: 

<h1 align="center">

    Laboratory work #2:

</h1>

#### Topic: Packet Tracer - Connecting to a web server

#### Objectives:
1)  Observe how packets are sent across the Internet using IP addresses.

### In this lab, we will test the connection to a web server, as well as connect to it via a web client.

---

### The first thing to do is check the connection to the web server.

#### To do this, we need to go to PC0, then open the Desktop tab and go to Command Prompt, then execute the following command: `ping 172.33.100.50`. If the first request is delayed or lost, this is normal: because ARP resolution will be performed first. To solve this problem, you can click Fast Forward Time.

![Computer networks](images/Computer_networks24.png)

What happens "under the hood":

- PC0 broadcasts ARP Request (L2) and receives ARP Reply from the gateway/first hop MAC.
- Then comes ICMP Echo and ICMP Echo Reply (L3).
- In Simulation on the OSI Model / Outbound PDU tab you can see: IP addresses are unchanged along the entire path, only the source/destination MACs on each segment change.

#### Next, in order to connect to the web server via Web Client (HTTP), we need to go to PC0, then click Desktop and select Web Browser. Then in the URL field, enter 172.33.100.50 and click Go. Then all that remains is to wait for the page to be rendered.

![Computer networks](images/Computer_networks25.png)

What happens during this operation:
- TCP: 3-way handshake between PC0 (ephemeral port) and server port 80: `SYN → SYN/ACK → ACK`.
- HTTP: browser sends GET / (HTTP/1.1), server responds with 200 OK and returns page content (there may be several more TCP segments for objects).
- And after loading — FIN/ACK closing TCP session (or keep-alive).

---

>Performed by Bilous Maya:

<h1 align="center">

    Laboratory work #3:

</h1>

#### Topic: Packet Tracer - Using FTP services

#### Objectives:
1) Upload the file to the FTP server.
2) Download a file from an FTP server.

### In this lab, we will configure the server to run a service where clients connect, authenticate, and transfer files.

---

### The first thing to do is find the local file.

#### To do this we need to open PC-A then go to Desktop and type Command Prompt. After that we need to look at the available commands, namely use such commands as: `C:\> ?` and view the local directory using the following command: `C:\> dir`.

We expect to see sampleFile.txt in the root of the C: drive (≈ 26 bytes):
```
Directory of C:
12/31/1969 17:0 PM 26 sampleFile.txt
```

![Computer networks](images/Computer_networks26.png)

### After that, we need to connect to the FTP server and log in.

#### To do this, we have two connection options - by IP or by DNS name:

- IP: 209.165.200.226
- name: ftp.pka

Therefore, you can connect using two options, but you need to choose only one of these two:

```
Option number one:
C:\> ftp 209.165.200.226

Option number two:
C:\> ftp ftp.pka
```
```
What to expect when outputting:
Trying to connect... 209.165.200.226
Connected to 209.165.200.226
220- Welcome to PT Ftp server
Username:
```

![Computer networks](images/Computer_networks27.png)

#### Then we enter the credentials, namely:
```
student
class
```

![Computer networks](images/Computer_networks28.png)

### Next, we need to upload the file to the FTP server (PUT).

#### To do this, you need to look at the available commands in the FTP client, this can be done using the following command: `ftp> ?`.

![Computer networks](images/Computer_networks29.png)

#### To do this, you need to look at the available commands in the FTP client, this can be done using the following command: `ftp> ?`.

![Computer networks](images/Computer_networks30.png)

#### Next, to view the contents of the server directory (before uploading), we can use the following command: `ftp> dir`.

![Computer networks](images/Computer_networks31.png)

#### After that, we need to upload the local file to the server, this can be done using the following command: `ftp> put sampleFile.txt`.

![Computer networks](images/Computer_networks32.png)

Next, all that remains is to check that the file has appeared on the server, this can be done using the following command: `ftp> dir`.

![Computer networks](images/Computer_networks33.png)

### Next we have Downloading a file from an FTP server.

#### In order to do this we need to rename the file on the server. To do this, the first thing to do is check that our file from the previous work is on the server, this can be done using: `ftp> dir`. After that, we need to rename it to sampleFile_FTP.txt, this can be done using the command: `ftp> rename sampleFile.txt sampleFile_FTP.txt`.

![Computer networks](images/Computer_networks34.png)

#### Next we need to make sure that the file has changed, this can again be done using the command: `ftp> dir`.

![Computer networks](images/Computer_networks35.png)

### After that, we need to download the file to our PC.

#### To do this, you need to download the file from the server to the local directory C:\, this can be done using the following command: `ftp> get sampleFile_FTP.txt`.

![Computer networks](images/Computer_networks36.png)

#### Next, you need to exit the FTP client, for this we will use the following command: `ftp> quit`, and on the regular command line, check that the file has appeared on the PC, using the command: `C:\> dir`.

![Computer networks](images/Computer_networks37.png)

### And the last step is to delete the file from the FTP server.

#### In order to do this we need to reconnect to the server, we do this with the following commands:
```
C:\> ftp ftp.pka
Username: student
Password: class
```
#### Then we make sure that the file exists using the `ftp> dir` command.

#### And after checking, all we have to do is delete the file using the command: `ftp> delete sampleFile_FTP.txt`. After deleting, we need to check whether the file was deleted or not, for this we use the command: `ftp> dir`.

![Computer networks](images/Computer_networks38.png)

#### And after that, all that remains is to exit using the `ftp> quit` command.

![Computer networks](images/Computer_networks39.png)

---

>Performed by Hubar Maksym:

#### Conclusions: In this work, we systematically completed all the task items and consistently went from the terminology base to practical network configuration and diagnostics. First, we compiled a bilingual glossary that aligned the understanding of key concepts (bit/byte, bandwidth vs. throughput, delay/jitter, physical and logical topology, OSI layer PDUs, device and protocol types). Then, in LR No. 1, we assembled a home circuit: connected coaxial and Ethernet lines, configured a Wi-Fi router, reduced the DHCP pool to 10, changed the default admin password, enabled 2.4 GHz SSID and WPA2-PSK, connected clients (cable and wireless), checked obtaining IP, gateway and DNS, as well as Internet access, separately worked out link checking and timing simulation. In LR #2, we traced network traffic “under the hood”: ARP resolution, ICMP echo/reply, TCP three-way handshake, and HTTP request/response exchange, which solidified the layered analysis model. In LR #3, we worked through the full FTP client cycle: authentication, directory listing, file upload to the server (PUT), renaming, download to the PC (GET), and deletion on the server — with each step recorded by commands and control checks. Together, we confirmed our competencies in building a small network, basic security (rejecting default passwords, DHCP segmentation), working with CLI tools, and interpreting PDUs in simulation.






































































































































































