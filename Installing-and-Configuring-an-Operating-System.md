# Introduction
There are many deployment options available to systems admonitors when standing up a new server. 

# Objectives 
- Install an OS
- Configure storage  
- Configure network settings
- Use scripts to configure servers

# Install an Operating System
To install the server OS, you must first acquire the source files. Each OS uses a different installer to manage the installation process. The process may be accomplished manually or automated with options such as unattended installations or imaging. All installation options could be used with bare-metal installations or VMs. 

# Installation Process
Several media types may be used to deploy OSs. The traditional way was optical media such as CSs or DVDs, today it is common to receive the installation source files on a USB flash drive instead of optical disk. Additionally, the source files can be pulled from across the network or the Internet. Finally, the OS source files may be stored in an embedded format directly on the server or network appliance. 

For live installations, some OSs, such as linux, can be installed to a USB drive. The machine is booted from the SB drive, and the OS runs from the drive. There are advantages to this method:

- Multiple OSs on one USB drive

- Supports many OSs

- Portable

- Repair local installations 

Live installations can be used to deploy images of the OS on the USB drive to one or more destination machines. 

The OSs use software called an installer to manage the installation process. The installers vary a lot, even within the Linux distro. In general, the installer manages partition and filesystem choices, some OS features, and the creation of an initial administrator account.    

The two installation options and their common attributes:

- Graphical: Guided via a mouse driven interface easy and self explanatory, good for speed and non consistency.

- Command Line: Installation commands and options typed in manually non-intuitive and assumes knowledge of required commands typically faster than graphical installations

Manual vs unattended installations: Unattended or automated, installations use a text file as a reference for installation options. The text file, referred to as an answer file, contains all of the information needed for the installation to complete. The installer references the text file rather than the user for needed options.   

For example, if the installer requires partition information, it finds that information in the answer file instead of asking the user to enter the information manually. Answer files generate much faster and consistent installations.

Unattended installations may also have additional installation options added to the answer file. For example, updated device drivers, applications, utilities, and patches can be added to the automated installation. By the time this scripted installation completes, the OS is fully installed, is patched, and contains the additional applications necessary for the end user to begin work immediately.  

In some cases, installations can occur across the network. The destination computer, where the new OS is to be installed, is booted from removable media or an existing OS, and then the source files for the new OS are transferred from a network server and executed. 

One form of automated installation is imaging, which consists of three components. The first component is a perfectly configured and updated server known as a source computer. An image of that source computer's configurations is then copied and uploaded to the imaging server. The imaging server is the second component. It stores images and OS source files. The final part is the destination servers. The OS image is downloaded to these servers and installed, resulting in one or more servers that are configured identically to the source computer. Imaging is a very efficient and consistent method of deploying server OSs. 

VMs may also be cloned. The VM is really just a file defining its configuration. That file can be used as a reference for other VMs. For example, if five VMs each use a copy of a single configuration file, then their configurations will all be the same. Such cloning, which can even include the OS, applications, and data, is a very easy way to create multiple identical VMs. 

VM templates are pre-generated VM configurations that can be used in a self-service environment. For example, a developer might need a test environment. The admin creates a VM template that meets the developer's needs. The developer can then create a VM from the template on demand, without having to wait for the admin to have time to deploy the VM. Such installations are very efficient and require very little human involvement. 

For server migrations, once VMs are thought of as simple configuration files, then the options for how to use those files become very flexible. VMs can be created based on existing bare-metal installations. This is referred to as Physical-to-Virtual (P2V) migration. 

The table below shows some migration options and attributes:

- Physical to virtual (P2V): Migrates a physical server to a VM

- Virtual to physical (V2P): Migrates a VM to a physical server 

- Virtual to virtual (V2V): Migrates a VM from one virtualization platform to another 

Bare metal vs Virtualized installations: You may use the graphical or command-line methods above to install OSs on various targets below.

- Bare Metal: OS installed directly on the server hardware, traditional installation option, resources not shared among multiple installations, provides the security, reliability, and performance enquired by some industries, may be more costly than virtualization. 

