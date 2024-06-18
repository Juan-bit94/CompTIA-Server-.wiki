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

