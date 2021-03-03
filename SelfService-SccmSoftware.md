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


# Primary devices flow (v1.4)
* Hook inputs and tenant variables are validated (if invalid an error is returned)
  * `CollectionId`
  * `UserEmail`
  * SelfService_Software_SCCMServer (used for WMI communication)
  * SelfService_Software_SiteCode (used for WMI communication)
* The collection (matching `CollectionId`) is loaded from SCCM
  * If the collection is not found an error is returned
* If the collection is a user collection
  * The user (matching `UserEmail`) is loaded from SCCM
    * If the user is not found an error is returned
  * The `ResourceID` of the user is added to the list of primary device ids
* If the collection is a device collection
  * The `samAccountName` (matching `UserEmail`) is loaded from AD
  * The UserMachineRelationship (matching `samAccountName`) are loaded from SCCM
    * Only the relationships that are `Active` and of type `PrimaryOwner` are included
  * The `ResourceID` of the relationships are added to the list of primary device ids
* If the list of primary device ids contains any `ResourceID`
  * The FullCollectionMembership (matching `CollectionId` and each `ResourceID`) are loaded from SCCM
    * The `ResourceID` that are present in FullCollectionMembership are added to the list of primary devices already member of the collection
  * The name of the user/device collection (matching each `ResourceID`) is loaded from SCCM
    * If the name of the collection is missing it will be ignored
  * The names are added to the list of primary devices
    * If the `ResourceID` is already member of the collection the name will be maked as disabled in the list (only affected in the zephyr view)
* The list of primary devices are returned