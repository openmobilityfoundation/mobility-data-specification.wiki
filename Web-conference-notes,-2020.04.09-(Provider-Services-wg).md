Web conference notes, 2020.03.26 (Provider Services wg)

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
* [Jascha Franklin-Hodge](https://github.com/jfh01), Open Mobility Foundation
* [Neil Goldader](https://github.com/avatarneil), Ellis & Associates
* [Michael Durling](https://github.com/drtyh2o), Ellis & Associates
* [Mark Maxham](https://github.com/karcass), Ellis & Associates

*add your name at beginning or end of call*

## Agenda

* 0.4.1 Release Candidate check

* Provider/Agency reconciliation update
  * [Spreadsheet](https://docs.google.com/spreadsheets/d/1rs6pGI3LudXIFQfZLkqE5sJ4A6_WfM1439hG4IK6B0Y/edit#)
  * [Notes](https://docs.google.com/document/d/1-KggZnPtdmiDvJJOzb4NWa8v7MfdNK88quWc0y7dzyo/edit#)
  * [State Machine](https://docs.google.com/drawings/d/152tp6X3sntFbUtxMi1U2vMPGvCLurvdS9KbEY3lPucY/edit#)

* What else for 1.0.0?
  * Future Milestone / backlog https://github.com/openmobilityfoundation/mobility-data-specification/milestone/4
  * 1.0.0 Milestone https://github.com/openmobilityfoundation/mobility-data-specification/milestone/9

## Minutes

### Introductions

Rem Dekker from new OMF member Waymo.  Welcome!

### 1.0.0 proposals due 10 April

Although that might be a soft deadline ;)

### 0.4.1 candidate approved by tech council

Heading to board next week for final approval

### 1.0.0 timeframe Agency/Provider reconciliation

Adam Kidder and Mark Maxham are working up a presentation deck, to be given first to the tech council and board at Jascha's request, then to WGs.  Specific dates TBD, early May.

Mark Maxham will draft a PR in parallel to describe the changes.

### 1.0.0 candidate issues

Specific issues identified for inclusion:

#### Docked micromobility + stops

Put forward by Jascha and Neil Goldader

#### Privacy tweaks

Per ancient [#61](https://github.com/openmobilityfoundation/mobility-data-specification/issues/61), consider options for de-identification techniques rather than always sending high-res location data.  Put forward by Emily at Uber.  In light of much thought on topic since #61 was opened, Jascha closed #61 with the intent of replacing it with more current thinking.

#### Add fees to Policy

Put forward by Ride Report, per [#472](https://github.com/openmobilityfoundation/mobility-data-specification/issues/472).

#### Generic version handling 

[#455](https://github.com/openmobilityfoundation/mobility-data-specification/issues/455) Put forward by Kegan.