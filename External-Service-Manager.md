# Introduction
Every component of the services running in the device is represented by a class called `ExternalServiceManager`. These components are divided into two types:
1. `AbstractExternalFileManagementService`
2. `AbstractExternalService`

Every service is responsible for managing the matching component. That means, upgrading, updating, check if upgrade is required, etc..

Every `ExternalServiceManager` should have the following methods:
- `isUpgradeReuired`: Checks if an upgrade is required for the matching component. Upgrade now is required for all components now by checking the following:
> - The repository responded with a valid file for the service (valid file has name, version and UUID).
> - The repository responded with a file that is not in the broken versions list.
> - The upgrade is not already running or already is done.
- `upgrade`: This method is responsible for upgrading the service. Upgrading a service is done with the following:
> 1. Check if upgrade is required, if not stop the upgrade.
> 2. If an upgrade is already running, and an upgrade is required, this means that the new upgrade is different from the already running upgrade. Here we need to cancel the old running upgrade (cancel the running download).
> 3. Set the update status of the service to `DOWNLOADING`.
> 4. Download the new service file (normal file or `JAR`) and save it to the appropriate folder.
> 5. Update the service version metadata. The new file should be saved in the `update` object of the metadata.
- `update`: This method is responsible for updating the service. Updating a service means moving the file to the directory where it should be launched from. Update is done by the following steps:
> 1. Check if the service is running. If it is running, prepare the service to update and stop the update as it can not be updated.