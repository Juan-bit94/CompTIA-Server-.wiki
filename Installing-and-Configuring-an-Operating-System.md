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

