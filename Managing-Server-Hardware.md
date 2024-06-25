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
Vendors provide a Hardware Compatibility List (HCL). This permits sysadmins to discover hardware that may or may not function correctly with a given OS. Its beneficial if you are dealing with custom-built or nonstandard hardware configuration. 

Microsoft provides the Windows Server Catalog website to consolidate information about server hardware tested for Windows Server products. 

Red Hat provides a website where sysadmins can search for hardware and vendor compatibility for the various RHEL.

One of the critical components is the server's CPU. The processor handles the actual "thinking" for the server. Server CPUs are often more powerful, complex, and expensive than the CPUs found in end-user workstations. 

For example, Intel's primary server CPU is the Xeon processor. This processor usually has a much larger L3 cache than an Intel i7 processor does. This cache helps increase performance. In addition, Xeon processors are designed to work longer under heavy loads that servers experience. 

Intel Xeon processors support the use of EEC RAM. EEC RAM is a feature that permit server class CPUs to operate more quickly and more reliably than a typical workstation CPU does. 

Modern processors have multiple cores, or processors within the processor package. Server CPU packages have many cores, which permits code to be processed simultaneously. Modern processors also support multi-threading, in which each core is capable of working with two processing threads. Applications believe that there are multiple processors (or cores) installed, and the workload is distributed across them.

Hardware-assisted virtualization is an essential feature to be aware of for server CPU selection. Because so many of today's servers are virtualized, it is critical to ensure that your server hardware platforms can host VMs. Hardware-assisted virtualization is a set of virtualization instructions for the CPU. 

An example of a modern server processor can be seen by examining an Intel Xeon Gold6240R Processor, which offers up to 24 cores to the OS. This processor supports multi-threading and Intel Virtualization Technology (VT) for hardware-assisted virtualization. 

When sysadmins think about servers, they rarely consider graphics processing. Many server OSs have no GUI whatsoever or may have only a basic GUI. The idea of GPUs is to offload processing away from the CPU, freeing up the CPU for processing only it can do. If some tasks are carried out by the GPU, then the CPU has more time for other jobs. These devices are often referred to as General Purpose GPUs. 

Memory, or RAM, is a temporary storage location used by the CPU (and by some GPUs). RAM is a standard benchmark for anticipating a server's capabilities. Workstations also utilize RAM, but often a server requires far more RAM and better performance. 

RAM speed is measured in MHz, and its quantity is usually measured in gigabytes (GB). The third common performance attribute of RAM is its bandwidth, which is measured in Mega Transfers/second (MT/s). Modern server memory is usually available in Double Data Rate (DDR) format. 

For example, a Dell PowerEdge 940 rack-mount server contains 48 RAM slots for DDR4 memory, for a maximum of 6 terabytes (TB) of memory depending on the type of RAM installed. 

It is important to try to predict the quantity of RAM required for a server. Such a calculation begins with the desired OS. Next, consider any applications that will run on the server. Finally, understand how those applications use memory. Some services are far more RAM intensive than others. Database servers and virtualization hosts require a great deal of memory, while file servers and basic web servers use significantly less.

VMs need the same quantity of memory allocated to them as if they were physical server. One advantage that VMs have is that the sysadmin can reallocate RAM among them to ensure efficient memory use. 

Not every physical server has the exact specifications or hardware configuration that you may require. Like a workstation computer, servers usually have at least one expansion slot. These slots allow additional hardware cards to be inserted, extending the functionality of the server. 

The most common card type is Peripheral Component Interconnect Express (PCIe). One common example of a PCIe expansion card is an NIC. You might add a NIC to a server if you need to connect the server to multiple networks or an integrated NIC has failed or is not fast enough for your needs. 

The platform controller hub on modern server motherboards manages the data buses that are not integrated into the CPU. These buses include peripherals. The CPU itself is responsible for PCIe graphics management as well as access to RAM. 

The primary expansion buses on the server are the Universal Serial Bus (USB) and the PCIe. Each of these buses permits additional devices to be attached to the server. In the case of PCIe, the devices include other USB connectors, NICs, storage controllers, or graphics cards. For USB, the devices include input devices or external storage devices. 

For interface types, there are a variety of different ports on the back of the servers. These interfaces connect additional peripheral devices, provide network connectivity, or attach to the KVM switch. 

Common ports:

- USB for storage devices, keyboards, and mice

- RS-232 for console management

- VGA/HDMI for video

- Rj-45 for Ethernet, console management

