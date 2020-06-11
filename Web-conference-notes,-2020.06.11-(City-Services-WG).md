### Web Conference, 2020.06.11 (City Services WG)

* Every other week call at 9am PT / 12pm ET

### Conference Call Info

https://zoom.us/j/671331832

Meeting ID: 671 331 832

One tap mobile:

- +16699006833,,671331832# US (San Jose)
- +19294362866,,671331832# US (New York)

Dial by your location:

- +1 669 900 6833 US (San Jose)
- +1 929 436 2866 US (New York)

Find your local number: https://zoom.us/u/aeJWJsuC2b

## **Attendees**
_Add your own name, link, and organization during call_

- [Henri Bourdeau](https://github.com/retzoh), Blue Systems
- [Michael Schnuerle](https://github.com/schnuerle/), OMF
- [Neil Goldader](https://github.com/avatarneil), E&A
- [William Henderson](http://github.com/quicklywilliam/), Ride Report
- [Bill Dirks](http://github.com/billdirks/), Ride Report
- [Eric Mai](http://github.com/bigideas/), E&A
- [John Ellis](http://github.com/thecorconian/), E&A
- [Michael Durling](https://github.com/drtyh2o), E&A
- [Jane Huang](https://github.com/janedotx), E&A
- [Sean Holman](https://github.com/whereissean), E&A
- [Thibault Castagne](https://github.com/tybaltspark), Vianova
- Sharada Strasmore, DDOT
- 

## **Agenda**

- **Reconciliation Naming Options** - PR [#506](https://github.com/openmobilityfoundation/mobility-data-specification/pull/506)
  - Consensus reached: on_trip (vs trip) and non_operational (vs unavailable)
  - Final PR in progress
  - **Notes** - agreed it's ready for final review

* **Policy: Adding Rates** - PR [#484](https://github.com/openmobilityfoundation/mobility-data-specification/pull/484)
  * Addressed issue [#472](https://github.com/openmobilityfoundation/mobility-data-specification/issues/472)
  * Propose that it is ready to go for 1.0.0 with minor changes
  * William at Ride Report can be spokesperson
  * Mike McDonald from Portland said it was close to what the city could use
  * **Notes** - [See comments and reply](https://github.com/openmobilityfoundation/mobility-data-specification/pull/484#issuecomment-642818608)

* **Audit API** - PR [#483](https://github.com/openmobilityfoundation/mobility-data-specification/pull/483)
  * [Link to slides](https://docs.google.com/presentation/d/1niNxKNdVXPw9AtdPUEUGfCd35qBI7uq2Bk5FS4m2J3Y/edit?usp=sharing)
  * Is this duplicative of [#326](https://github.com/openmobilityfoundation/mobility-data-specification/issues/326)?
  * Why add it to MDS? This moves away from the core MDS role about Provider-Agency communication.
  * Should it live in a separate repo? (e.g. part of mds-compliance-mobile)
  * **Notes** - [See comments and reply](https://github.com/openmobilityfoundation/mobility-data-specification/pull/483#issuecomment-642862425)

- **Docked** - PR [#430](https://github.com/openmobilityfoundation/mobility-data-specification/pull/430) 
  - Inclusion of [docked micromobility](https://github.com/openmobilityfoundation/mobility-data-specification/issues?q=is%3Aissue+is%3Aopen+docked) stops - w/o history for 1.0 and marked as beta.
  - Issues [#374](https://github.com/openmobilityfoundation/mobility-data-specification/issues/374) [#427](https://github.com/openmobilityfoundation/mobility-data-specification/issues/428) [#438](https://github.com/openmobilityfoundation/mobility-data-specification/issues/438) 
  - Related PRs [#427](https://github.com/openmobilityfoundation/mobility-data-specification/pull/427) [#442](https://github.com/openmobilityfoundation/mobility-data-specification/pull/442) [#441](https://github.com/openmobilityfoundation/mobility-data-specification/pull/441)
  - Open Questions:
    - How much information to return about vehicles at the Stop? A few options proposed so far:
      - Returning a list of Vehicles (with same type of information that would be contained in a `/vehicles` response payload)
      - Returning a list of `vehicle_ids` which contain UUID pointers to vehicle entries you can fetch from the `/vehicles` endpoint. (recommend this to avoid duplication)
    - `lat/lng` vs GeoJSON Feature (lean towards feature to accommodate large areas). Define buffer to account for GPS inaccuracy?
    - Keep the Provider and Agency PRs separate, or consolidate into one with shared data definitions as much as possible? (recommend consolidation)
  * **Notes** - [See comments and reply](https://github.com/openmobilityfoundation/mobility-data-specification/pull/427#issuecomment-642866856)

* **Policy: Address unknowns related to change management** - Issue [#517](https://github.com/openmobilityfoundation/mobility-data-specification/issues/517)
  * Discuss issue, identify next steps to develop a potential proposal
  * Give feedback on issue, likely for 1.1.0
  * **Notes** - [See comments and reply](https://github.com/openmobilityfoundation/mobility-data-specification/issues/517#issuecomment-642868822)

- **Release 1.0.0 timing and feature inclusion**
  - [Draft notes via PR here](https://github.com/openmobilityfoundation/mobility-data-specification/pull/516/files?short_path=5e601b5#diff-5e601b5070ec55264211202a7cf0dacd)
  - Move from June 15 to June 29
  - Proposed for 1.0.0
    - API Reconciliation PR [#506](https://github.com/openmobilityfoundation/mobility-data-specification/pull/506)
    - Docked/Stops but w/o stops history - mark as beta - Active PRs [#427](https://github.com/openmobilityfoundation/mobility-data-specification/pull/427) [#430](https://github.com/openmobilityfoundation/mobility-data-specification/pull/430) [#442](https://github.com/openmobilityfoundation/mobility-data-specification/pull/442) [#441](https://github.com/openmobilityfoundation/mobility-data-specification/pull/441)
    - Policy: Fees PR [#484](https://github.com/openmobilityfoundation/mobility-data-specification/pull/484)
    - Audit API PR [#483](https://github.com/openmobilityfoundation/mobility-data-specification/pull/483)
    - [Minor Updates](https://github.com/openmobilityfoundation/mobility-data-specification/pulls?q=is%3Apr+is%3Aopen+label%3A%22Minor+Update%22): providers.csv, documentation, external links
    - Some other items marked for 1.0.0 currently
  - Proposed for next release (1.1.0) after discussions
    - Metrics/Reports API PRs [#487 #486](https://github.com/openmobilityfoundation/mobility-data-specification/pulls?q=is%3Apr+is%3Aopen+metric+)
    - Jurisdiction [#492](https://github.com/openmobilityfoundation/mobility-data-specification/pull/492)
    - Docked/Stops history
    - Field Exclusion through API spec Issue [#507](https://github.com/openmobilityfoundation/mobility-data-specification/issues/507)

## **Minutes**
Notes and or transcript of the call with presentation, document, GitHub links and calls to action

- See inline **Notes** at the end of each topic for details