# Introduction 
Administering server storage can be one of the most challenging tasks for sysadmins. There are choices between traditional HDDs and solid-state drives (SSDs), as well as choice for connectivity. These choices impact speed and resiliency for data reads and writes. 

# Objectives 
- Manage storage 

- Troubleshoot storage

# Manage Storage 
Storage management must include several factors, including capacity planning and what type of storage solution to use. Capacity planning may be difficult, especially with the transition to cloud-based storage. Traditional HDDs are falling out of favor, with an increased reliance on SSDs. 

There are many ways of connecting storage devices to servers, both internally and externally. Redundancy, in the form of Redundant Array of Inexpensive Disk (RAID) configurations, is essential to protecting user data. 

Finally, network-based storage, including file shares, NAS, and SAN solutions are common in today's environments. 

# Capacity Planning    
Server administration frequently requires lots of attention to storage. Storage capacity planning is the first step in effectively managing storage. Capacity planning measures current utilization in order to predict storage needs before all the space is consumed. 

The key factor in capacity planning is the role of the server. File servers often require lots of storage capacity. These servers may store several different kinds of information:

- User home directories

- Department project directories 

- Multimedia content 

- Archived content 

- Collaboration software content 

Other server roles, such as database or network infrastructure service, may have different capacity requirements. 

Automated software suites help sysadmins understand current storage consumption and track trends to predict future storage requirements. 

Several technologies help administrators enforce capacity management rules

- Disk quotas - this enforce a consumption limit

- Data deduplication - this eliminates duplicate information found in blocks of data for more efficient storage capacity use 

- Compression - reduces the space consumed by files by using compression algorithms

The common use of STaaS has changed how sysadmins manage HDD space. Services such as Dropbox, Google Drive, AWS, and others provide scalable, inexpensive, and managed storage solutions that may reduce the amount of on-premises storage required. 

# Hard Drive Media Types 
Modern HDD storage uses two media types. There are also hybrid solutions that combine the two media types. Magnetic HDDs containing rotating disks and access arms have been the dominant form of server storage for decades. SSDs have become more prevalent in the last ten years in both servers and end-user workstations. 

Traditional hard disk drives (HDDs) use magnetic disks to store data. The content is read and written with an access arm. The disks spin to allow the arm to retrieve the requested information. HDD rotation speeds, measured in rotations per minute (RPM):

- 5400 RPMs - common in laptops and desktops 

- 7200 RPMs - common in laptops and desktops 

- 10,000 RPM - common in servers 

- 15,000 RPMs - common in servers

Spin speeds also impact the disk's cost and battery consumption ( for laptops). In general, traditional HDDs tend to have higher capacity, slower access speeds, and cheaper cost than SSDs. 

Solid state drives (SSDs) use flash memory to store data, much like RAM or USB flash drives. The result is that SSGs are much faster at reading and writing data than HDDs. The performance benefit is important, especially when it comes to busy servers. SSDs are available in several different form factors, which are discussed in a later section. 

The use of SSDs in servers is becoming much more common. Some aspects of SSD must be carefully considered. For example, SSDs have a lower number of reads and writes compared HDDs. The reason for this is that SSDs store data in memory cells, and each time data is written to a cell, the  oxide layer that actually stores the information is degraded. Eventually, depending on the number of writes, the cell is no longer capable of storing information accurately. This limit is referred to as an SSD's endurance. SSDs use software to implement war leveling ( the even use of all the storage cells). As the technology continues to evolve, this limit is changing.

One way of calculating SSD endurance ratings is Drive Writes Per Day (DWPD). The formula assumes an overwrite of the entire drive once per day for a given number of years (the years might represent a manufacturer warranty for example).

Consider a 100 GB SSD with a DWPD rating of one and an estimated five years of usable life. 100 GB overwritten per day x 365 days in a year x 5 years = 182.5k cumulative writes. 

SSDs designed for enterprise use are more durable, with a higher associated cost. 

Hybrid drives combine the best attributes of HDDs and SSDs. Specifically, the speed benefit of SSDs is maximized by using that storage as a cache for frequently accessed data, and the cost-effective higher capacity of traditional HDDs is maximized for overall storage.

There are two primary types of hybrid drives: 

- Dual-drive hybrid: two physical drives are installed (one SSD, one HDD). The user or the OS then manages what data is stored on each drive. 

- SSD hybrid: the SSD is contained in the same physical device as the HDDs. Data management is handled by the storage device itself. 