- Virtualized: OS installed in a virtualized environment managed by a hypervisor, Newer and common installation option, physical server resources shared among multiple VMs provides fault tolerance, scalability, very efficient use of hardware, May not provide the security required by some industries, may be less costly than bare metal.

# Managing the Server with a GUI or CLI
One of the choices made during the OS installation is whether to use a graphical or command line user interface. 

Linux servers have been managed at the command line. Such administration is usually faster, requires far fewer resources than a GUI, and may be more secure. Linux servers can have a variety of different GUI environments installed. 

For example, a Linux sysadmin is tasked with standing up a web server that will host a static web site. The site will require a little maintenance and only periodic changes. The sysadmin decides to deploy the web server as a VM with few compute resources. To maximize performance, and because there will be minimal administration, a command line only deployment is selected. 

Windows servers have traditionally been managed via a GUI. With Windows Server 2008, Microsoft has offered the Server Core installation option. Server Core is a command line only OS. It has a much smaller hardware footprint on the server and can provide significant performance benefits. 

A Windows sysadmin has been tasked with setting up a file server for the applications team to test software. Because various applications team members will be accessing the server to install, modify, and remove software, the sysadmin chooses to install the Windows GUI. The interface is relatively easy to navigate and familiar. 

For remote administration, it is worth noting that most servers should be administered this way. That usually means that the administrator is relying on the admin workstation GUI to produce the working environment for the remote server. In the case of Windows Server Server Core, you may remotely configure the server using a local GUI, which allows the server itself to operate with the more efficient command line only environment. 

- SSH: Remote, secured command line administration, often on a Linux server.

- Remote Desktop Protocol (RDP): Remote, secured connection to a GUI, usually on a Windows Server

- Virtual Network Computing (VNC): Remote, secured connection to a GUI, used with Linux and Windows 

# Configure Storage 
Server typically have a greater storage capacity than workstations. The storage configurations for servers are also more complex, provides greater scalability, and fault tolerance. The next step includes partition management, disk configuration, and file systems. 

# Volumes and Partitions 
Volumes and partitions are the fundamental divisions of traditional HDD storage. These divisions are configured to better manage storage on servers. There are different best practices and options available between Windows Server and Linux. 

# Partition Tables
HDDs are partitioned to organize data, and the location of these partitions must be maintained. There are two different types of tables used to relate partition locations on storage disks. The older method is the Master boot record (MBR), and the newer way is the GPT. The primary difference between the two is that GPT is far more flexible and practical on modern servers. 

- GPT: Supports a large number of partitions on HDD, recognizes drives that are larger than two TB

- MBR: Supports only four partitions on the HDD, recognizes drives that are two TBR or smaller. 

Modern servers will likely exceed both of these requirements, and therefore a GPT configuration is the best bet. Server firmware must support UEFI system configurations to utilize a GPT structure. 

Older servers may be configured with the MBR if their drive space is more limited or they need fewer partitions. MBR cannot manage more than 2 TB of storage space. 

# Partition and Volume Management 
When disks are managed by the MBR, you have two types of partitions to select from. The first type is a primary partition. The system bots up off of primary partitions. Alternatively, the drive can be configured with a single extended partition, which itself can then be subdivided into logical partitions. Recall that MBR can only recognize a total of four partitions (up to three primary partitions and one extended partition). 

For basic and dynamic disks in Windows OS, once the OS is deployed, additional partitions may be created. Windows Server uses two different methods of organizing storage: Basic Diss and Dynamic Disks. By default, Windows uses the Basic Disk configuration, even though Dynamic Disk configurations are more flexible 

Dynamic disk attributes:

- Manages simple, spanned, striped (RAID 0), mirrored (RAID 1), and striped with parity (RAID 5) volumes. 

- Simple and spanned volumes may be expanded to include more storage capacity. 

- Mirrored and RAID 5 configurations can be repaired after a failure. 

Note: Basic and Dynamic Disk configurations are specific to Windows. Microsoft uses the term "partition" for disk divisions with traditional basic disk partitioning. Microsoft uses the name "volume" for disk divisions with the Dynamic Disk configuration option. 

