### Web Conference, 2020.10.15

**Joint Working Group** - **City Services**

* Every other week call at 9am PT / 12pm ET / 6pm CET

### Conference Call Info

**Meeting ID:** 671 331 832 - https://zoom.us/j/671331832

**One tap mobile:** +19294362866,,671331832# US

**Dial by phone:** +1 929 436 2866 (US) ([Find your local number](https://zoom.us/u/aeJWJsuC2b))

## **Attendees**
_Add your own name, link, and organization during call_

- [Henri Bourdeau](https://github.com/retzoh), Blue Systems
- [Michael Schnuerle](https://github.com/schnuerle/), OMF
- [Dirk de Kok](https://github.com/dirkdk/), Spin
- [Bill Dirks](https://github.com/billdirks/), Ride Report
- [Josh Johnson](https://github.com/joshuaandrewjohnson1), Spin
- [Alex Demisch](https://github.com/alexdemisch), SFMTA
- [Jonathan Internicola](https://github.com/Internicola), NYC TLC
- [Neil Goldader](https://github.com/avatarneil), E&A
- [Joanathan McIntosh](https://github.com/joanathan), E&A
- [Joseph Yawn](https://github.com/jyawn), ARC
- 25 attendees

## **Agenda**

- **Metrics API**
   - Issues: #[485](https://github.com/openmobilityfoundation/mobility-data-specification/issues/485) main
   - PRs: #[487](https://github.com/openmobilityfoundation/mobility-data-specification/pull/487) definitions, #[486](https://github.com/openmobilityfoundation/mobility-data-specification/pull/486) spec
- **Special Groups** Aggregate Metrics #[569](https://github.com/openmobilityfoundation/mobility-data-specification/issues/569)

## **Minutes**

Notes and or transcript of the call with presentation, document, GitHub links and calls to action.

**Metrics**

- See [previous presentation](https://docs.google.com/presentation/d/1rVwGSYb4d8myGSN9VJrDl1AOGtmdbqvAbXL8-a5VA-o/) on this
- Authorization should be the same as Agency, eg JWT.
- Scenarios:
  - Cities can serve API to expose aggregated report data to trusted parties: eg, departments with their city, researchers.
  - Cities can serve API to provide data back to Providers to ensure alignment on counts for billing, enforcement, policy alignment.
  - Providers can serve API to cities. Bird asked for this previously. Note this would not be a replacement for /trips. (In addition, Special Groups can be used for this.)
- Need to add the above clarifications to the proposal, including who hosts the file in which scenario.
- Add not saying this does not replace the requirement for disaggregated data, but it may solve some of the same use cases.
- Cities can opt into the Metrics endpoint from Providers
- Need to talk this conversation to other OMF committees. Will present to Privacy Committee at meeting next Wednesday. Will discuss at WGSC Checkpoint next Friday.

**Special Groups**

- See [previous doc](https://docs.google.com/document/d/1qZvmJzoWrnOVZeaubqxOLNVYKzueWQEaU3C7H3kQ1dw/) about this
- From Spin: providers are already sending this data and more to cities in spreadsheets, in different formats and methods and report formats
- This data will not be added to the raw trips endpoint
- Will be incorporated as part of the core metrics
- We should call out in the spec that application of this data should be tied to specific use cases.
- K-anonymity values should be across all of Metrics to limit reidentification risks. 
- OMF will establish a minimum in the spec. Maybe different values with different metrics? Spacial/temporal difference of a city can affect values
- Spin, E&A, and OMF can work on proposed values.
- No field will be in the spec to pass in a k-value, but maybe the k-value can be returned in the payload so consumers know what it is for that request
- Low income only for this release. Adaptive vehicles, students, unbanked, subscribers, access methods, etc are other possible future groups, but may have so few trips as to not appear in most requests due to k-value limits.
- Spin + San Francisco can come up with a example use cases for adaptive vehicles in the future, showing how and why that's measured and how the data could be used.  Could be part of webinar or blog post with more details.

**Geography**

- Draft has been [merged to dev](https://github.com/openmobilityfoundation/mobility-data-specification/tree/dev/geography) for community review, comments, changes.

**Provider Meeting**

- Will have a [new Zoom link](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/MDS-Provider-Services-Working-Group#provider-services-wg), the same one as this meeting.