Server components are constructed for durability and longevity under intense workloads. Processors, memory, storage devices, and expansion cards are designed to handle the demands of servers. Many vendors construct their server systems to be compatible with Microsoft Windows Server, or particular Linux distributions. If you upgrade components or build a custom server solution, be careful to reference the HCLs that apply to your chosen OS. 

# Storage Drives 
Most servers utilize at least some internal storage in the form of one or more HDDs. These drives attach via SATA, SAS, or SCSI controllers. OSs are installed on one of these drives, servers may also be connected to external storage, such as network attached storage (NAS), SAN, or just a bunch of disks (JBOD) devices. 

More storage drive maintenance consists of discovering sections of the drive that may no longer be writable and anticipating drive failures. Storage disk failures are common issue that plagues most computers, including servers. 

Storage disk failures are often related to human error, firmware issues, or physical damage. For human error, ensure any BIOS/UEFI configuration changes are tested and documented before implementation. Test and apply manufacturer firmware updates, too. Storage disks are susceptible to heat damage, so proper cooling and ventilation are essential. This ventilation is necessary for many of the server's components, not just for storage disks. 

Both Windows Server and Linux include a variety of disk maintenance utilities. 

- Windows has the chkdsk tool to aid sysadmin with disk maintenance. Chkdsk scans a storage disk for errors within the NTFS file system. Use the following chkdsk syntax to verify the M: drive and fix any errors: chkdsk m: /f

- Linux includes a similar utility named "fsck" to check disk file systems. This tool includes the option to fix discovered errors. Here is the syntax: fsck /home

Misconfigured settings in the BIOS or OS configuration files may also cause storage disks not to be recognized. Mistakes in the Windows Registry or the Linux /etc/fstab file may also cause disks to be unrecognized or inaccessible. 

Log files, such as Windows Server Event Viewer or Linux dmesg kernel log, provide clues about storage disk issues or imminent failures. 

Administrators use many strategies to mitigate storage disk failures. Backups, RAID arrays, and data redundancy are all examples of mitigation techniques. Proper disk maintenance practices are also part of these strategies. 

# Hot-Swappable Hardware
Hot-swappable devices are added or removed from the server without a reboot. This is essential for servers because reboots are downtime. The most common device is a USB flash drive, but servers can support many other hot-swap components. In some instances, power supplies, HDDs, RAM sticks, and even CPUs may be added or removed without restarting the server. Check the hardware specifications, as well as the OS requirements, to better understand exactly what devices are hot-swappable on the system. 

There is nothing specific about the disk drive itself that makes it hot swappable. Instead, replacing HDDs without restarting the server is a combination of the capabilities of the physical server bays, the OS, the RAID controller, and the file system. 

Some systems use HDD cages installed into the server chassis as bays for multiple storage devices. These cages maximize drive density and enable quick HDD changes in environments where hot-swap storage is used. 

For hot-swap cards, storage arrays may be made accessible or be controlled by Host Bus Adapter (HBA) and RAID controller cards. These cards are essential server components and therefore, may also be hot swappable. NICs may also be hot-swappable, depending on the system configuration. Check expansion card specifications and OS features.

The server may contain other devices that are also hot swappable. Most servers are configured with dual power supplies to help ensure uptime. When one of the power supplies fails, the other one continues to power the server. Internal cooling devices, such as fans may also be hot swappable, depending on how they are powered.

# Troubleshoot Server Hardware
Hardware failure indicator can take many forms. Initially, predictive failure analysis might inform your troubleshooting. There may be visual or auditory indicators, such as lights or beep codes. System failures such as crashes or lockups also indicate possible hardware issues. 

Hardware failures may be caused by technical issues or environmental issues, such as temperature or static electricity. Failures may also be caused by misconfigurations by sysadmins, which can occur in the BIOS settings, the OS, or applications. Log files may be useful in troubleshooting hardware failures.   

# Indicators of Common Hardware Problems
There are many signs of imminent failure. Servers can communicate a vast amount of information to systems administrators. Log files, visual indicators, performance monitoring, and predictive failure analysis can all be used to anticipate problems. 

Predictive failure analysis uses evidence from component use and direct experience to anticipate hardware failures. Storage device vendors, for example, may provide statistics that indicate the potential lifespan of devices. Your organization may also be able to generate predicative failure information by examining trends with service desk software, log files, and other internal measures. 

Servers and their related components provide many visual and auditory clues about problems. LEDs can communicate the devices status, check the documentation to interpret the colors. 