Note: MBR and GPT tables can each be used with either Basic or dynamic disk configurations. 

LVM in Linux is more flexible than traditional partitioning and allows admins to manage storage capacity more easily. LVM organizes storage into three layers: physical volumes (PVs), volume groups (VGs), and logical volumes (LVs), and permits increasing or decreasing storage space within those layers. 

PVs are the lowest layer of LVM. This layer represents the actually HDDs physically installed in the server. These drives do not have to be identical or contain the same capacity. 

VGs represents the aggregation of capacity from one or more physical volumes. This combined capacity represents the total storage space available to LVM.

LVs is the top layer of LVM, consists of one or more VGs. The LVs are then formatted with a file system such as ext4 or XFS, and available as storage for the Linux system and users. 

The most significant benefit of LVM is its flexibility. To increase storage, an administrator adds a physical disk (PV), adds its storage capacity to the VG, and then extends the size of the LV. The admin modifies the storage without rebooting the server or any repartitioning. Such an extension of storage space is accomplished very quickly with almost no downtime.  

# Partition Strategies 
There are some common strategies for managing storage space on Windows and Linux servers. These strategies vary depending on the purpose of the server. 

For Windows Guidelines, the C: drive is usually reserved for the OS and applications. It is large enough for the OS, applications, pagefile, and updates installed through the server's lifecycle. Sufficient space for Event Viewer log files must also be considered. The NTFS file system is used for security (permissions) and stability. 

The D: drive is usually reserved for data. If performance is a concern, the D: drive may be a second physical HDD. This partition is large enough to support the amount and type of data stored, the file system is NTFS for security and stability. 

Linux servers often have a significantly more complex partition scheme than Windows servers do. The root of the file system, which is depicted with a /, usually consumes one partition, while user home directories and system log files are stored on separate partitions. Linux systems usually use a dedicated partition named "swap" for virtual memory. The file system will probably be XFS, although ext4 is a possibility.

There are many possibilities for server partitions and drive formats. The final design depends on the role of the server. 

For example, a Windows sysadmin has been asked to set up a file server for the sales team, which is large and expected to continue to grow. The team accesses their files frequently throughout the day, and the files are critical to business continuity. 

With these requirements in mind, the sysadmin uses the Windows Disk management tool to configure three physical HDDs as Dynamic Disks. Next, the drives are associated together in a RAID 5 array, managed by Windows (software RAID). This configuration provides some speed and some fault tolerance to the server's storage.  

A Linux sysadmin is deploying a web server. The server will host a static website that does not change much . The site is important to daily business functions, reliability is key. No standard users will access the server itself, just the website it hosts. 

The administrator creates a partition for the root of the Linux file system, another partition for swap, and finally a relatively large partition for /var. The /var directory hosts log files and the files that make up the website itself. No separate partition is used for /home because no users will store data on this server.   

# Filesystems 
File systems manage data storage and retrieval on HDD partitions (or volumes). Data is broken into chunks, and each piece is labeled for ease of organization and retrieval. 

File systems are OS specific, though there is some cross compatibility. There are many file system options for Windows and Linux servers. 

The ext4 file system is the default for many linux distributions. The file system is stable and has existed for many years. The command to format a volume with the ext4 file system is: mkfs.ext4 /dev/sdb1

The XFS file system is another common Linux file system, especially in enterprise environments. It provides high performance and stability. XFS is the default file system for RHEL8. The command to format a volume with the XFS file system is: mkfs.xfs /dev/sdb1 

Sum microsystems created the ZFS file system. It is a scalable and efficient filesystem that supports very large partitions, ACL permissions, and compression. The open-source implementation of ZFS is Open-ZFS. Many Unix and Linux systems use ZFS, especially for enterprise class servers. 

Windows typically uses two different file systems: new technology file system (NTFS) and resilient file system (ReFS). Older Windows versions, as well as removable media, also use file allocation table (FAT). These file systems have different attributes. 

