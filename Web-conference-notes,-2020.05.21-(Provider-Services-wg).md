Web conference notes, 2020.05.21 (Provider Services wg)

* biweekly call at 11am PST / 2pm EST
* Join Zoom Meeting https://zoom.us/j/627957166

Meeting ID: 627 957 166

One tap mobile:
* +16699006833,,627957166# US (San Jose)
* +19294362866,,627957166# US (New York)

Dial by your location:
* +1 669 900 6833 US (San Jose)
* +1 929 436 2866 US (New York)

Find your local number: https://zoom.us/u/aeJWJsuC2b 

## Attendees

* [Kegan Maher](https://github.com/thekaveman), City of Santa Monica
* Sharada Strasmore, DDOT
* [Bill Dirks](https://github.com/billdirks), Ride Report 
* [Michael Durling](https://github.com/drtyh2o), E&A 
* [Jascha Franklin-Hodge](https://github.com/jfh01), Open Mobility Foundation 
* [Dirk de Kok](https://github.com/dirkdk), Spin
* [Neil Goldader](https://github.com/avatarneil), E&A
* [Michael Schnuerle](https://github.com/schnuerle), OMF
* [Mark Maxham](https://github.com/karcass), E&A
* [Matt Davis](https://github.com/jiffyclub), Populus

*add your name at beginning or end of call*

## Agenda

### Provider Services Working Group Updates

* [Current Charter](https://docs.google.com/document/d/1CyY-gonOoaRIOrT4nhWM36pdBa7nghlLAikQXuHqQmc/edit?usp=sharing)
  * OMF will be creating Steering Committee mentioned in part 7
  * OMF writing up roles and descriptions/responsibilities

### Discussion

* Release of 0.4.1 and impact, and scope and timing of 1.0.0.
* Agency/Provider API Reconciliation - Mark Maxham - PR ready Monday, [Webinar May 27](https://calendar.google.com/event?action=TEMPLATE&tmeid=M3V2NW9iOGp1M2Zwc2hpM2UxODh2a2FlbHMgb3Blbm1vYmlsaXR5Zm91bmRhdGlvbi5vcmdfZzZnc2FjY2p2aWpubWxoaWdmcGowMW5ncDBAZw&tmsrc=openmobilityfoundation.org_g6gsaccjvijnmlhigfpj01ngp0%40group.calendar.google.com)
  * [Spreadsheet](https://docs.google.com/spreadsheets/d/1rs6pGI3LudXIFQfZLkqE5sJ4A6_WfM1439hG4IK6B0Y/edit#)
  * [Notes](https://docs.google.com/document/d/1-KggZnPtdmiDvJJOzb4NWa8v7MfdNK88quWc0y7dzyo/edit#)
  * [State Machine](https://docs.google.com/drawings/d/152tp6X3sntFbUtxMi1U2vMPGvCLurvdS9KbEY3lPucY/edit#)
* Clarify meaning of "elsewhere"
  * https://github.com/openmobilityfoundation/mobility-data-specification/issues/471
* Policy-Driven Trip Events
  * https://github.com/openmobilityfoundation/mobility-data-specification/issues/480

## Minutes

- Michael and Jascha will write up roles & responsibilities for WG steering committees and submit to board
- Kegan leaving Santa Monica and stepping down as chair
- Michael S will be interim chair
- 0.4.1 was released on Friday with board approval
- Reviewed timeline for 1.0.  Big components are docks and reconciliation.
- Webinar for reconciliation Wed 27 May
- Dock discussion doesn’t feel sufficiently baked/resolved to Kegan
- Jascha had follow-up with the GBFS people to increase spec alignment, working on a draft of a position-paper outlining a high-level approach that allows for both sharing of ideas but also recognizes differences in requirements, release cycles, and governing bodies.
- Metrics API is also candidate for 1.0 because it may be something that Providers implement as well, although it was originally framed as a City Services interface.  Maybe mark beta?
- Other City Services APIs are proposed for 1.0, including Jurisdiction and Audit.  If you’re interested, please attend the CS WG.  Comments and feedback will help prioritize.
- Discussed Jurisdiction spec in the context of describing “elsewhere” 
- Proposal to make telemetry optional, replaced with geography_id.  Puts some additional compute burden on the providers, but has some nice privacy-protection.  Can still ask for telemetry after a reasonable time-delay if that’s how the cities want to write their SLA. Probably will tag this “beta” while we test it out.
