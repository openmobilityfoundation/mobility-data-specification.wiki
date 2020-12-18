A guide for how the MDS [Provider Vehicles](https://github.com/openmobilityfoundation/mobility-data-specification/tree/main/provider#vehicles) endpoint can be used to help cities manage fleets of devices.

## Using Vehicles

MDS is a modular 'kit of parts' standard and cities can use the only parts they need. 

A city can choose to use just _Vehicles_ as its only MDS tool.
 
_Vehicles_ is authenticated and secure between the provider and the agency.

## Field Mapping to GBFS

How the [MDS vehicles fields](https://github.com/openmobilityfoundation/mobility-data-specification/tree/main/provider#vehicles) map to the [GBFS free bike status](https://github.com/NABSA/gbfs/blob/master/gbfs.md#free_bike_statusjson) fields.

## Real-time Status Differences

Chart of items that are significantly divergent between GBFS and MDS’s real-time status endpoints.

|  | **GBFS** - [free_bike_status](https://github.com/NABSA/gbfs/blob/v2.1-RC/gbfs.md#free_bike_statusjson) v2.1rc | **MDS** - [Provider vehicles](https://github.com/openmobilityfoundation/mobility-data-specification/tree/dev/provider#vehicles) v1.0.0 |
| ---- | ---- | ---- |
| **Identifier** | Randomized ID | Unchanging ID |
| **Status** | 4 possible types | 12 types/reasons including user/company drop-offs, maintenance, rebalancing. |
| **Visibility** | Public: visible to all | Private: for internal city management and policy enforcement |

For a full chart of all fields with more details, and a link to presentation slides, see this supporting [MDS / GBFS Real-time Status Comparison Document](https://docs.google.com/document/d/13hDgRn5wBPi5M5qN8H6-bbWiSkvvenGlViy0Q0h4sFI/edit#).

### Additional Information

There are some fields that are included with Vehicles that are not in Free Bike Status:

- Static vehicle ID
- More vehicle information around non-public operations (company drop off, maintenance, rebalance.)
- Battery percent (instead of estimated range)