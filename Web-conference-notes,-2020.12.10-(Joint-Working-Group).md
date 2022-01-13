### Web Conference, 2020.12.10

**Joint Working Group** - **City Services**

* Every other week call at 9am PT / 12pm ET / 6pm CET

### Conference Call Info

**Meeting ID:** 671 331 832 - https://zoom.us/j/671331832

**One tap mobile:** +19294362866,,671331832# US

**Dial by phone:** +1 929 436 2866 (US) ([Find your local number](https://zoom.us/u/aeJWJsuC2b))

## **Attendees**
_Add your own name, link, and organization during call_

- [Michael Schnuerle](https://github.com/schnuerle/), OMF
- [Henri Bourdeau](https://github.com/retzoh/), BlueSystems
- [Bill Dirks](https://github.com/billdirks/), [Ride Report](https://ridereport.com)
- [Matt Davis](https://github.com/jiffyclub), Populus
- [Kegan Maher](https://github.com/thekaveman)
- [Marie Maxham](https://github.com/marie-x), E&A / LADOT
- [Steve Brining](https://github.com/stevebrining), BlueSystems
- [Jascha Franklin-Hodge](https://github.com/jfh01/), OMF
- [Thibault Castagne](https://github.com/tybaltspark/), Vianova
- 25 attendees

## **Agenda**

1. [1.1.0 Release](https://github.com/openmobilityfoundation/governance/wiki/Release-1.1.0) review for finalization. 
   - See [dev](https://github.com/openmobilityfoundation/mobility-data-specification/tree/dev) branch
   - Open [PRs](https://github.com/openmobilityfoundation/mobility-data-specification/pulls?q=is%3Aopen+is%3Apr+milestone%3A1.1.0)
   - Open [Issues](https://github.com/openmobilityfoundation/mobility-data-specification/issues?q=is%3Aopen+is%3Aissue+milestone%3A1.1.0)
1. Special notes:
   - Data aggregation updates - Metrics, GDEs - both changed and in dev
   - k-values - resolved during approval phase
   - [Provider Reports PR](https://github.com/openmobilityfoundation/mobility-data-specification/pull/606) (Special Groups) 
   - [telemetry `unregistered` error](https://github.com/openmobilityfoundation/mobility-data-specification/pull/565)
   - [Policy necessity](https://github.com/openmobilityfoundation/mobility-data-specification/pull/605) - next release

## **Minutes**

Notes and or transcript of the call with presentation, document, GitHub links and calls to action.

**K-values**
- Need guidance for release. 
- Todd and Joan from E&A can help. 
- OMF Tech Council will review in January.

**Provider Reports**
- Josh - Total user count: add as an option
- Duration/distance - some cities request this
- Should this provider dynamic generation through API, or manual/reports static CSV file creation?
- Noted that some MDS endpoints were dynamic and now they server up static files. 
- We know there is utility of APIs in MDS, no need to prove this. 
- Maybe a section for flat files option while in beta.
- Need to hear from cities and recruit a city to commit to implement - SFTMA and DC
- Concern cities won't access this? For easy API access with no infrastructure needs, could use Postman and OMF provide guidance? 
- Spin: standardizing the format is what's most important to reduce duplication of efforts
- Maybe Providers could choose the format? 
- Spin ok with flat files and simple solution for now.
- Need to ask SFMTA, DC on what they consume during beta period. 

**Unregistered**
- Resolve in PR for release with Spin’s help for Release

**Optional rules**
- Need legal considerations
- Need cities in the discussion, especially in Europe
- Is there liability for cities by publishing Policy API and implying that everything listed is required by law?
- Discuss more for next release