Hybrid drives may be an effective solution for some file servers. 

When it comes to selecting a storage solution for servers, there are several points of comparison. As a general rule, the following considerations must be made. 

- Noise: SSD is quieter 

- Power: SSD consumes less power

- Capacity: SSD and HDD are about equal

- Cost: HDD is cheaper per GB of capacity 

- Durability: SSD is less susceptible to physical damage 

SSDs are appropriate in servers that support performance-oriented applications, especially those without too any write functions. HDDs are appropriate for servers that demand a high capacity at an economical rate, especially when performance is less of a concern, Archived data, for example, might be a good choice for HDD.

# Hard Disk Interface Types 
Storage requirements on a server are significantly different from those of a standard workstation. First, a server may be required to have far more storage capacity. Next, the data on the server's storage devices may need to be accessed more quickly and by many more clients. Finally, server storage needs a very high degree of redundancy. 

While a basic server configuration might start with a single internal HDD, it is much more likely that the server will have multiple drives installed to increase capacity. 

There are several interfaces for attaching storage to a server. Some are internal, others are external. The choice between HDDs versus SSDs is fairly straightforward. The choice of what interface is required is much more difficult. Server motherboards will support specific interface connections, and you must choose storage disks that are compatible. 

# Direct attached storage 
Internal storage, also known as DAS, begins with an evaluation of performance and cost, which leads you to choose the appropriate interface for the disk controller and the disks themselves. The considerations are pretty simple - the better the performance, the bigger the cost. 

- SATA: Serial Advanced technology Attachment 

- SAS: Serial Attached SCSI

- NVMe: Non-Volatile Memory Express   

# DAS Controllers and Drives 
The Serial ATA specification uses a dedicated connection for reading from the drive and a separate dedicated channel for writing to the drive. Unfortunately, SATA is a half-duplex technology, meaning that it can manage either a read or a write transaction at a given moment, but it cannot do both simultaneously. 

SATA is commonly found in end-user workstations, where performance is far less of a concern. It may also be found in servers in situations where cost is more important than speed. In many cases, certain data do not have to be accessed extremely quickly. 

SAS will almost always be a better choice for enterprise server solutions than SATA is. It has a much better performance-to-cost relationship, it includes error checking capabilities, and it is much faster for both reads and writes. Part of how it achieves this better performance is through full duplexing, or the ability to read and write data simultaneously. SAS is also much more scalable it supports up to 128 devices. 

SAS utilizes SCSI commands, but unlike SCSI, it moves data serially rather than in parallel. This is another attribute that gives it better performance. SAS is a great choice when performance is important but cost is still a consideration. 

Note: Many servers will support both SATA and SAS, and therefore one practice is to use SAS for hot or frequently accessed data, while using SATA for cold or less commonly accessed data. This strategy uses the best features of each of the technologies by balancing cost and performance based on the type of data. 

NVMe implementations are a far more expensive endeavor, but the performance benefit over SAS is immense. This is the future standard for server drive interfaces, so keep that in mind when you're making purchase decisions. What makes NVMe so powerful is its reliance on the PCIe bus, rather than a dedicated storage bus like SAS and SATA use. This bus carries a great deal more data and is full duplex. NVMe transfers are basically 1 Gbps per PCIe lane. Therefore, a 16 lane bus (which is a motherboard specification) provides a 16 Gbps transfer rate. The potential downside of NVMe, besides its cost, is that the benefits are usually only realized for large file transfers. Basic small transfers, such as booting the OS, will not necessarily display any significant increase. 

Comparison of the three DAS implementations:

- SATA when cost is more important than performance, less need for scalability.

- SAS to balance cost and performance, scalability

- NVMe when performance is more important than cost, especially on servers that see lareg file transfers. 

# DAS Drive Connectors 
The M.2 specification, also known as the "Next Generation Form Factor", defines an interface connection for SSDs, SATA, and NVMe drives. 

This standard provides a more flexible form factor to permit the design of drives that will connect easily to server, laptop, and desktop motherboards by using the USB, PCIe 3.0 and SATA interfaces. 

M.2 connectors are notched, or keyed, so that they can only fit into the motherboard slot one way. The drives and boards will be labeled as B, M, or B+M. These connectors are the standard for current SSDs.  

- M.2 B standard - 6 pins on the smaller tab

- M.2 M standard - 5 pins on the smaller tab