For example, you see a log file entry in Event Viewer that indicates a possible HDD failure. Upon entering the server room and examining the server housing the suspect drive, you notice that of the six HDD bays in the hot-swap cage, five are displaying a green LED, while the sixth shows a red LED. The logs and the indicator lights help to identify exactly which HDD has failed.

A burned smell may originate from power supplies and other electrical equipment, indicating a problem. Components that overheat may give off the scent of burned plastic or wiring. System crashes or lockups can indicate various issues, including problems with power supplies, RAM, the motherboard, and other devices. 

These lockups can also suggest problems with device drivers or other software, rather than hardware. 

Memory sticks are particularly susceptible to power fluctuations and static electricity. Failed or failing RAM causes OS instability. With Windows Server, this usually causes a Blue Screen to occur. This Windows crash screen provides some clues as to the problem on screen or via a memory dump file that can help identify problems leading up to the crash. If the server successfully restarts, check the log files for more information. On Linux servers, a kernel panic error may indicate problems with RAM.  

A small battery, such as the kind used in watches, provides a trickle of power to the motherboard's CMOS chip. This chip holds basic configuration information for the server. The battery will eventually fail. When that occurs, settings stored in the BIOS on the CMOS may be reset. The date and time may also not display correctly in the BIOS, but the battery is inexpensive and easy to replace. 

When BIOS or startup errors occurs, or settings do not appear to be configured correctly, be sure to check this battery.

Many different types of errors generate similar symptoms. Crash screens, lockups, and visual indicators all inform you that you need to further investigate the system's stability. Information gathered from sources such as log files and kernel dumps help to lead you toward memory, power supply, motherboard, device driver, and other issues.  

# Causes of Common Hardware Problems
When troubleshooting, it is useful to divide problems into technical, environmental, or misconfiguration issues. 

For technical issues, temperature issues can cause many problems. The temperature may be too high in the server room or within the server's chassis. Within the chassis, cooling fans may fail, and heat sinks may be improperly seated. Internal cable routing for power, HDDs, and other devices may interfere with proper air flow. For random or unexplained shutdowns/performance issues, consider the server's internal temperature.

Most servers are equipped with dual power supplies for redundancy. Many of those power supplies are also hot swappable and can be replaced without bringing the server down. Before installing a new power supply, verify that all power connections to the motherboard and the devices are correctly seated. 

Firmware exists on an embedded chip on controllers such as motherboards, graphics cards and even NICs. The manufacturer may update such firmware to correct problems or expose new functionality. It is possible to render a device unusable if an incorrect firmware update is applied to it or the application process is interrupted by a power failure. When updating the firmware, make sure that the version is correct. 

Use system documentation to ensure that any replacement or upgraded components you install in your server are compatible. Vendors HCLs can also aid in confirming that you are using the right devices. This is particularly true for components such as RAM sticks. Devices that attach to the USB or PCIe busses may be more flexible. 

For environmental, dust and other small particulates are a significant environmental concern in the server room. Dust builds up on fan blades, slowing the fans and preventing them from providing sufficient cooling. The fans also wear out more quickly. On the motherboard, dust is an insulator, keeping heat from dissipating as efficiently. It is vital to make sure that dust does not impede cooling.

Humidity plays an essential role in the server room. Humidity needs to be correctly balanced. Too little humidity, and static electricity may build up. Too much and moisture in the air may condense on components. The recommended humidity level is between 40 and 60% rH. A hygrometer helps you to regulate server room humidity.  

The recommended server room temperature is 68-71 degrees Fahrenheit (20-21.6 Celsius), though the range may be between 50 to 80 degrees ( 10 - 26 Celsius). Some servers have temperature sensors that alert you when the device is overheating, and a thermometer in the server room will help, as well. 

CPU and GPU overheating may be caused by applications overutilizing resources or if the processor is being over clocked. Overheating can also be caused by an inadequate heat sink or a server chassis that does not have the appropriate air flow. 

Misconfigurations are an additional cause of server problems. These misconfigurations may be due to typographical errors or other mistakes by administrators. Common misconfigurations include the following: 

- Incorrect device drivers installed

- Incorrect hardware installed

- Incorrect BIOS/UEFI settings

- Mistakes in the Windows Registry 

- Errors in Linux configuration files

- Incorrect service settings

- Incorrect firewall configurations 

When troubleshooting hardware issues, it is valuable to categorize the problem as technical, environmental, or configuration to better narrow the scope since it helps guide towards the next steps in the process.

