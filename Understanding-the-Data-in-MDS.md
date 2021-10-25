# What's in MDS

MDS includes information about the status of vehicles, their location, and where they are going. While MDS does not convey personal information about the users of shared mobility services, data collected about mobility can be sensitive. Therefore, MDS users should treat this data as potentially sensitive and carefully consider and manage risk throughout the lifecycle of any MDS implementation. 
To learn more about best practices for privacy, please see the [MDS Privacy Guide for Cities](https://github.com/openmobilityfoundation/governance/raw/main/documents/OMF-MDS-Privacy-Guide-for-Cities.pdf).

To further assist with the assessment and management of risk, this document contains lists of potentially sensitive data and fields within MDS APIs and endpoints, based on the latest [MDS 1.1.0 release](https://github.com/openmobilityfoundation/mobility-data-specification). 

Because MDS is modular, a public agency could pick from a subset of these endpoints based on their use cases, and not every agency will require every endpoint. Of note in [MDS 1.2.0](https://github.com/openmobilityfoundation/governance/wiki/Release-1.2.0) is a new feature called Policy Requirements which allows agencies, per their use cases, to clearly exclude any fields or data they do not want to receive via MDS.

## Data Not in MDS

This table is a list of common direct and indirect identifiers, and if they are included in MDS in any capacity. Note this list is relevant to cities and governments using MDS, as mobility providers require directly some personally identifiable data for operations.

**Not included in MDS**, but data some providers and organizations may have access to outside of MDS:

* Social Security Number
* Tax ID Number
* Bank Account Information
* Insurance Information
* First or Last Name
* Home Address
* Work Address
* Cell Phone Number
* Email Address
* IP Address, Cookies, RFID tag
* Biometric Data
* Credit Card
* Drivers License Information
* Birthdate
* Sex/Gender Identity
* Race/Ethnicity
* Rider Height
* Rider Weight
* Income Level
* Internet Browsing History
* Mobile Phone GPS
* Trip Total Spending
* Rider Trip History
* Video or Audio
* Unique individual rider identification number (such as a customer ID)

**Included in some MDS data fields**:

_Potentially Sensitive_

* Vehicle or Device ID
* Vehicle Trip Origin/Destination
* Vehicle Trip Route
* Vehicle Parking Photographs

_Not Sensitive_

* Vehicle Trip Duration/Distance
* Vehicle Status/Properties

## Potentially Sensitive MDS Fields

This table shows fields in MDS that could be combined with other external data to potentially reidentify a subset of individuals, broken down by the relevant MDS API and endpoint, and general data category. For each endpoint there are many more fields that do **not** contain potentially sensitive data - these fields are not listed here for simplicity. Note this list is relevant to cities and governments using MDS, as all mobility provider companies require directly identifiable personal data for operations.

Because some MDS data may be considered sensitive under specific circumstances, the OMF provides guidance on how to protect privacy in our [MDS Privacy Guide for Cities](https://github.com/openmobilityfoundation/governance/blob/main/documents/OMF-MDS-Privacy-Guide-for-Cities.pdf).

<table>
  <tr>
   <td><strong>MDS API & Endpoint</strong>
   </td>
   <td><strong>Total Field Count</strong>
   </td>
   <td><strong>Potential Personal Field Names</strong>
   </td>
  </tr>
  <tr>
   <td>Provider Trips
   </td>
   <td>18 fields
   </td>
   <td>device_id, vehicle_id, route, parking_verification_url (optional)
   </td>
  </tr>
  <tr>
   <td>Provider Status Changes
   </td>
   <td>15 fields
   </td>
   <td>device_id, vehicle_id, event_location, trip_id
   </td>
  </tr>
  <tr>
   <td>Provider Reports
   </td>
   <td>7 fields
   </td>
   <td><em>Considered sensitive *</em>
   </td>
  </tr>
  <tr>
   <td>Provider Events
   </td>
   <td>15 fields
   </td>
   <td>device_id, vehicle_id, event_location, trip_id
   </td>
  </tr>
  <tr>
   <td>Provider Stops
   </td>
   <td>21 fields
   </td>
   <td><em>---</em>
   </td>
  </tr>
  <tr>
   <td>Provider Vehicles
   </td>
   <td>12 fields
   </td>
   <td>device_id, vehicle_id, last_event_location, current_location
   </td>
  </tr>
  <tr>
   <td>Agency Vehicles
   </td>
   <td>11 fields
   </td>
   <td>device_id, vehicle_id
   </td>
  </tr>
  <tr>
   <td>Agency Vehicle Register
   </td>
   <td>7 fields
   </td>
   <td>device_id, vehicle_id
   </td>
  </tr>
  <tr>
   <td>Agency Vehicle Update
   </td>
   <td>1 field
   </td>
   <td>vehicle_id
   </td>
  </tr>
  <tr>
   <td>Agency Vehicle Event
   </td>
   <td>6 fields
   </td>
   <td>device_id, vehicle_state, gps.lat, gps.lng
   </td>
  </tr>
  <tr>
   <td>Agency Vehicle Telemetry
   </td>
   <td>13 fields
   </td>
   <td>device_id, gps.lat, gps.lng
   </td>
  </tr>
  <tr>
   <td>Agency Stops
   </td>
   <td>3 fields
   </td>
   <td><em>---</em>
   </td>
  </tr>
  <tr>
   <td>Policy List
   </td>
   <td>27 fields
   </td>
   <td><em>---</em>
   </td>
  </tr>
  <tr>
   <td>Policy Requirements
   </td>
   <td>24 fields
   </td>
   <td><em>---</em>
   </td>
  </tr>
  <tr>
   <td>Geography List
   </td>
   <td>9 fields
   </td>
   <td><em>---</em>
   </td>
  </tr>
  <tr>
   <td>Geography Detail
   </td>
   <td>9 fields
   </td>
   <td><em>---</em>
   </td>
  </tr>
  <tr>
   <td>Jurisdiction List
   </td>
   <td>7 fields
   </td>
   <td><em>---</em>
   </td>
  </tr>
  <tr>
   <td>Jurisdiction Query
   </td>
   <td>7 fields
   </td>
   <td><em>---</em>
   </td>
  </tr>
  <tr>
   <td>Metrics Discovery
   </td>
   <td>7 fields
   </td>
   <td><em>---</em>
   </td>
  </tr>
  <tr>
   <td>Metrics Query
   </td>
   <td>12 fields
   </td>
   <td><em>Considered sensitive *</em>
   </td>
  </tr>
</table>


`*` This feature is currently in a public beta testing phase to gather operator and agency feedback. Depends on the level of aggregation and a case-by-case analysis of whether it is likely that the recipient of the data may extract info relating to single vehicles, e.g. through disaggregation and with external data sources. This endpoint contains only aggregate data counts, and k-anonymity is also used to remove low aggregate counts.