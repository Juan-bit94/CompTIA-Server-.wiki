# Introduction 
Sysadmins are responsible for basic security configuration to protect the confidentiality, integrity, and availability of services and data (known as CIA triad). 

Physical security is of paramount importance. Network security must also be guaranteed by using secure protocols, network segmentation strategies, and policies to manage data in transit across your network. 

# Objectives
- Understand physical security concepts.

- Understand network security concepts. 

# Physical Security Concepts 
Physical security is the most fundamental form of computer security. In this section, we will examine how to implement physical security. It begins with an examination of the property where the data center resides, then move to the inside of the building, the data center itself, the network operations center (NOC), and then the server itself. 

# Physical Security - An Outside in Approach
One must examine physical security from outside of the data center working inward toward the actual physical servers. You begin with the data center building and property and then look at managing entryways into the facility. 

Next, examine the interior of the data center itself, including the NOC or server room.. Lastly, you look at physical security controls for the actual servers. 

Security is implemented in a layered approach. No single technology is meant to physically protect the server and its data. Instead, use layers of security to address specific threats. 

# Building and Property Security 
In high-security environments, the property may be gated and fenced. Nature, such as trees and boulders can be used to block access to the building. Exterior lighting is an essential deterrent to criminals. Exterior cameras can be used to display and record activity outside of the building. The property itself can effectively protect the data center. 

Bollards can enforce a buffer zone between the building and motor traffic. These bollards help to prevent ramming attacks. Building architecture may integrate other forms of security, including reflective glass, designs that block wireless signals, and deceptive signage to camouflage the data center. 

# Perimeter Security 
The goal of perimeter security is to control the flow of people in and out of the building and separate visitors from regular employees. 

Ways to manage people's physical access within the data center. 

- Exterior entry: Require visitors to buzz in or request access to the perimeter doors. 

- Interior entry: Restrict interior doors and access points to employees and documented guests. 

- Turnstiles: Pass individuals through an entry one at a time. 

- Mantraps: Install two doors, similar to turnstiles. Employees and visitors enter through the first door and then authenticate before proceeding through the second door. At any point, security personnel can stop the individuals entry. 

A security station enforces the management of visitors. The security desk provides guest badges and other duties. 

Emergency doors that exit the building should be one way doors without exterior door handles. These doors should also be alarmed and under surveillance. 

# Interior Data Center
The area of the building that houses the actual data centers and server rooms has restricted access and will likely have specific physical security measures. 

Visitors are escorted and all personnel are authenticated before entering the area. The facility is under surveillance. 

Network closets contain network devices, such as switches, routers, and wireless access points (WAPs) that may not be able to be physically installed in the server rooms. Such closets must remain locked because the devices inside provide direct access to network traffic. 

Proper air circulation is essential to maintaining servers, especially in server rooms, where large numbers of devices may be generating heat. Server racks are organized in aisles to facilitate air flow, and air conditioning maintains an optimal temperature. 

Proper humidity levels must also be maintained to reduce static electricity. 

- Target temperature: 68 - 71 degrees | 20 - 21.6 degrees Celsius

- Maximum temperature range: 50 - 82 degrees | 10 - 27.8 degrees Celsius

- Target humidity level: 40 - 60% rH (relative humidity) 

The data center interior will typically have redundant utilities and electrical circuits, eliminating any single points of failure. There may be generators that support this portion of the building, too. Air monitoring and HVAC systems may be isolated in this section of the facility. 

# Network Operations Center/Server Room
The location that houses the servers is referred to as the NOC. Server rooms are specifically designed to house the servers. The rooms are air conditioned, are humidified to cut down on static electricity, and have multiple electrical circuits. The server rooms store the business's most valuable IT devices. 

The most fundamental way to secure the server room is by locking the door, there are many possible types of locks:

- Biometric scanners: Identifies users by using fingerprints, handprints, ect. 

- Radio frequency identification (RFID): Identifies users by using a chipped access card that transmits a signal on a designated frequency. The card reader accepts the signal. 

- Card readers: Identifies users by reading chipped cards that contain authentication certificates. 

- Electronic keyless locks: Open only for an authorized combination, which may include alphanumeric characters or specific patterns. 

- Multifactor Authentication (MFA): Identifies users by using combinations of the above factors. 

Fire suppression in server rooms differs from fire suppression elsewhere in the building because water sprinkler systems put the servers at risk. Modern fire suppression works to protect the equipment in the server room and any people that might be present. 