VMware developed the virtual machine file system (VMFS) to host multiple VM disk images. Each image is only writable by its own VM, but multiple servers can write to filesystem itself. This feature allows multiple VM hosts to have exclusive access to their own VM files. The entire filesystem is not locked exclusively to one VM host. 

- ext4 (Linux): journaling, large drive support, extended attributes.

- XFS (Linux): journaling, scalability, large file support, fast repairs, extended attributes

- ZFS (Linux): Massive storage (1 TB), scalability, flexible, enterprise class management

- NTFS (Windows): journaling, scalability, BitLocker

- ReFS (Windows): journaling, scalability, large drive and file support, BitLocker

- VMFS (ESXi): Optimized for virtual machines, multiple VMs can read/write, scalability 

# Configure Network Settings
Server administration requires a basic understanding of networking. You must know about the seven layers of OSI, TCP/IP protocol suite, protocols and port numbers. Additionally, nodes and their three identities: physical address, logical address, and a hostname. 

# Review Network Fundamentals 
Networking skills are essential for server administrators. You must understand where in the network your servers will reside and how to configure them to participate in network communications. One needs to review a few basic network fundamentals, including the OSI model and the TCP/IP protocol suite. 

# The OSI Model
The open systems interconnect (OSI) model conceptualizes network communications by dividing the process into a series of steps that are organized into seven layers. These layers define what information is sent and received in each step of network communications. 

- 7 (application): Provides applications with the ability to access the network, including email, web browsing, file transfers, network sharing, and other services. 

- 6 (Presentation): Converts application layer data into a form that can be used by servers and clients 

- 5 (Session): Establishes, maintains, and tears down the network connection between two nodes, controls when each node can send data

- 4 (Transport): Manages reliable communications and error checking 

- 3 (Network): Provides logical addressing of nodes so that they may be uniquely identified on the network.

- 2 (Data Link): Provides physical addressing of network devices so that they may be uniquely identified on the network, organizes data into a form that can be transmitted on the media type (802.3 Ethernet, 802.11 wireless, and others)

- 1 (Physical): Defines the physical network standards, including the actual transmission of data on the media. 

The OSI model provides a single frame of reference for networking professionals, developers, and manufacturers. In addition, the OSI model is a framework for the development of network protocols. Modern internal networks today use TCP/IP. 

# The TCP/IP Suite 
Today, all networks and internet use the TCP/IP protocol suite. TCP/IP governs the flow of traffic among network nodes on internal networks and the internet. The TCP/IP stack combines functions of the seven layers of the OSI model into four layers. 

- 4 (Application): Provides access to network resources, common protocols: http, https, ftp, smtp, pop3, imap, dns, tftp, snmp

- 3 (Transport): Manages reliable communications, common protocols: TCP and UDP

- 2 (Internet): Governs the movement of data between the source and destination, including IP addresses, common protocols are IP, icmp, igmp, arp, rarp 

- 1 (Network Access): Transmits data on the network based on the network type, such as Ethernet 

For port numbers, recall that computers use numbers as identifiers, and humans use names. A human interprets the File Transfer Protocol as a protocol that manages file transfers, a computer cannot understand those words, so it uses a port number to represent the protocol. The FTP services uses port 21 as its identifier. Port numbers are associated with specific transport layer protocols. 

- FTP: port 21 protocol tcp 
- SSH: port 22 protocol tcp 
- SMTP: port 25 protocol tcp 
- DNS: port 53 protocol tcp and udp
- DHCP: port 67 protocol udp 
- TFTP: port 69 protocol udp 
- HTTP: port 80 protocol tcp 
- POP3: port 110 protocol tcp 
- NTP: port 123 protocol udp 
- IMAPv4: port 143 protocol udp
- SNMP: port 161 protocol udp 
- HTTPS: port 443 protocol tcp 
- RDP: port 3389 protocol tcp 

It is crucial to be able to recognize standard port numbers. These numbers are used when configuring firewalls or displayed when interpreting log files. 

# Addressing 
Nodes are identified on TCP/IP networks by using logical addresses. Lets review basic IP address concepts. 

