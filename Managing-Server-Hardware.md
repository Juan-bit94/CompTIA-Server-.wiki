# Introduction
Server hardware is managed differently than workstation hardware. The server chassis is usually designed to fit in a server rack, which helps to manage server power, networking, cable management, and security. 

# Objectives

- Manage the physical server

- Administer the server and storage

- Troubleshoot server hardware 

# Manage the Physical Server
The form factor for most servers is rack mountable, meaning the server chassis is designed to be installed into a rack in the server room. The chassis is designed to house redundant components, such as power supplies, HDDs, and NIC. Racks also help to organize power and networking cabling. 

# Server Chassis Types
Servers are available in a tower form factor, much like a standard workstation, or in a rack-mounted form factor. 

A server with a tower form factor fits easily into space not normally designed for large servers. Tower servers are arranged on shelves or tables, where they are easily accessed. Tower form factors are less space efficient than rack-mounted servers, however they consume space vertically. 

Servers may also be deployed as blades. Multiple blade servers are installed in a single chassis, or blade enclosure. Each blade has its own CPU, memory, and storage connections, but all share redundant power supplies, cooling, and other components. The blades themselves are hot swappable in the event of a failure or a need to scale the system. 

Blade enclosures are often standardized into units for installation in racks. The enclosures provide the blades with redundant power, network connections, and cooling. Because there are fewer supporting components, the blade systems are more heat efficient. 

Blades and blade enclosures are particularly useful for web servers, virtualization servers, and clustering. Several blades in an enclosure consume less power, generate less heat, and use less space than do standalone rack-mounted or tower servers. 

The rack form factor is standardized and offers a great many advantages. The racks are 19 inches wide, and their vertical height is measured in units. The servers mounted in a rack are stacked very tightly together for cooling and space efficiency. The rack may also support other network devices, such as routers and switches, that are the same standardized size. 

Such standardization makes it much easier to store, organize, and secure the servers and related devices. The racks themselves are mounted to the floor. Aisles in front of and behind the servers provide administrators with access to physical connections, etc.   

# Mounting Server and Network Devices in Racks
Rack mounting is the most common form factor for most server rooms. These deployments start with a standardized storage rack. The rack is secured to the floor for stability. It is also usually installed into an isolated server room to provide physical security, dedicated power, and cooling. Once the rack is installed, power is drought to it, and then servers and network devices are placed in it. 

The number of available storage units defines rack size. As noted earlier, rack-mounted servers are one or more units in size. For a very small facility, a 6U or 8U rack may be sufficient to house one or two servers, a router, and an uninterruptible power supply (UPS). 

For larger environments, a rack as tall as 42U may be deployed. Large server rooms and data centers may have a great many of these full-sized racks. Small racks may also be used in network closets for devices such as routers, switches, patch panels, and telecom devices. 

Rails are attached to the server's chassis and then the rack. These rails permit the server to slide forward out of the rack for service or removal. 

Adequate air circulation is essential to keep the devices mounted in the rack cool. Heat is detrimental to the performance and lifespan of electronic devices. Best practices for cooling rack-mounted devices:

- Provide air circulation through the rack doors (front and back).

- Use fans to circulate air through the rack. Take care to address dust and other contaminants that might cause additional issues. 

- Do not fill a rack to capacity. Too many devices may provide a heat load that the rack cannot dissipate. 

- Monitor temperature. Some servers, for example, include temperature sensors on the motherboard and chassis. These components may also include alert capabilities. For centralized administration, monitoring software aggregates temperature and other environmental concerns (humidity) into a single dashboard.

Environmental sensors may be installed in racks to better manage the server. Running servers with optimal environmental conditions extends their lifespan. The sensors also alert you to potential problems before downtime is generated. 

Examples of environmental sensors:

- Temperature

- Humidity

- Water

- Door closure

- Airflow

The sensor may communicate via simple mail transfer protocol (SMTP) or through proprietary interfaces. They may participate on wired or wireless networks. 