Fire suppression using inert gasses, such as argon and nitrogen, this reduces the oxygen level from the standard 21% to a range of 10 - 15%, suffocating the fire but still providing oxygen for people. These inert gasses are non-corrosive and non-conductive. 

Personnel must provide secure storage for backup media, but that storage is typically away from the NOC. Separating the backup media from the servers helps to maintain the data's availability in the event of a disaster in the server room. Use fireproof safes to protect important documentation or even backups.

The server room, like everywhere else in the data center, is usually under surveillance.  

# Network Security Concepts
Network security is associated with server management and the role of the systems administrator. Administrators use network segmentation, different types of network devices, firewalls, and network protocols to secure data. 

It is relatively easy to intercept network traffic. Since most network traffic is not encrypted, it can be easily read once it is intercepted. This is a fundamental idea, email, file transfers, and other common network traffic are not usually encrypted and therefore vulnerable to being read by anyone on the network who can intercept them. 

Tools such as Wireshark and tcpdump are used to intercept network traffic. Both tools display packet header information, such as source and destination IP address, source and destination MAC address, and transport layer protocol. Both tools can also displays the contents of the transmission, for example, email message content that is not encrypted will be viewable. 

Protocol analyzers, including Wireshark and tcpdump, can be excellent network troubleshooting utilities. They can also be used for security audits. However, these tools can be used maliciously to intercept confidential data, called eavesdropping attacks.

One way of mitigating the risk of eavesdropping attacks is to divide the network into segments and then isolate certain types of traffic to certain segments.   

# Segment Networks for Security 
The purpose of segmentation is to isolate certain kinds of network traffic to certain areas of the network. Segmentation permits the administrators to exert greater control over the traffic. There are usually two reasons to segment a network: security and performance. 

If an admin supports a network that includes a Finance Department with strict security requirements and an Engineering Department that transfers many large files across the network, the administrator may wish to segment the network. 

By segmenting the Finance network traffic away from the Engineering Department, the admin provides additional privacy to that traffic. In addition, by segmenting the large Engineering file transfers away from the Finance Department, the administrator provides greater performance. 

There are several ways to accomplish segmentation. The most common methods are by subnetting using routers or switches (also known as virtual local area networks [VLANs]). For example, all the nodes on the finance department will be in the IP range of 192.168.1.0/24 and the engineering department will have the 192.168.2.0/24 range. 

Some internal network services need direct internet connectivity. This makes the server hosting the services vulnerable. It is common practice to place those servers in an isolated network, referred to as a demilitarized zone (DMZ). Services hosted in the DMZ include DNS, email, web, virtual private network (VPN), FTP, and others. A DMZ is another example of an isolated network segment. 

Some organizations provide a separate, isolated network for unauthorized or guest computers. If a business frequently receives guests, it may be worthwhile to create a guest network to provide basic printing functionality and an internet connection. 

Admin may choose to provide no connectivity whatsoever between two network divisions. Normally, this is done to enforce security measures in high-security environments. The two network segments are separated by an air gap so that there is no physical path available for network traffic to move from one network to another.  

# Network Maps
Network or infrastructure diagrams provide a visual reference to the major components of the network. Servers, routers, switches, and other stuff are all displayed. The diagram is useful for troubleshooting and understanding the flow of network traffic between endpoints.

Network diagrams can be created by using specific software and collections of icons. Tools such as Microsoft Visio Professional 2019 and draw.io can be used to create network diagrams manually. 

Network diagrams can also be created automatically by various types of software. Utilities such as Nmap query network devices, collect information from those devices, and then construct diagrams based on that info.   

# IP Address Review
To better understand subnetting, let's review some basic IP addressing concepts. 

IP addresses are configured on each network node. At its most simple, the IP address contains two parts: the network ID and the host ID. The network ID identifies which network segment or subnet the host belongs to, and the host ID uniquely identifies a specific node within the subnet. 

A network ID is assigned to each network segment. All nodes that exist within that network segment have the same network ID. A host ID is assigned to each computer, router, printer, in the network segment. 

If an administrator has divided the network into two segments, the finance department and the engineering department, then there are two network IDs (one for each segment). 

- The finance department might be given 192.168.1.0 as its network ID. All computers in that segment, therefore, have an IP address that begins with 192.168.1.

- The engineering department might be given 192.168.2.0 as its network ID. All computers in that segment, therefore, have an IP address that starts with 192.168.2.0 

An IP address is almost always displayed with an additional numeric value named the subnet mask. Subnet masks allow admin and computers to recognize which portion of the IP address is the network ID and which portion is the host ID. 