For IPv4 addresses, the IP is located at the internet layer of the TCP/IP suite. This layer is responsible for logical addressing. The addresses were 32 bits in length, each address is divided into four fields of eight bits called octets. This results into approximately 4.3 billion IP addresses.

The addresses are divided into five classes: A B C D and E. Class E is experimental and not used in standard networking. Class D is used for a one to many communications process called multi-casting. Classes A B C are used in standard networking. 

The difference between the three standard classes is the number of available networks compared to the number of possible hosts per network. 

- Class A: number of networks is 126 and number of hosts is 16,777,214

- Class B: number of networks is 16,384 and the number of hosts is 65,534

- Class C: number of networks is 2,097,152 and the number of hosts is 254

The first octets identify to which class a given IP address belongs by default. 

- Class A: range is 1 to 126

- Class B: range is 128 to 191 

- Class C: range is 192 to 223 

- Class D: range is 224 to 239 

- Class E: range is 240 to 255  

Each identity on the internet such as email server, email clients, web servers and so on must have a unique IP address. To make IP address utilization more efficient, a range of class A to C are reserved for use on internal networks. 

- Class A: Reserved IP address range is 10.0.0.0 to 10.255.255.255

- Class B: Reserved IP address range is 172.16.0.0 to 172.31.255.255

- Class c: Reserved IP address range is 192.168.0.0 to 192.168.255.255

There are two additional IP addresses you should also recognize 

- Loopback address: 127.0.0.1 is for network troubleshooting, IP address refers to the computer itself. 

- Automatic Private IP Address (APIPA): 169.254.0.0 is a self assigned address when the client fails to lease an address from a DHCP server. 

IPv4 addresses are divided into two portions: the network identifier and the host identifier. Class A B C have defined default divisions between the network ID and Host ID. 

- Class A: First octet is the network ID, remaining three octets are Host ID. 

- Class B: First two octets is the network ID, remaining two octets are Host ID. 

- Class V: First three octet is the network ID, remaining octet is Host ID. 

For example, if a host has an IPv4 address of 192.168.2.200 and a subnet mask of 255.255.255.0, then the network ID is 192.168.2.0 and the host ID is 0.0.0.200

A second value, called the default subnet mask identifies which part of the IPv4 address is the network ID and which is the host ID. 

- Class A: mask 255.0.0.0 and its bit count notation is /8 (represents first octet)

- Class B: mask 255.255.0.0 and its bit count notation is /16 (represents first two octet)

- Class B: mask 255.255.255.0 and its bit count notation is /24 (represents three octet)

For network address translation, since reserved IP address are used inside company networks, it means that they are not routable on the public internet. If a workstation or server with a reserved IP tried to access a public webserver, internet routers would refuse the packets. Machines on the internal network can access the public internet via a NAT

NAT is a service on some servers and routers that substitutes the organization's single public IP address for any traffic originating from or addressed to internal devices that have reserved IP addresses. The network connection originates with the NAT device, and the internal resources behind the NAT device are hidden. 

For IP address management, organizations often use IP address management software to help keep track of subnets, consumed addresses, ect. 

IPv6 rectifies many shortcomings of IPv4. It provides a great many additional addresses, its 128 bits in length, and includes benefits related to routing and data encryption. The addresses are displayed using hexadecimal(16 base). 

IPv6 displays to know about.

- ::1/128 is a loopback address, similar to 127.0.0.1 

- FE80::/10 is a link-local address, similar to 169.254.0.0 

- FEC, FED, FEE, and FEF is a site local address, similar to reserved IPv4 addresses 

- 200:/3 is a global unicast address, internet routable, similar to public addresses 

Major ISPs, mobile carriers, website hosts, and other organizations have largely moved to IPv6 for their public presence. Internal business networks and home networks have largely remained on IPv4. 

# Network Identities 
Nodes such as servers or workstations have an identity on a network. There are three different types of identities the nodes might have. 

- Media Access Control (MAC): Its a physical address, example is 00:0a:97:9e:86:16