SSDs that utilize the M.2 standard come in different physical sizes. This can matter when trying to fit them into server cases. One of the key considerations is heat dissipation. 

PCIe is an expansion bus on the motherboard. A variety of different expansion cards may be attached to the bus, including NICs, graphics cards, and SSD controllers. Servers containing a PCIe bus may have SSDs added to increase storage capacity and performance. PCIe-compatible SSDs have the appropriate form factor to be used in the motherboard expansion slot. 

Devices connected to the PCIe bus may communicate at up to 15.75 Gbps, which represents a significant improvement over other communication busses. These devices also tend to be more expensive than the more common SATA III storage solutions. 

It is not always practical for all storage devices to be contained inside the body of the server. External storage may be used to mitigate concerns over heat, physical space inside the server, or portability. 

The external serial advanced technology attachment storage device transfers data at the 6 Gbps rate defined by SATA III. 

USB3 and USB-C have largely replaced eSATA as external storage busses, and eSATA is considered to be a workstation-level technology, rather than a server solution. 

USB solutions have been around for a very long time. The modern implementation is USB-C. This expansion bus may be used for a great many different peripherals, including Ethernet connectivity, displays, input devices, and storage devices. 

Most sysadmins will not choose to add USB drives to a server for security, performance, and reliability reasons. External drives can be helpful in some situations, including backups, restores, and data transfers.

Another storage media type is Secure Digital cards. These storage devices are mostly found in tablets, laptops, cameras, and other peripheral devices. Servers may have SD card slots to facilitate data transfers from external devices. External card readers may also attach to servers via USB connectors.

# RAID Levels and Types 
To provide greater redundancy and fault tolerance, the server's storage may be managed by a redundant array of independent/inexpensive disks controller (RAID). There are many types of RAID arrays, and you will choose which types are appropriate depending on your needs.

- RAID 0: Disk striping, very fast but no fault tolerance, loss of data with 1 failed drive. 

- RAID 1: Disk mirroring, Fault tolerance, inefficient use of capacity, Protects data even with the loss of 1 drive. 

- RAID 5: Disk striping with parity, Speed and fault tolerance, Protects data even with the loss of 1 drive.

- RAID 6: Double parity, Fault tolerance with parity information written twice, Protects data even with the loss of 2 drives 

- RAID 10: Disk mirroring and striping, Mirrored striped drives for speed and fault tolerance, Protects data even with the loss of 1 drive. 

Raid 0 Disk Striping, this RAID design provides a great deal of speed but no redundancy whatsoever. The lack of redundancy means that there should never be mission-critical information stored on it. It may be appropriate for caching and other non-critical data. RAID 0 requires a minimum of two disks.

RAID 1 Disk Mirroring, this RAID design provides a very high degree of redundancy. All content is written to both disks, and if one disk fails, the other disk has everything. This solution is excellent for mission-critical situations. The downside to mirroring is that drive space is not very efficiently used. RAID 1 requires a minimum of two disks. 

RAID 5 Disk Striping with Parity, this RAID 5 design provides a good balance between performance redundancy, and cost effective capacity. Data is distributed across the stripes on the disks, as with RAID 0, but additional parity information is also written to the disks, which permits data to be recreated if one of the drives in the array fails. RAID 5 is a good general solution for most servers, though the performance of its writes is dependent of the RAID controller used. RAID 5 requires a minimum of three HDDs. 

RAID 6 Disk Striping with Double Parity, this RAID 6 is designed to distribute data across a minimum of four HDDs the same way that RAID 0 and RAID 5 do, but it also distributes parity information across two disks. The result is that a RAID 6 array can recover data even with the failure of two HDDs. Reads are quick, like RQAID 5, but writes are slower die to the duplication of the parity data. It is a good general solution as long as the performance hit on write tasks is not a problem for your environment. RAID 6 requires a minimum of four HDDs. 

RAID 10 Disk Mirroring with Striping, the last RAID solution that we'll look at is RAID 10. Basically, this is a RAID 0 stripe set that is mirrored. Rebuild times are fast, but the per-gigabyte storage cost are not as efficient as with RAID 5 or RAID 6. RAID 10 requires a minimum of four

Note: Recall that a RAID array is only one layer of data protection plan. You should still be doing data backups on a regular basis, and in fact you may also be using other data protection tools, such as Windows Volume Shadow Copies.  