An air conditioner is one critical method to control server room temperature. Air conditioner units must be sized properly to provide the appropriate amount of cooling. The target temperature for most server rooms is between 68 and 71 degrees Fahrenheit (25-27 degrees Celsius). The maximum temperature range should be 50-82 degrees Fahrenheit.  

Calculating the capacity of the computer room air conditioning (CRAC) unit requires the following: IT load x 1.3. The IT load is the power consumption of all devices, measured in watts. Device vendors provide the power consumption values in their documentation. This calculation results in a system rating for the CRAC unit measured in British Thermal Units (BTU). Air conditioner units are rated for a number of BTUs.

Server racks are organized into rows with aisles in between them. The aisles are there not only to provide physical access to the racks for admin but also to act as conduits for air ventilation. Organize the server racks to blow hot air into one aisle and pull cold air from another aisle. Orienting all the servers the same way maintains a flow of hot or cold air in the aisles to ensure efficient cooling. 

Servers, especially the multi-unit devices, are very heavy. Tall racks require you to lift a server to or over the level of your head. Proper lifting techniques are recommended. It is essential to ensure the rack is secured to the floor. This prevents servers that are pulled forward on rails from overbalancing the rack and causing it to tip over. Floors must also be rated to properly support the weight of the servers, the rack, and any other IT equipment. 

Power Distribution Unit (PDUs) allocate power from the UPS to the rack-mounted devices. The PDUs are much more complicated than a simple power strip. They may include power monitoring, circuit breakers, and consumption measurements. It is a best practice to provide balancing and redundancy. 

For example, a server with two power supplies has each one attached to a different PDU (which is attached to different UPS devices). Ensure that the devices connected to the PDU do not exceed its rating, especially in a failover situation. 

The servers mounted in a rack connect to a single device that switches its attention among the servers. This device, known as a Keyboard video mouse (KVM) switch, has a single keyboard, monitor, and mouse attached to it, with connections to many servers. KVM switches provides keyboard, video, and mouse functionality to a great many servers while consuming very little space. 

Dedicated consoles are another alternative. The console integrates a keyboard, monitor, and mouse into a single 1U tray that stows in the rack when not in use. 

IP KVM switches use ethernet network connectivity to communicate with servers. These switches allow for remote administration from any distances. Traditional PS2/USB KVM switches operate within the limits of the server room. To decide on which KVM solution is best, evaluate the size of your server room and the number of servers you are supporting. 

It is worth noting that remote administration via Remote Desktop Protocol (RDP) and Secure Shell (SSH) connections is very common. Use KVM connections when a more direct connection is required. 

# Power Cabling 
Redundant power is provided in many ways. First, the data center may have multiple electricity sources. Next, the server room connects two or more electrical circuits in the building. The server room has one or more UPS devices. The racks have multiple PDUs, and each server has multiple power supplies installed. 

Ways to implement power redundancy:

- Electricity brought in by two different service providers (power companies)

- Electricity available via generators during an outage

- Multiple electrical circuits in the building that are isolated from the rest of the buildings power. 

- UPSs

- Multiple PDUs

- Multiple power supplies installed inside the server. 

Power conditioners, either as separate devices or integrated into the power distribution devices, help to ensure the flow of electricity is steady. 

You may see a variety of power connector from factors, but it is common to see the NEMA 5-15P and IEC C13/C14 connectors. 

# Network Cabling 
The network segment to which the servers are directly attached may include redundancy to help ensure availability and performance. In addition, connectivity might include twisted pair or fiber optic network media. Such media has standards that you need to know for successful management. 

Redundant networking refers to eliminating single points of failure in the network infrastructure. Such redundancy is usually implemented in a mesh topology, where there are multiple communications paths through multiple network devices. Redundancy is particularly important for servers. 

Redundancy for server to server communication (database replication, etc) and between the server LAN and the workstation LAN is usually sufficient. 