- Internet Protocol (IP): Its a Logical address, example is 192.168.2.3/24

- Hostname: It is a human friendly name, example is webserver03

MAC addresses are examples of physical addresses. Each NIC has a unique identifier hardcoded into it. This identity is used by other nodes on the same network segment to address network communications. MAC addresses occur at layer two of the OSI model, and switches and NICs reference MAC addresses. 

MAC first half identifies the device vendor, and the second half uniquely identifies the device itself. 

IP addresses are examples of logical addresses. NICs are assigned an IP address by the systems admin. IP addresses occur at the layer 3 of the OSI model. Routers reference IP addresses to direct network traffic.

Hostnames are user friendly computer names. The network protocols do not reference these names, but its easier for people to understand the device they are interacting with. 

# IP Address Configuration
For each of your servers, the primary identity you will have to configure is the IP address and related information.

There are two methods for setting an IP configuration: the static method and the dynamic method. Be aware that servers usually have a static IP address. 

The IP address configuration contains several values, including the IP address itself, the related subnet mask, the IP address of the router in the subnet, and the IP address of at least one DNS name resolution server. As a sysadmin, you need to determine a method for assigning these configurations to each server. 

Static IP address configurations are accomplished manually by the admin. Admin needs to log on to the server, select appropriate tool, and then manually enter the IP address, subnet mask, IP address of the default gateway, and IP address of one or more DNS name resolution servers. 

For static IP addressing, you cannot make any typographical errors, and you cannot configure the server with an IP address that is already in use on the network. Use spreadsheets to track IP address assignments for static IPs. 

Static IP addressing is necessary on servers and other network devices such as routers or security appliances. The advantage of static IP addressing is that it does not change (unless deliberately reconfigured). 

The dynamic IP address configuration is automatic. It relies on a server that you configure with a scope of available IP addresses. Network clients then request the use of an IP address from the scope and periodically renew their request. The configuration includes values for IP addresses, subnet masks, default gateways, and DNS servers. 

The service that manages IP addresses is named Dynamic Host Configuration Protocol or DHCP service. Admin installs the DHCP service on a server and then create a DHCP scope that contains the addresses. Clients then contact the DHCP server during the boot process and requests the use of an IP address configuration from the scope. The DHCP server leases the address to the client and does not offer it to other clients. 

Steps to configure a DHCP server 

1. Install the DHCP service 

2. Configure a scope with a range of IP addresses and a related subnet mask. 

3. Configure additional options, including default gateway and one or more DNS servers.  

4. Start the service so that clients can lease an IP address configuration. 

Process to lease an IP address

1. The client broadcasts a DHCP Discover message

2. The DHCP server broadcasts a DHCP Offer message 

3. The client broadcasts a DHCP Request message 

4. The DHCP server broadcasts a DHCP Acknowledge message 

The client configures its networking based on the information provided by the DHCP server. periodically, the client must renew the lease, letting the DHCP server know that the address is still in use and should not be given to other clients.    

If the client computer fails to lease an IP address from the DHCP server for some reason, a reserved IP address will be auto generated from the Class B range 169.254.0.0/16 (APIPA). This means that the workstation will not have network connectivity. Knowing this helps with troubleshooting. 

# Network Segmentation 
Network admins divide networks into segments. The purpose is for security and performance, the segments are identified by different Network ID values in IP addresses. 

For example, an admin may separate a development environment from a production environment by using segmentation. One is assigned the 192.168.1.0/24 IP range and the other is assigned 192.168.2.0/24. All hosts in a segment will have IP addresses that begin with the range, the only difference will be the host ID (last octet). 

While there is no connectivity between two separate segments, the network admin can link them with a router. The router has two NICs, each connected to one of the segments. Traffic can pass from one segment to another via the router. The default gateway IP informs the sending computer of the IP address of the NIC in the router connected to the hosts segment of the network. The default gateway is the door out of the local network segment and onward to remote segments. 

This allows for the separation of traffic between the two environments while allowing specific designated traffic to flow between the two networks. The router allows the admin to control what traffic may and may not pass between the segments. 