Just a Bunch of Disks (JBOD) is a term for a collection of HDDs, often of different sizes and specifications, that are not organized into a normal RAID array. Instead, they are aggregated together into one ore more logical drives. There are no performances or fault tolerance benefits to using JBOD. It is easy to scale, flexible, and easy to manage. 

Software RAID vs Hardware RAID, software RAID relies on the OS to manage the RAID array. Fist, that assumes the OS is capable of doing so, most server OSs can, but most client systems cannot. The computer's primary processing power handles the array. However, software RAID is usually cheaper that hardware RAID (it's rolled into the cost of the OS). 

Hardware RAID relies on a separate controller to manage the array. This RAID solution does not consume resources from the system. It is typically faster, more reliable, and more flexible. Those advantages mean a higher cost. 

Software RAID advantages: less expensive, fewer components to manage. Disadvantages are less flexible and consumes system and OS resources. 

Hardware RAID advantages: faster, more flexible, does not consume server resources. Disadvantages are that it is more expensive, more components to manage, and more complex.  

# Shared Storage 
Direct attached storage (DAS) inside of a server is not the only storage solution. Network-based storage may also provide a cost-effective and scalable way to add capacity. NAS and SAN solutions may be used to extend storage in the enterprise. 

# Network File Sharing Protocols 
One of the most common servers on the network are file servers. These devices are designed to store large numbers of files. Workstations access to these files from across the network. Application layer protocols manage file access. The two most common protocols are the Network File System (NFS) and Server Message Blocks (SMB). 

The NFS is common in Unix-based environments, though Microsoft Windows Server can share out directories to Unix Linux clients with it. NFS includes the ability to protect the shared directories by using permissions. 

NFS is configured in Linux by using the /etc/exports file. You must also reload the NFS daemon after making changes to this file. In this example, you make a directory named /projects available to a network client named workstation01. The client will have read and write access: /projects workstation01 (rw, sync). You will also control access to the file by using standard Linux permissions, so you set NFS permissions to be open. 

Note: If a user is logged on with root privileges to a linux client workstation, the user may retain root privileges across the NFS connection. This a bad security practice, so you may consider using the "root_squash" option to remap their connection to the local nfsnobody account on the NFS file server. 

NFS client for Windows, to install the NFS client on windows 10, use the windows features function of control panel. To install NFS services on Windows Server, use the Add and Remove Services console in Server manager. 

The Server Message Block protocol also may be used to share out folders from a NAS (as well as from a traditional file server). SMB is the standard Windows protocol for sharing, though there is an SMB client that can be installed on Linux computers to permit them to access resources shared from a Windows server. You can also install a service named Samba on a Linux server to share out directories from the Linux box to Windows clients using this native Windows protocol. To share a folder from a Windows Server system, right click on the folder, select the sharing option from the context menu, and then configure access. Alternatively, you can select Advanced Sharing form more options. 

Note: The Common Internet File System (CIFS) is a dialect or an implementation of the SMBs protocol. Most references will be to SMB, and that is the proper term by today's standards. 

# Network Attached Storage (NAS)
An NAS device is essentially a group of storage drives with an NIC. NAS can be used to quickly and easily add capacity. Some NAS solutions can even be deployed with RAID configurations in order to better protect your stored data. 

NAS storage adds another node to the network. The storage device consumes at least one IP address. It relies on available network bandwidth for performance. Adding an NAS to an already overwhelmed network increases network traffic and may result in unacceptable delays for users and applications to access data. On networks with adequate bandwidth however, NASs are quick and easy ways of adding storage. 

NAS devices share out folders to network clients using either NFS or the Windows solution of SMBs. They are basically simple file servers. NAS devices are easy to add to the network and relatively inexpensive, but their performance is affected by the overall network performance. As such, an NAS may not be the best choice for an enterprise storage solution. 

# Storage Area Networks (SAN)
Storage area network devices provide greater scalability, fault tolerance, and performance than do NAS devices. SANs, however are also significantly more complex and more expensive. 

While the SAN is technically the supporting network between the servers and the storage devices, a complete SAN solution is made up of three primary components, in addition to the client workstations. The first component is one or more servers that manage access to the data. The second component is an isolated network between the servers and the storage infrastructure. The final component is the storage infrastructure itself. SAN allow organizations to connect disparate types of storage, such as tape and optical media. SANs also connect data storage across physical boundaries, such as remote data centers. 

