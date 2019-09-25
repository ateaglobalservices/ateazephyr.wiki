> Early draft

In the SelfService module it's possible for users to request installation of software via SCCM.  
It's also possible to add additional information to software that the SCCM do not support such as images.  
SCCM software needs to be activated before they show up in the SelfService Software view.  
ServiceBus Relay will be used to run powershell scripts in the customers environment to work with the SCCM.  

# Configuration
* SelfService module activated on tenant
* ScriptEngine installed
* Tenant variables configured
  * SelfService_Software_SiteCode (Collections)
  * SelfService_Software_SCCMServer (Collections)
  * SelfService_Software_SCCMOu (Active Directory security groups)
  * SelfService_Software_SCCMApplicationPrefix (Active Directory security groups)
  * Endpoint
  * AccessKey
* Activate software to be requestable

# Activate software to be requestable
* Navigate to SelfService
* Select Software metadata (Admin role required)
* Filter on Collection or Active Directory group
* Select software to activate
* Enable the active switch
* Submit the form

# Requesting installation of SCCM software
* Navigate to SelfService
* Select Software
* Select SCCM tab
* Select software to be installed
* Choose primary device for **Collections** or **Deployment target** for Active Directory security Groups to be used during installation
* Submit the form

# Adding metadata to SCCM software
* Navigate to SelfService
* Select Software metadata (Admin role required)
* Select software to activate
* Add/change the metadata to be used for the software
* Submit the form

**Available metadata**
* Active
* Name
* Price
* Category
* Manager approval
* Specific approver
* UninstallCollectionId (hidden by default as it's not supported in standard stateflows)
* Description
* Logo
* Deployment Type (only for Active Directory security groups)