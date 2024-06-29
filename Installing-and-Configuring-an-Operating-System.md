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