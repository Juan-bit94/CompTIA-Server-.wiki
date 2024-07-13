# Introduction 
Removing servers from the network must be accomplished in a deliberate way. Sysadmins must ensure the server is no longer supporting services in use, whether those services have been migrated to another physical server, a virtual server, the cloud, or retirement. This lesson covers the decommissioning process. 

# Objectives
 
- Removal procedures, including documentation 

- Media destruction 

- Recycling 

# Decommission servers 
Decommissioning processes are more involved than one might anticipate. The processes are not complex, but they play an important tole in making sure threat the business's inventory is properly accounted for.  

Removal plans are often governed by change management and integrated into the standard policies and procedures for the organization. While servers are the focus of this decommissioning lesson, cable remediation and component recycling are also covered. 

# Decommissioning Policies 
Most organizations have server decommissioning policies. The decommissioning project is likely to be categorized under change management. These policies cover service management, non-utilization, documentation updates, media retention and destruction, and recycling. 

There are several steps for decommissioning a server. These steps vary by organization and the regulations that govern the organization. However there are some general tasks to be aware of. 

The owners of the services hosted on the server must be notified. The services themselves may be retired, moved to a different server, or migrated to the cloud. The allocation of the services must be verified before the original server can be removed from the network. 

Once the services are removed or migrated, place the server in an offline state. The change management program typically defines a time during which the server and its data are preserved but inaccessible to clients. This trial period ensures that there were no unexpected clients or services that still rely on the retiring server. 

Note: It is possible to migrate the physical server you are decommissioning to a VM. The VM files (including data) can be easily archived and brought back online if necessary. 

Don't forget the importance of notifying users regarding the status of the service. Finally, a designated end-of-service data is defined. At this point, the server is removed entirely and assumed to no longer be necessary. Resources are removed from it (such as technical support personnel). 

Document the decommissioning process itself. Again, it's likely that your change management process accounts for and provides the decommissioning documentation. The organization's overall documentation must also be updated. For example, amend the IT service catalog to acknowledge that the server is no longer available. Management software, such as AD, SCCM, and centralized log file services, also needs to be updated. 

