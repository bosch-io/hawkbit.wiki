Many users that leverage hawkBit's plug-and-play functionality have the problem that newly integrated devices do nothing until an operator has assigned the first _distribution set_

However, in most cases users expect to a have a zero day update, i.e. the device gets updated to the current version as soon as it is connected for the first time.

Current workaround is to scan the repo through management API on a regular basis or don't use plug-and-play at all.

A _target integration rule_ could be a more elegant way to solve this.

The idea is to define a simple pair of a _target filter_ and a _distribution set_ Basically every target that enters the system is checked against the filter and if that one hits the defined _distribution set_ it is automatically assigned.

The filter/ds combinations should be defined on tenant level and managed through [TenantMetadata](https://github.com/eclipse/hawkbit/blob/master/hawkbit-repository/hawkbit-repository-api/src/main/java/org/eclipse/hawkbit/repository/model/TenantMetaData.java)