For example, if the finance department server has an IP address of 192.168.1.15 and a subnet mask of 255.255.255.0, then the first three fields of the IP address are the network ID, and the remaining one is the host ID. 

The request for comment (RFC) that defines IP version 4 addresses divides the available addresses into five classes. Classes A, B, and C are commonly used in networking. Each of the three classes has a designated IP address range solely for internal use on private networks. 

Class          Range 
A              10.0.0.0/8

B              172.16.0.0/12

C              192.168.0.0/16 

Traditional submitting relies on network segments that are connected by routers, which control the flow of traffic between two or more segments based on network ID. Such design is not always convenient. 

VLANs are configured on switches and segment at the switch level, instead of at the router level. Each connection port on the switch is configured as a member of a particular VLAN. Each connection port on the switch is configured as a member of a particular VLAN. 

The switches permit traffic only between ports that are part of the same VLAN. VLANs are identified by a tag. Network traffic is tagged for a specific VLAN, and the traffic is only passed to other ports that have the same tag.  

VLAN tags are numbers between 0 and 4095. An admin might assign computers that are part of the finance department to VLAN 10 and computers that are part of the engineering department to VLAN 20. Traffic tagged for VLAN 20 is passed to nodes that are also part of VLAN 20 and not to nodes that are part of VLAN 10. The result is that traffic is managed and isolated based on VLAN membership. 

VLANs are much more flexible than traditional router-based segmentation and very common today's networks. 

# Network Hardware, Protocols, and Tools
Servers participate on the business network, and therefore server admins need to have a basic understanding of the different kinds of network devices and protocols.

Network devices, including routers, switches, and firewalls, all play a role in network security. One of the primary functions they provide is segmentation, as discussed above. 

# Network Devices 
There are many types of network devices. These devices are part of the network security configuration. 

Routers operate at layer 3 of the OSI model, function based on IP addresses, filer traffic, and link together one or more network segments. 

Switches operate at layer 2 of the OSI model, function based on Media Access Control (MAC) addresses, link network nodes that are near each other, and filer traffic between one or more network VLANs.  

Gateways link two or more networks and may translate between network protocols. Routers are a type of gateway. 

Wireless access point (WAPs) are gateways that link wireless devices together and attach the wireless network to the wired network. 

Media consists of the network cabling that links computers to routers, switches, and gateways. Common media types include twisted pair  ethernet cable, co-ax cable, and fiber optic cable. 

# Network Firewalls 
Firewalls filter network traffic, allowing admin to control traffic that moves between two networks, between two network segments, or even in and out of an individual workstation or server. Firewalls may be software running as a service on a computer or a dedicated hardware device. 

Firewalls need to be kept current and review the configurations to ensure that they match the requirements for the network environment. 

Most firewalls generate log files. Review these log files for suspicious activity, for frequently blocked connection attempts, and to ensure the accepted connections are form expected sources using expected protocols. 

Network firewalls are found between network segments or between two separate networks. A more complex stateful firewall might be installed at the perimeter to govern the flow of traffic between the company's trusted internal network and the untrusted external internet. 

Host-based firewalls control traffic flow in and out of the host server's NIC. Host-based firewalls protect the server from different threats than do network firewalls. 

Network firewalls protect the perimeter, while host-based firewalls protect each individual host inside the perimeter. Both are important.  

# Network Protocols
Protocols are rules that govern network communications. The primary suite of protocols for modern networks is Transmission Control Protocol/Internet Protocol (TCP/IP), which is actually a family of many different protocols. 

The following table displays basic attributes of some of the common TCP/IP protocols.

Protocol     Use                                 Port Number

IP           Logical addressing                  n/a

HTTP         Web traffic                         TCP 80

HTTPS        Encrypted web traffic               TCP 443

FTP          File transfers                      TCP 21

SFTP         Encrypted file transfers            TCP 22

FTPS         Encrypted file transfers            TCP 990

SSH          Encrypted remote admin              TCP 22

IPsec        Encrypted network traffic           UDP 500, UDP 4500

SCP          Encrypted file transfers            TCP 22 

CIFS & SMB   Network access to shared folders    TCP 137 & 139, UDP 137 & 139 

Firewalls, log files, network mappers, configuration files, and other settings may reference these port numbers. 

# Network Access Control (NAC)
NAC defines rules for valid computer configuration and then enforces those rules when a device attempts to connect to the network. For example, the NAC might state that all devices must have a firewall enabled and an antivirus program installed before being permitted to connect to the network. 

The NAC service will check each device to ensure that those two requirements are met.  