## Overview

The real-time MDS [Provider Vehicles](https://github.com/openmobilityfoundation/mobility-data-specification/tree/main/provider#vehicles) status endpoint can be used to help cities manage fleets of devices anywhere in and out of the public right of way. For cities that have been using GBFS to track vehicles for reporting and compliance purposes, _Vehicles_ offers an easy-to-use alternative that delivers several crucial benefits over GBFS when used in the governmental context. MDS is **not** intended as an alternative to GBFS in end-user facing applications. Read our OMF blog post entitled [A Kit of Parts: How to Use MDS Vehicles](https://www.openmobilityfoundation.org/a-kit-of-parts-how-to-use-mds-vehicles/) for an additional sharable summary.


## Using _Vehicles_

MDS is a modular 'kit of parts' standard and cities can choose to use the only parts they need. **A city that is only interested in getting current status of deployed vehicles can choose to use just _Vehicles_ without using the other components of MDS.** A city does not need to collect trip data or event data if they do not need this information.
 
_Vehicles_ is authenticated and secure between the mobility service provider and the city agency, so it contains some more information than GBFS. It uses static vehicle IDs, which allows an individual vehicle's deployment to be observed over time. It also provides additional data not present in GBFS.

## Comparing MDS _Vehicles_ to GBFS _free bike status_

Both MDS [_Provider Vehicles_](https://github.com/openmobilityfoundation/mobility-data-specification/tree/dev/provider#vehicles) and GBFS [_free bike status_](https://github.com/NABSA/gbfs/blob/master/gbfs.md#free_bike_statusjson) offer real-time information about vehicles deployed on public streets. The chart below shows key differences between the MDS _Vehicles_ endpoint and GBFS _free bike status_. 

|  | **GBFS** <br />[free_bike_status](https://github.com/MobilityData/gbfs/blob/v2.3/gbfs.md#free_bike_statusjson) (_v2.3_) [vehicle_status](https://github.com/MobilityData/gbfs/blob/v3.0/gbfs.md#vehicle_statusjson) (_v3.0_) | **MDS** <br /> [Provider vehicles](https://github.com/openmobilityfoundation/mobility-data-specification/tree/1.2.0/provider#vehicles) (_v1.2.0_) | **MDS** <br /> [Provider vehicles](https://github.com/openmobilityfoundation/mobility-data-specification/tree/2.0.1/provider#vehicles) (_v2.0.0_) |
| ---- | ----- | ---- | ---- |
| **Identifier** | Randomized vehicle IDs  | Unchanging vehicle ID | Unchanging vehicle ID  |
| **Vehicle State** | 3 states: available, reserved, disabled  | [7 states](https://github.com/openmobilityfoundation/mobility-data-specification/blob/1.2.0/general-information.md#vehicle-states) including removed, on trip, outside jurisdiction, or unknown. | [9 states](https://github.com/openmobilityfoundation/mobility-data-specification/blob/2.0.1/modes/vehicle_states.md) including removed, on trip, outside jurisdiction, or unknown.  |
| **Vehicle Event** | _Not applicable_ | [26 event types](https://github.com/openmobilityfoundation/mobility-data-specification/blob/1.2.0/general-information.md#event-types) including rebalancing, maintenance, off hours, reserved, cancelled trips, comms lost, and low or charged battery |  [47 event types](https://github.com/openmobilityfoundation/mobility-data-specification/blob/2.0.1/modes/event_types.md) including rebalancing, maintenance, off hours, reserved, cancelled trips, comms lost, and low or charged battery |
| **Visibility** | Public: visible to all | Private: for internal city management and policy enforcement | Private: for internal city management and policy enforcement |


For a full chart of all fields with more details, and a link to presentation slides, see this supporting [MDS / GBFS Real-time Status Comparison Document](https://docs.google.com/document/d/13hDgRn5wBPi5M5qN8H6-bbWiSkvvenGlViy0Q0h4sFI/edit#).

### Additional Information

There is some information is included with MDS _Vehicles_ that is **not** available in GBFS _Free Bike Status_:

- Static vehicle ID
  - Important to track how devices are used around a city and how companies are managing them.
- More vehicle information around non-public operations (company drop off, maintenance, rebalancing, missing, removed)
  - This is important to know about vehicles that are in the public right of way (streets, sidewalks, parks, etc) or outside of it (left jurisdiction, removed from service) and what the provider knows about them. These vehicles are not available to be ridden and hence not visible in a public data feed.
- Battery percent (instead of estimated range)
  - Current percent of battery level on the device.

For general differences between MDS and GBFS, see our [detailed guide](https://github.com/openmobilityfoundation/governance/blob/main/technical/GBFS_and_MDS.md).