The first area of network redundancy for a server is multiple NICs. Like any other component, NICs can fail, which would take a server with a single NIC offline. Administrators may choose to install additional NICs in the motherboard's expansion slots. 

Once redundancy is achieved in the server, the next component is redundant network media. Because the server has multiple NICs, network media, such as twisted pair cable, is attached. This helps eliminate a disconnected or damaged cable as a single point of failure. 

The next layer of redundancy is network switching. Two server NICs, with one network cable each, could be plugged into a single switch. When configured for NIC teaming, this design can increase bandwidth. The switch however, is still a single point of failure. To mitigate the risk, the cable from one server NIC could be plugged into a different switch than the cable from the second NIC. 

Each network segment is connected to other segments via a router. If the router fails, the network segment is isolated from the rest of the network. A standby router may be configured to take over if the primary router goes offline. 

Ensure network components, such as firewalls or routers, are not configured to block traffic in a manner that interferes with redundancy. 

# Transmission Media Types
Most data network use either copper or fiber optic cable media or radio based wireless media. 

Copper cable is used to transmit electrical signals. There are two main types of copper cable: twisted pair and coaxial. Copper cable suffers from high attenuation, the signal loses strength over long links.

Fiber optic cables carries very high frequency radiation in the infrared light part of the electromagnetic spectrum. Fiber optic cable supports higher bandwidth over longer links than copper cable does.  

# Server hardware maintenance 
Server administration may be performed locally (logged in to the server directly) or remotely (logged into the server over a network connection). Each method has its advantages, remote connectivity is preferred and usually the most convenient. 

Components such as CPUs, graphics processing units (GPUs), memory, and storage are often specialized for servers. These components often tolerate higher workloads and provide greater resiliency compared to workstation components. Such components, such as storage disks, may be hot swappable. 

# Local Hardware Administration and Out-Of-Band Management 
It is best practice for administrators to manage servers and other network devices remotely, which is often done over the production network using protocols such as SSH, Virtual Network Computing (VNC), and Remote Desktop. Mixing the two traffic types isn't usually a problem. The network connection is available for the administrators as long as the server or other network device is online. 

Out-of-band management uses a second dedicated physical connection to the server known as a console port. This connection provides administrative functionality through specialized software that allows for control of the device independently of the OS. A sysadmin can manage a server even if the OS is offline or uninstalled.

Reasons for out-of-band access:

- Increased security by separating administrative traffic away from production network traffic. 

- Remote power on and power off of servers and other network devices. 

- Additional remote connection if the primary remote management tool is unavailable 

- Unified extensible firmware interface/BIOS level access to servers

- Remote drive access

- Remote console or terminal access that is used for troubleshooting or configuration

- Virtual administrative console that is used for access to VMs

Connection types

- IP keyboard/video/mouse (IP KVM)

- RS-232 serial ports

- USB

- Modem that permits remote dial up 

The SNMP allows for network monitoring to help anticipate and address problems. If the network devices are down and SNMP info is no available, then out of band management will be essential. 

Your server room may be equipped with a crash cart for local out of band management. The cart contains a secured laptop that is used solely for out of band connectivity to servers and network devices. It is mobile and designed for an admin to stand and use it comfortably. The cart includes all necessary cables for establishing an out of band connection to any device in the server room. 

Local hardware administration includes the physical replacement and reconfiguration of failed components. Often, this reconfiguration is accomplished by connecting to the server with a KVM switch or a crash cart equipped with a laptop and appropriate connection cables. While most server administration takes place over the standard network, out of band management uses a dedicated connection with greater access to the server's BIOS/UEFI settings, NIC configurations, RAID controllers, and other firmware management tools. 

The KVM connection may be accomplished by using a KVM in a rack drawer. The server's interface whether GUI or CLI, will be displayed on the KVM. The KVM device may be connecting to the server via an IP based network connection or a serial connection, such as USB.  

# Manage Server Components