VLANs allows for segmentation on a per port basis within switches. The result is that hosts on the same logical segment can be physically placed in different areas of the network. Each port in the switch is configured as a member of a particular VLAN, and then that port can only communicate with other ports that are also members of that same VLAN. 

Note: Subnets are divisions of a network based on routers. VLANs are divisions of a network based on switches.

# Name Resolution
There is a mechanism for relating network resources by name and number. That mechanism is called name resolution.     

Network nodes are configured with a hostname. that name is given context by including a domain name representing the host's location in a hierarchical network. For example, your company might be labeled internal and then labeled with the company name mycompany. So the network name is mycompany.internal. A host computer named compter1 has a Fully Qualified Domain Name of computer1.mycompany.internal

The most fundamental approach to name resolution is the use of a text file, stored locally on each computer's HDD. The file contains a list of network resources hostnames and the IP address assigned to each of them. This file is called the host file. An entry in the host file has the following syntax: 

- 192.168.1.42 dev-server   #Development server 

The problem with hosts files is that they are static. If one network identity changes, either hostname or IP address, the hosts file on every computer in the network must be updated. Modern networks are too large and too dynamic for hosts files to be the primary means of name resolution. 

Host files are still beneficial in certain circumstances. For example, perhaps a developer is working on a project on an isolated server. No one else needs to access the server, and because it's not yet registered on the network as a findable device, an entry for the name and IP address of the isolated server can be placed in the local hosts file on the developer's workstation.  

A more dynamic, robust, and flexible system is the Domain Name System (DNS). DNS provides name resolution on the internet and internal networks. On internal networks, one or more DNS servers host a database identified by the company's network name. The DNS database contains entries for each identity on the mycompany.internal network. The entries include the node's hostname and IP address. A network with 1,000 nodes has at least 1,000 entries in the DNS database one for each node. 

Most networks have at least two DNS servers that are replicas of each other for fault tolerance. DNS is an essential network service.  

# Network Devices
A system admin must be able to recognize and understand the network devices the servers are attached to. 

- Switch: Layer 2 of OSI model, physical connectivity, concentrator. 

- Router: Layer 3 of OSI model, logical connectivity between segments. 

- Wireless Access Point: Layer 1 and 2 of OSI model, wireless connectivity, bridges wired/wireless networks.

Firewalls often use IP protocol information to filter traffic. Packet filtering firewalls decide whether to pass traffic based on data contained in the packet header, such as source IP address, the destination IP address, and the port number. 

# Use Scripts to Configure Servers
Scripting provides fast, consistent, and automated configurations, or reporting. Scripts are useful for tasks that repeat frequently. There are several scripting languages to be aware of, including Windows PowerShell and bash (for Unix/linux systems).   

# What are scripts?
Scripts are text files containing one or more system commands and various system calls used to automate and simplify admin tasks. 

Basic script utilization 

1. The administrator writes commands into a text file. 

2. The text file is given the executable permission so that the system processes the file rather than reading it. 

3. The administrator executes the script manually or schedules it to be executed automatically by the system. 

4. The system reads and follows the commands contained in the script and the script completes.

The advantages of scripts is that its consistent, fast, and can be scheduled. For example, one commonly scripted task for admin is data backup. Backups often run in the middle of the night, when files are not likely to be open or in use. To avoid executing the script manually, use a utility such as cron (linux) or task scheduler (windows) to automatically run the script at whatever time you wish. 

Additionally, scripts can accomplish different tasks based on user input or discovered results. Initially, scripts are simple, but their functionality can be significantly extended by using variables, constructs, and data types. For example, a basic script might check a directory. If the directory is empty, the script deletes the directory. If the directory contains files, the script backs up the directory. The script adapts its functionality based on whether the directory has continents.  

# Shell Languages
Scripts are written using a shell language. The shell is the server's command-line environment. The default shell for Linux is bash. Windows has two shells: cmd.exe and PowerShell, the latter is more emphasized. As a general rule, a script written for one shell will not be understood by another shell. The system must have the appropriate shell installed to process the script. 