Note: The SAN infrastructure is transparent to the end user. In the case of a Windows user, they may simply have a drive mapped on their computer and will have no idea what the storage structure actually looks like. 

- The servers may be Microsoft Windows Server installations. The server hardware will likely contain HBA cards for access to the storage infrastructure. 

- The isolated network is the communications path between the servers and the storage infrastructure. There is typically a great deal of redundancy in the network to ensure that data access is highly available.  

- The storage infrastructure includes the actual storage drives which are housed in separate boxes from the servers. The disk arrays consist of many HDDs, controllers, and the supporting components to connect to the SAN network. 

An HBA card provides an interface between the motherboard's PCIe bus and a data bus that is usually external to the server, such as an SAN. HBA's are not typically intelligent expansion cards, but they can come with additional features, such as RAID controllers, to extend their functionality. At their most fundamental, however, they are simply bus adapters. When you purchase a server, it is likely to include the option for HBA expansion cards.

Connector Types for SANs, the Fibre Channel protocol is usually implemented over fiber optic media. Connecting the server HBA cards, the SAN switches, and the storage devices requires the appropriate fiber optic ports. Common connectors are SFP and its variations, or quad small form factor pluggable. 

SAN protocols, there are two primary communications protocols used to support SAN solutions. The first is Fibre Channel, and the second is Internet Small Computer Systems Interface (iSCSI). 

Fibre channel, this SAN design uses Fibre Channel protocols to carry SCSI commands over fiber optic cables. This implementation requires specialized network devices. This is the most common SAN structure. 

Fibre Channel is a protocol that provides block level data transfers over optical media. The fibre channel protocol carries SCSI or NVMe commands between server nodes and storage devices. Fibre Channel SANs may be organized in a point-to-point (direct) or a switched topology. The point to point design is simple but not fault tolerant or scalable. It consists of a simple connection from the server to the storage device. The advantage is scalability and multiple paths between the SAN components. The switches may optimize the data transfer traffic and provide redundancy. 

Many enterprises will implement a homogeneous SAN solution from a single vendor. These SAN switches operate in native mode. The SAN vendor may provide additional proprietary software for these solutions. SANs that utilize components from different vendors have an open fabric heterogeneous design.   

Fibre Channel over Ethernet (FCoE) represents a significant improvement in the SAN implementation. The FC protocol is embedded in Ethernet frames. The advantage to FCoE is in the network infrastructure, which is simplified, using the same 802.3 Ethernet-based network that the standard data network uses. There are fewer specialized devices, a single standardized Ethernet cable in the data center, and an overall lower cost. The SAN traffic uses the same path as regular network traffic. While traditional Fibre Channel may have greater performance, FCoE is rated up to 40 Gbps, which is often sufficient for most enterprises. 

Connectivity in a FCoE SAN is provided by Converged Network Adapters (CNAs). These expansion cards integrate the role of a Fibre Channel HBA and a standard Ethernet NIC into a single component. 

Internet Small Computers Systems Interface (iSCSI), the iSCSI  protocol is a common SAN solution for small and medium-sized organizations. It provides block communications by using SCSI commands over a traditional Ethernet network. 

iSCSI implementations have a client component and a target component. The client component may be a software-based iSCSI initiator. Such software is often integrated into the server OS. It is inexpensive and relatively easy to configure. An HBA may be added to the server itself and provides a hardware solution. HBA implementations are faster, more complex, and more expensive. You'll have to evaluate whether such additional complexity and cost is worth it. 

The target component is the iSCSI target. This is the storage device itself, or the target for the iSCSI connection from the initiator or HBA. 

iSCSI performance relies heavily on the underlying network infrastructure. iSCSI can be implemented on a network as slow as 1 Gbps, but the recommendation for an enterprise production network is 10Gbps using either copper or fiber optic media. 

The iSCSI standard also includes some ways of speeding up the data transfer, including multipathing. It is also suggested that the iSCSI network be dedicated to server to storage traffic only. Another reason to use a dedicated network is that your data is traveling in IP packets, which are susceptible to packet sniffing attacks. Data can be protected by using Internet Protocol security, but that adds an additional layer of complexity, which can negatively impact performance. 

Choose iSCSI for the following: Cost is an issue, connecting many hosts to one storage target (several servers storing different data on a single storage server). , training is not available for IT staff for FCoE, less complex infrastructure.  

Choose Fibre Channel: Performance is paramount, SAN components are widely distributed. 