The script engine is used to integrate your on-premise systems to your cloud portal, this is done by running powershell scripts in your environment and sending the results back to the cloud portal.

Before you can install and run script engines in your environment you need an Azure Relay and Hybrid Connection that will be used for the engine communication.

The Script Engine uses multiple levels of encryption to ensure that no bad actor gets access to your environment. 
* The Azure Relay uses token based access
* The Script Engine payload uses TripleDES encryption


# Requirements
* Windows
* .NET Framework 4.6
* Azure Relay Hybrid Connection


# Setup Azure Relay
Login to your Azure portal and create a new Azure Relay.

* Search for Relay and click create
* Enter the name for the relay, this will be refered to as namespace.

[[/assets/scriptengine-new-relay.JPG]]


# Setup Hybrid Connection in Azure Relay
Your Azure Relay needs atleast one Hybrid Connection to enable script engine communication.

* Navigate to your Azure Relay
* Click Hybrid Connections to view available channels
* Click `+ Hybrid Connection` to create a new channel if needed

[[/assets/scriptengine-new-channel.JPG]]


# View Azure Relay access keys
For the script engine to connect to your Azure Relay an access key is needed, either the primary or secondary key can be used.

* Navigate to your Azure Relay
* Click Shared access policies
* Click RootManageSharedAccessKey
* Use either Primary or Secondary key


# Install script engine
The script engine is installed via a msi package that can be downloaded in your [cloud portal](https://ateazephyr.com/secure/admin/scriptengine)

When selecting account settings you can either use the Local System account or a specific one, note that specific accounts needs elevated `Log on as a service` permissions to run as a windows service.

[[/assets/scriptengine-install-account.JPG]]

Next up is the Azure Relay settings, here we specify the values that we used when creating the Azure Relay and the Hybrid Connection.

|Setting|Description|
|-|-|
|Namespace|Name of the relay|
|Channel|Name of the hybrid connection|
|Access key|Primary or secondary key of the RootManageSharedAccessKey shared access policy|
|Encryption key|Feel free to enter anything you want here, must match value in clould portal variables.|

[[/assets/scriptengine-install-relay.JPG]]


> As of writing the msi package has not been code signed and may give of an warning when installing the package.


# Configure Zephyr Cloud Portal variables
Last thing that needs to be done is to ensure that the same values that where used when installing the script engine is used in the [cloud portal variables](https://ateazephyr.com/secure/admin/settings/variables)

[[/assets/scriptengine-variables.JPG]]