# Tools and Techniques for Troubleshooting Hardware 
Examine some tools and techniques that help with the troubleshooting process. This section covers preparing a workspace, physical hardware considerations, information on firmware and diagnostic tools, and log files for OSs.

When troubleshooting hardware, provide yourself with a workspace that is convenient and protects the hardware. A well organized workspace with plenty of room to spread out components is essential. You also need to a good tool kit and containers to keep track of screws and other small parts. Troubleshooting tools"

- Large, well organized workspace

- Tool kit

- Antistatic mat

- Antistatic wrist strap

- Antistatic bag
 
- Compressed air

Now that you have all of that, you can open the case and perform an upgrade. Let's say you want to install more RAM. During troubleshooting (and during installation), ensure that RAM sticks, expansion cards, and cable connectors are properly seated. 

For example, after your RAM upgrade, you discover the server's NIC does not seem to work. Ensure that the NIC was not accidentally dislodged from the PCIe expansion slot where it is installed. Firmly but carefully press down on the components to be certain they are seated correctly and making a good electrical connection. Also, confirm that power cables and data cables (such as SATA data cables to HDDs) are well seated and have not been dislodged. 

For firmware and diagnostic tools, firmware is used to manage individual server components, including RAID controllers, NICs, and other specialized hardware. Firmware is very specific to the vendor and the device. You should only upgrade the firmware with the updates recommended by the vendor. 

Hardware vendors make firmware updates available online and include instructions to apply the updates. In addition, many hardware vendors provide tools to diagnose problems with the hardware devices that they have created. Downloading and using such tools helps to identify issues or misconfigurations. 

One of the components you may wish to test during hardware troubleshooting is RAM. The memory sticks are vulnerable to electrostatic discharge, physical damage, or heat which may cause the RAM to ultimately fail. Unfortunately, such problems may also cause intermittent failures, which are much more challenging to troubleshoot. 

The complete failure of RAM is relatively easy to diagnose. If you know that the server has 32 GB of RAM installed, but the OS only recognizes 16 GB, you can reasonably certain that something is wrong with the memory. 

Software such as the Windows Memory Diagnostic tool tests RAM and identifies specific memory sticks that are not functioning correctly. For a Linux server, download and install the memtester tool.

Earlier in this lesson, you learned about diagnostic tools for storage drives. Windows Server uses chkdsk to search for damaged areas of the HDD. Linux relies on fsck to accomplish the same task. 

You can check NICs by using a hardware loopback device. Use the ping utility to verify that the NIC is functioning correctly. While using ping is not entirely effective in diagnosing hardware issues, it can be a useful step.

- For Windows: ping 127.0.0.1

- For Linux: ping -c 127.0.0.1

Log files are one of the most useful troubleshooting tools available to sysadmins. The Windows log file system is named " Event Viewer ". The primary part of Event Viewer to check for hardware issues is the System log. Event Viewer has many features for filtering and searching log files to help discover exactly the information you need. 

Linux log files are generated by a service named " rsyslog ". By default, rsyslog stores log files in the /var/log directory. 

When the linux system boots, kernel messages are gathered by dmesg. You can run this command, along with a wide variety of options, to display information about hardware that was discovered by the kernel during the boot process. Here are some examples of using dmesg:

- dmesg | less - breaks the output of dmesg into pages

- dmesg | grep network - searches the dmesg output for the keyword network 

For Power-On Self-Test (POST) Codes, when the system boots, firmware runs a series of tests to ensure the expected components exist and are functional. This process is known as a POST. A series of codes are generated when the system fails its POST. These  codes are specific to the BIOS vendor and provide significant clues as to the cause of the failed start process. Codes may include the following:

- failed or missing CPU

= failed or missing memory

- Motherboard failure

- Power supply failure 

POST codes may be stored for later reference or communicated via LED or sound. Some servers include an LCD panel that offers troubleshooting information if the server cannot boot normally, such as POST codes, temperature settings, or indicators of failed hardware. 

Virtualization allows organizations to more efficiently use the compute power available in a server. However, it is possible to overallocated resources to VMs. For example, three VMs on a host server could each be allocated 4 GB of RAM. The host OS also needs RAM, let's sat 4 GB.  That's a total of 16 GB of RAM that has been allocated. However, the physical server may only have 8 GB of RAM installed. Such overallocation can overheat components, such as CPUs, and reduce the system's overall effectiveness. 