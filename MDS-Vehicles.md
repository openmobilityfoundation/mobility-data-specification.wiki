A guide for how the real-time MDS [Provider Vehicles](https://github.com/openmobilityfoundation/mobility-data-specification/tree/main/provider#vehicles) status endpoint can be used to help cities manage fleets of devices anywhere in and out of the public right of way.

## Using Vehicles

MDS is a modular 'kit of parts' standard and cities can choose to use the only parts they need. 

A city can choose to use just _Vehicles_ as its only MDS tool.
 
_Vehicles_ is authenticated and secure between the mobility service provider and the city agency, so it contains some more information than GBFS (like static vehicle IDs).

## Field Mapping to GBFS

How the [MDS _Vehicles_ fields](https://github.com/openmobilityfoundation/mobility-data-specification/tree/main/provider#vehicles) map to the [GBFS free bike status](https://github.com/NABSA/gbfs/blob/master/gbfs.md#free_bike_statusjson) fields.

### Real-time Status Differences

Chart of items that are significantly divergent between GBFS and MDS’s real-time status endpoints.

|  | **MDS** - [Provider vehicles](https://github.com/openmobilityfoundation/mobility-data-specification/tree/dev/provider#vehicles) (_v1.0.0_) | **GBFS** - [free_bike_status](https://github.com/NABSA/gbfs/blob/v2.1-RC/gbfs.md#free_bike_statusjson) (_v2.1rc_) |
| ---- | ---- | ---- |
| **Identifier** | Unchanging vehicle ID | Randomized vehicle IDs |
| **Vehicle State** | [5 states](https://github.com/openmobilityfoundation/mobility-data-specification/blob/main/general-information.md#vehicle-states) including removed, on trip, outside jurisdiction, or unknown. | 4 combinations via available and disabled states |
| **Vehicle Event** | [26 events](https://github.com/openmobilityfoundation/mobility-data-specification/blob/main/general-information.md#event-types) including rebalancing, maintenance, off hours, reserved, cancelled trips, comms lost, and low or charged battery | _Not applicable_ |
| **Visibility** | Private: for internal city management and policy enforcement | Public: visible to all |

For a full chart of all fields with more details, and a link to presentation slides, see this supporting [MDS / GBFS Real-time Status Comparison Document](https://docs.google.com/document/d/13hDgRn5wBPi5M5qN8H6-bbWiSkvvenGlViy0Q0h4sFI/edit#).

### Additional Information

There are some information is included with MDS _Vehicles_ that is not available in GBFS Free Bike Status:

- Static vehicle ID
  - Important to track how devices are used around a city and how companies are managing them.
- More vehicle information around non-public operations (company drop off, maintenance, rebalancing, missing, removed)
  - This is important to know about vehicles that are in the public right of way (streets, sidewalks, parks, etc) or outside of it (left jurisdiction, removed from service) and what the provider knows about them. These vehicles are not available to be ridden and hence not visible in a public data feed.
- Battery percent (instead of estimated range)
  - Current percent of battery level on the device.

For general differences between MDS and GBFS, see our [detailed guide](https://github.com/openmobilityfoundation/governance/blob/main/technical/GBFS_and_MDS.md).