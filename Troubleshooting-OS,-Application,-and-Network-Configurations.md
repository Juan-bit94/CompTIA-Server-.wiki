# Introduction 
One of the most important steps in troubleshooting is determining whether a problem exists at the OS, application, or network layer. 

# Objectives 

- Troubleshoot an OS and applications

- Troubleshoot network configurations 

# Troubleshoot and OS and Applications 
Many factors may cause OS and application issues. How you being troubleshooting depends on the symptoms of the problem. There are categories for issues such as hardware, OS misconfigurations or incompatibilities, and more. 

# General Categories 
Help desk tickets may arise due to hardware, OS, applications, and networking failures or misconfigurations. 

When troubleshooting OS and application issues, you may be dealing with a hardware failure. Corrupted files, failed network connectivity, unaligned system clocks, and other items could be indicators of hardware issues. 

When troubleshooting servers, it may be valuable to determine whether the OS officially supports the components installed in the server. The Hardware Compatibility List (HCL), such as Windows Server Catalog provided by Microsoft can help determine system compatibility.

Once you are confident that you're not dealing with a hardware problem, the next layer to consider is the OS. These problems could include misconfigurations or incompatibilities. Windows stores its configurations in the system registry, and Linux stores its settings in configuration files located in the /etc directory.

You may immediately recognize that you are troubleshooting an application problem. These problems could include incompatibilities with the hosting OS, hardware, or poorly written applications. 

Some configurations are not easily categorized as OS or application problems. These problems might include issues with log files, application permissions, or service management.

OS and applications each need to be patched and managed throughout their lifecycles. Over time, bugs may be revealed or new features enabled. Vendors provide patches and other updates to address these concerns. Patch management, especially at the server level, is essential to stability and security.  

Some issues might initially be diagnosed as OS or application problems when they are actually user error. Do not forget to verify that the user interacts correctly with the OS and the applications. Ask the user to show you what they were doing when the problem occurred.

# Common Problems 
Here are references for several common categories of problems and possible causes. 

- Unable to log on: some common causes are user error, clock skew, and server not joined to domain. 

- Unable to access resources or files: some common causes are level permissions, incompatible drivers/modules, Unstable drivers or software, and server not joined to domain.  

- System file corruption: some common causes are incompatible drivers/modules, improperly applied patches, missing or failed patches, missing dependencies, memory leak, buffer overrun, missing updates. 

- End of life: some common causes are incompatibility due to dependencies or version control. 

- Slow performance: some common causes are incompatible or missing drivers/modules, improperly applied or failed patches, memory leaks, buffer overrun, improper CPU affinity/priority 

- Cannot write to system logs: some common causes are inappropriate application-level permissions, architecture, server not joined to domain. 

- Service failures: some common causes are missing dependencies, insecure dependencies, missing updates

- System or application hanging or freezing: some common causes are incompatible drivers/modules, improperly applied patches, downstream failure due to updates. 

- Cannot install OS or applications: the common cause is incompatible architecture 

- Patch update failure: some common causes are improperly applied patches, incompatible architecture, missing dependencies, insecure dependencies.     

# Privilege Escalation 
For this, the majority of the time you should sign on as a non-privileged user and elevate your privileges when necessary. Suppose you have been assigned to create a new user account and configure a profile on a Linux workstation for a new developer. You need to have root admin privileges to create these resources. 

- root: Linux local admin account

- Administrator: Windows local administrative account 

- Domain Administrator: Microsoft Active Directory admin account 

For privilege escalation in Windows OS, on the GUI you can right click on an application and select the "Run As" option to run the program with different privileges. At the Windows CLI, use the "runas" command to execute a command or script as a different user. Example: >runas /user:administrator cmd.exe 

For privilege escalation in Linux, there are two ways to elevate it. First is to change your login credentials, and the other is to exercise rights that were explicitly delegated to the standard account by the root user. 

