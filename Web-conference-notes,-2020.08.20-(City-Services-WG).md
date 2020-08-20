### Web Conference, 2020.08.20 (City Services WG)

* Every other week call at 11am PT / 2pm ET

### Conference Call Info

https://zoom.us/j/671331832

Meeting ID: **671 331 832**

One tap mobile:

- +19294362866,,671331832# US

Dial by phone:

- +1 929 436 2866 (US) 

[Find your local number](https://zoom.us/u/aeJWJsuC2b)

## **Attendees**
_Add your own name, link, and organization during call_

- [Henri Bourdeau](https://github.com/retzoh), Blue Systems
- [Michael Schnuerle](https://github.com/schnuerle/), OMF
- [Bill Dirks](https://github.com/billdirks/), Ride Report
- [Joseph Yawn](https://github.com/jyawn), Atlanta Regional Commission
- [Mark Maxham](https://github.com/karcass/), E&A / LADOT
- [Brooke McKim](https://github.com/brookemckim), Stae
- [Thibault Castagne](https://github.com/tybaltspark), Vianova
- [Neil Goldader](https://github.com/avatarneil/), E&A
- Sean Holman
- Andrea Arjona, San Jose DOT
- Brian Ng, E&A
- Dheeraj Putlur, Populus
- James Delgado, Blue Systems
- Jean Kao, Populus
- Joe Girton, Stae
- Joseph Al-hajeri, Austin, TX
- Sanjiv Nanda, SANDAG
- Sharada Strasmore, DDOT
- Sherie Tan, San Jose DOT

## **Agenda**

See minutes from [Provider WG meeting](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2020.08.13-(Provider-Services-WG)#minutes) last week.

1. Working Group Steering Committee [member introduction](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/MDS-City-Services-Working-Group)
   - [Henri Bourdeau](https://github.com/retzoh), BlueSystems (chair)
   - Andrea Arjona, City of San Jose
   - [Mark Maxham](https://github.com/karcass), E&A
   - Sanjiv Nanda, SANDAG
   - Joseph Yawn, Atlanta Regional Commission
1. Looking to 1.1.0
   - Metrics/Reports, Geography, Stops updates, Policy driven events, `/trips` in Agency
   - Currently in the formal proposal time according to [release process](https://github.com/openmobilityfoundation/governance/blob/main/technical/ReleaseGuidelines.md#schedule)
   - [Release Plan](https://github.com/openmobilityfoundation/governance/wiki/Release-1.1.0)
1. Call for release ideas/proposals for your city/company in [Github now](https://github.com/openmobilityfoundation/mobility-data-specification/issues).  

## **Minutes**
Notes and or transcript of the call with presentation, document, GitHub links and calls to action.

- Michael introduced new WGSC and they give quick hellos.
- See links to these items on the new [1.1.0 Release Plan](https://github.com/openmobilityfoundation/governance/wiki/Release-1.1.0#features) page.
   - Metrics - needs feedback from people. Tries to align to SAE's MDC and uses just data within MDS feeds.  
   - Removed Jurisdiction from the 1.1 release since it is less of a priority than the other items
   - Geography API - used to reference geographies by ID across the MDS spec. Won't be a breaking change. ID can be optional, still defined in existing parts of spec. Max to create a PR to pull it out of Policy.
   - Recommended Rule Option #[557](https://github.com/openmobilityfoundation/mobility-data-specification/issues/557) - for Policy. Something to nudge consumer behaviour and provider without repercussions or enforcement required.  An 'incentive' or 'recommended' or 'preferred' rule. Example is preferred device drop off locations.  Could be handled with 'info' rule type now but not in an ideal way. Many ways to solve for this, needs discussion on issue.
   - Discussion about adding /trips endpoint to Agency, minus some fields already in Agency. See #[550](https://github.com/openmobilityfoundation/mobility-data-specification/issues/550)
- Talked about the release process, where we are, the Release Plan page.
- **ACTION**: Now is the time for everyone to get their feedback, ideas, and proposals into Github for consideration and discussion.