Types of scripts:

- Batch file: A series of commands, usually based on MS-DOS, that execute with limited additional functionality. 

- Bash script: A script written in bash language that contains commands, variables, constructs, and other components. Bash scripts are almost always written for Linux systems.  

- PowerShell script: A script written in the PowerShell language that contains cmdlets (PowerShell commands), variables, constructs, and other components. PowerShell scripts are almost always written for Windows systems. 

- VBS script: A script written in the VBScript language. Microsoft has deprecated VBScript language, almost always written for Windows systems. 

# Comment Syntax 
The system does not read the commented lines. These lines provide guidance, example configurations, and other information that the system doesn't need but the script user might. Comment lines are delineated by using the hash character, or #. It is a good practice to use comments extensively when creating your scripts. 

# Environment Variables 
Variables are stored values. these values are not necessarily permanent, and they may change depending on the system, who is logged in, the current date and time, or other factors. There are two types of variables

- Shell variables: Shell variables are specific to a single instance of the shell.

- Environment variables are systemwide. 

Examples, $HOSTNAME (variable) has the systems hostname (value). Another is $USER (variable) contains the currently logged-in user (value). 

Scripts can call or reference these variables. For example, a script might be written that backs up the current user's home directory. By identifying the current user by a variable, rather than by the specific username, the script will work for any logged-in user. 

# Basic Script Constructs 
Scripts are capable of specific tasks, depending on what additional information is provided to them. Constructs provide this additional information. These constructs include the following: 

- Loops

- Conditionals

- Comparators 

Loops are repeating sections of code. In bash, there are four different types of loops.

- For loops: The script repeats a specific number of times.

- While loop: The script repeats as long as the criteria is true. 

- Until loop: The script repeats as long as the criteria is false. 

- Select: The script prompts the user for a duration value. 

Comparison operators (sometimes called comparators) compare values. Scripts can use these operators to filter or differentiate data. 

- eq: means equal to 

- ne: means not equal to 

- gt: means greater than

- ge: means greater than or equal to 

- lt: less than 

- le: less than or equal to 

# Functions
Functions are discrete sections of code within a script. The code section is named and can be called later in the script. For example, a script may create several user accounts. A function is placed at the start of the script that lists all of the various commands necessary to create and configure user accounts. 

# Basic Data Types
The basic data types include integers, strings, and arrays 

Integers are whole numbers. These values are entered into a script so that comparisons or arithmetic processes can use them. 

A string is a combination of one or more alphanumeric characters. These characters may have a discrete meaning, such as a name, or a numerical value, such as a quantity. 

An array is a list of values that can be referenced in the script. Usually, the values are all of the same type. Arrays simplify the storage and retrieval of values in situations where the values cannot be stored as variables due to the quantity. 

# Server Administration Scripting Tasks 
There are many uses for scripts. Scripts may run during the startup or the shutdown of servers, at user login, or manually to complete administrative tasks.

Some scripts executed based on the user. For example, a login script runs when a user logs in. The script customizes the user's environment, maps network drives, and automatically launches a particular application. Logout scripts execute when the user signs off. These scripts might delete temp files or copy the user's data to a network server. 

Some scripts execute based on the computer. When the computer starts, a startup script runs. The script checks for updates to programs or implements a particular security configuration. Shutdown scripts execute during the shutdown process. These scripts might copy data to a network server. 

Administrators may need to create multiple user accounts, as well as custom files and directories. Scripting automates this process. Imagine that a sysadmin needs to prepare a lab environment for twenty people. Each of the twenty computers in the lab needs to have the same ten user accounts, groups, and lab directories installed. One could automate this process with a script that ensures efficiency and consistency. 

Administrators may write simple scripts to manage multiple services simultaneously. In the course of troubleshooting, for example, you may need to restart five different related services. You could create a script to restart each one, and you would only need to issue one command (the script name) to initiate the process. 

Bootstrap protocol is a framework for quickly creating web pages in a scripted manner. It is used with HTML, pre-written JavaScript, and linking to content delivery networks. 
