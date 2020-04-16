Web conference notes, 2020.04.16 : City Services WG

* biweekly call at 9am PST / 12pm EST
* Join Zoom Meeting https://zoom.us/j/671331832

Meeting ID: 671 331 832

One tap mobile:

* +16699006833,,671331832# US (San Jose)
* +19294362866,,671331832# US (New York)

Dial by your location:

* +1 669 900 6833 US (San Jose)
* +1 929 436 2866 US (New York)

Find your local number: https://zoom.us/u/aeJWJsuC2b

## Attendees

*add your name at beginning or end of call*

* [Jascha Franklin-Hodge](https://github.com/jfh01/), Open Mobility Foundation
* [Henri Bourdeau](https://github.com/retzoh), BlueSystems
* [Mike McDonald](https://github.com/mike-mcdonald), Portland Bureau of Transportation
* [Mark Maxham](https://github.com/karcass), Ellis and Associates
* [Brian Ng](https://github.com/brianngca), Ellis and Associates
* [Michael Durling](https://github.com/drtyh2o), Ellis and Associates

## Agenda and Minutes

* 0.4.1 release candidate review
  * Reviewed by tech council, leading to the following modifications:
    * https://github.com/openmobilityfoundation/mobility-data-specification/pull/478
    * https://github.com/openmobilityfoundation/mobility-data-specification/pull/479
  * Next step is review by the board, scheduled this week.
* MDS maturity survey results
  * The results are ready and to be sent shortly. Please, bring up any subjects you would like to discuss about the results during the next city-services call, on April 30.
* Provider/Agency reconciliation progress
  * Adam Kidder and Mark Maxham are working up a presentation deck, to be given first to the tech council and board at Jascha's request, then to WGs. Specific dates TBD, early May.
  * Mark Maxham will draft a PR in parallel to describe the changes.
  * [Notes](https://docs.google.com/document/d/1-KggZnPtdmiDvJJOzb4NWa8v7MfdNK88quWc0y7dzyo/edit#)
  * [Spreadsheet](https://docs.google.com/spreadsheets/d/1rs6pGI3LudXIFQfZLkqE5sJ4A6_WfM1439hG4IK6B0Y/edit#)
  * [State Machine](https://docs.google.com/drawings/d/152tp6X3sntFbUtxMi1U2vMPGvCLurvdS9KbEY3lPucY/edit#)
* Issues and PRs to be discussed for the 1.0.0 version:
  * Please take a look at the issues and PRs from the 1.0.0 and "Future" milestone for subjects you would like to see move forward in the next version of MDS. Add a comment to notify your interest, or bring them up in the WG meetings.
  * 1.0.0 milestone https://github.com/openmobilityfoundation/mobility-data-specification/milestone/9
  * Future milestone : https://github.com/openmobilityfoundation/mobility-data-specification/milestone/4
* New issues and PR
  * https://github.com/openmobilityfoundation/mobility-data-specification/issues/472 - adding fees to policy
    * Additional PR from William Henderson expected about units.
    * Ask Andrew Scherkus about the intentions behind #434 to identify synergies => William Henderson
  * https://github.com/openmobilityfoundation/mobility-data-specification/issues/480 - Policy-Driven Trip Events
    * Goal: establish a way to allow policies, compliance or real-time actions from city, without having to send exact trip route details.
    * Subjects discussed: see comment in issue https://github.com/openmobilityfoundation/mobility-data-specification/issues/480#issuecomment-614779788
* Old issues and PR candidates for 1.0.0
  * https://github.com/openmobilityfoundation/mobility-data-specification/issues/432 - Policy - consistency for timestamp specifications
    * PR to be done => Mark Maxham
  * https://github.com/openmobilityfoundation/mobility-data-specification/issues/433 - Policy - clarify UUID specification
    * PR to be done => Mark Maxham
  * https://github.com/openmobilityfoundation/mobility-data-specification/issues/434 - Policy - specify default for 
optional rule_id
    * Ask Andrew Scherkus about the intentions behind this PR => William Henderson
  * https://github.com/openmobilityfoundation/mobility-data-specification/issues/474 - Policy - clarify "municipality boundaries"
    * "Jurisdiction API" issue to be created and linked to this issue => Mark Maxham
  * https://github.com/openmobilityfoundation/mobility-data-specification/issues/389 - Policy - JSON schemas
    * PR to be done => Mark Maxham
  