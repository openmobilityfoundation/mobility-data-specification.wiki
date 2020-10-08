### Web Conference, 2020.10.08 

**Joint Working Group** - **Provider Services**

* Every other week call at 9am PT / 12pm ET / 6pm CET

### Conference Call Info

**Meeting ID:** 627 957 166 - https://zoom.us/j/627957166

**One tap mobile:** +19294362866,,627957166# US

**Dial by phone:** +1 929 436 2866 (US) ([Find your local number](https://zoom.us/u/aeJWJsuC2b))

## **Attendees**
_Add your own name, link, and organization during call_

- [Michael Schnuerle](https://github.com/schnuerle), OMF
- [Jonathan Internicola](https://github.com/Internicola), NYC TLC
- [Neil Goldader](https://github.com/avatarneil), E&A
- [Kegan Maher](https://github.com/thekaveman)
- [Mark Maxham](https://github.com/karcass), E&A
- [Jascha Franklin-Hodge](https://github.com/jfh01), OMF
- [Steve Brining](https://github.com/stevebrining), Blue Systems
- [Alex Demisch](https://github.com/alexdemisch), SFMTA
- [Bill Dirks](https://github.com/billdirks), Ride Report

## **Agenda**

1. [Geography Feature Branch](https://github.com/openmobilityfoundation/mobility-data-specification/tree/feature-geography/geography)
   1. Discussion on General State of the Branch and Changes
   1. How it connects to the rest of the MDS spec
   1. Discuss Thoughts On [Merging To Dev](https://github.com/openmobilityfoundation/mobility-data-specification/pull/582)
1. [Jurisdiction Spec](https://github.com/openmobilityfoundation/mobility-data-specification/issues/491) + [Spec's README](https://github.com/openmobilityfoundation/mobility-data-specification/blob/eafc876242639617c480c457c3f86043888ff148/jurisdiction/README.md)
   1. E&A To Justify The Need 
   1. Discussion
1. [Future Meeting Topics](https://github.com/openmobilityfoundation/governance/wiki/Release-1.1.0#meetings)

## **Minutes**
**Geography Feature Branch**
* Endpoint for Geography API will be /geographies to be consistent with other pluralized endpoint names (e.g., /policies, /trips)
* Discussion on authorization.  If Geography will be public along with Policy and other APIs, then authorization need to be optional.  The authorization method also does not need to be JWT.
* Additional examples would be helpful to illustrate more complex geographies (e.g., multi-polygon)
* So that there isn't a breaking change, it's expected that the /geographies endpoint in the Policy API is identical to the Geography API.  This is to ensure backwards compatibility, but the overall intent is to remove the /policy/geographies endpoint at the next major release.
* Need further clarification that agencies are publishing the geographies.
* Discussion on prev_geographies requirement.  This is helpful to ensure that the relationships of which geographies were applicable at any given time are maintained.  Some clarifying language would be helpful here.


**Jurisdiction Spec**
* Brian provided brief overview, but discussion will be tentatively postponed until 10/29 meeting