The "su" command allows you to change your credentials and environment to those of another user without signing out of the current user account. Example: su - devuser 

There are two ways of using su: su root which allows a switch to root user in the original standard user's environment (such as preferences and variables).

Then there is: su - root which switches it to the user in the root user's environment. Observer that there is a space on either side of the dash. 

The second way to change Linux privilege is for the root user to delegate privileges to a user account or group specifically, by editing the /etc/sudoers file. The file permits an administrator to identify one or more specific commands and then identify particular users and groups that may execute them. It is better to delegate only the execution of that one particular script by using the /etc/sudoers file. They can then accomplish that one task as root, but no other. 

To exercise their delegation, the user precedes the command with sudo. They may or may not be challenged for their password, depending on how the admin has configured sudo. Example: sudo useradd testuser

# Services
Services are long-running applications that usually provide the main functionality of the server. For example, services might include web site hosting, email services, file storage, and network printing. 

Services may hang or stall. When this occurs, they often just need to be restarted. Novice admins are tempted to restart the entire server, but if you can diagnose which service is experiencing issues, it is usually better to only restart the service. Doing so acts as a kind of reset for the service. 

Restarting services is particular important in Linux, which holds most service configurations in text files. When the service starts up, it reads the text file for its configuration instructions. If you later edit the text file to change the service's configuration, you must restart the service to force it to reread the configuration file and therefore receive the new configuration changes. 

Starting and stopping services is also a useful part of system configuration. Your server does not necessarily need all of the services that are installed on it. 

For managing Windows services, you can use the services console in Windows to manage services. You can verify the status of the services in this console and change its startup options. 

- Automatic: Service starts when the server boots. 

- Manual: Service starts when it is needed

- Disabled: Service does not start when the server boots. 

For managing Linux services, the current standard for managing services in Linux is the systemd mechanism. You can use the systemctl command to stop, start, restart, enable, and disable services. You can also check the status of a service using systemctl. 

- systemctl restart firewalld

- systemctl status sshd 

Some services depend on other services to work correctly. For example, a Windows Server hosting the AD Domain Controller role (domain controller) runs the AD Domain Service (ADDS).  That service depends on the DNS service (among others). If you restart the DNS service to correct a DNS configuration problem, the ADDS will also restart due to the dependency.  

# Common Categories 
There are many ways to manage workstation and server configurations. The primary goal of configuration management is consistent and straightforward OS management. 

- System Center Configuration Manager (SCCM): Installs an agent on Windows workstations and servers to inventory, identify, and then manage systems. 

- Microsoft Group Policy: Configures Windows workstations and servers with several thousand settings to manage security, software, services, and devices. 

- Puppet: Open-source tool to manage Linux and Windows devices by allowing administrators to declare a desired configuration, which Puppet then causes the systems to match. 

- Chef: Delivers a desired configuration to devices and then sets them to match the configuration.

- Ansible: Defines configurations in playbooks that are delivered to and processed by workstations and servers. 

Note: Configuration management tools are widely used in cloud and on premises environments.

# Configure the Firewall 
Modern OSs, such as Windows Server and various Linux distros use software firewalls to control network traffic flow in and out of the system. These host-based firewalls serve a different purpose than the perimeter firewalls between your internal network and the internet. Host-based firewalls protect just the system where they are installed.

Host-based firewalls use zones to define different configurations. For example, your Windows firewall might be configured differently in the trusted Domain zone than the untrusted public zone. If your Windows computer is on the business network, the domain zone is used. If you are in a coffee shop, then public zone, which has a stricter rule, is used. 

Windows usually configures the firewall automatically when you add a new network service or application. If not, you can access the Windows Firewall console and add the service by using either its name or port number. Adding services to the firewall by port number is particularly common if you are dealing with a network application that was developed internally by the organization. 

The Linux firewall may also be manually configured to permit or deny specific traffic. You can identify that traffic by name or by port number as well.   

# Manage Patches 

 