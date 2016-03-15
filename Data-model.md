# Data Model Overview

The SP update server data model is a has enough flexibility to define complex software structures, e.g. operating system, runtimes, apps, different kind of artifacts on one side and simplicity compared to the capabilities of a full blown configuration management.

It does define a hierarchy of software that starts with a distribution, which can have (sub-)modules and these may have multiple artifacts on one side. However, it does not consider any kind of dependency definitions between modules or artifacts. As a result dependency checks if necessary have to be done outside SP, i.e. on the device itself or before the entity creation in SP by the origin.

## Provisioning Target Definition

A **Provisioning Target** is a neutral definition that may be an actual real device (e.g. CCU, embedded sensor) or a virtual device (e.g. vehicle, smart home).

The definition in SP depends on the transactional behavior that is necessary on the device side. A vehicle might be updated device by device or as a whole.

## Software Structure Definition

The structure defines the model of the supported software by the provisioning target

* **Distribution Set Type**: defines a package structure that is supported by certain devices
* Consists of **Software Module Types** both for
	* **Firmware** - device can have only one module of that type (e.g. the operating system)
	* **Software** - device can have multiple modules of that type (e.g. APPs)


## Software Content Definition
* **Distribution Set**: can be deployed to a provisioning target
* **Software Module**: is a sub element of the distribution
	* e.g. OS, application, firmware X, firmware Y
* **Artifact**: binaries for a software module. Note: the decision which artifacts have to be downloaded are done on the device side.
	* e.g. Full Package, Signatures, binary deltas

# Entity Relationships

The public defined entities and their relation which are reflected by the Management API.

![Entity Relationships](http://sp.apps.bosch-iot-cloud.com/documentation/images/developerguide/concepts/EntityDataModel.png)


# Deleting and Archiving SoftwareModules  

When an user delete a _SoftwareModule_, the update server cannot simply remove all the corresponding data. Because when the SoftwareModule is already assigned to a _DistributionSet_ or was assigned to a target in the past, the SP update server has to make sure that remains a clean and full software history for every target. The history contains all information (eg. name, version) of the software, which was assigned to a specific target. Obviously storing the binary data of the artifacts is not necessary for the history purpose.

The delete process which is performed, when there are historical connections to targets is called **SoftDelete**. This process marks the _Softwaremodule_ as deleted and removes the artifact, but it won't delete the meta data, which describes the SoftwareModule and the associated Artifacts. SoftwareModules, which are marked as delete won't be visible for the user, when he is requesting all SoftwareModules.

Just in case there are no connections to DistributionSets and targets the server will perform a **HardDelete**. This process deletes all stored data, including all meta information.
