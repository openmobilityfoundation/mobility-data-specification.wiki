### Web Conference

**MDS Working Group** 

* Every other Thursday at 9am PT, 12pm ET, 5/6pm CET

### Conference Call Info

**Zoom Registration Link:** https://us02web.zoom.us/meeting/register/tZAscOmhpjIuHNakPx6CNbACpjUjw1Gsucr4

**One tap mobile:** +19294362866,,84170989462#,,,,*612987# US (New York) - though we encourage Zoom

## **Attendees**

_Note_: Attendees register upon entry into the Zoom meeting. An attendee count will be posted here after the meeting:

26 attendees

## **Agenda**

**Main Topics**

- Kickoff - Michael Schnuerle, OMF (5 mins)
- [Modes Architecture](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Modes-Architecture-WG-Task-Force) Task Force Update - Marie Maxham, Lacuna (10 mins)
    - Refactoring work to be done to bring existing taxi work into passenger services - [see PR](https://github.com/openmobilityfoundation/mobility-data-specification/pull/735)
    - Focus on Passenger Services mode now, loop in Passenger Services Member Network members after taxi draft is incorporated, then other mode Member Networks after that to work on next mode integration
- [Policy Reimagining](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Policy-Reimagining-WG-Task-Force) Task Force - Jean Kao, Populus (40 mins)
   1. Continue to leave your feedback on many open [Policy issues](https://github.com/openmobilityfoundation/mobility-data-specification/issues?q=is%3Aissue+is%3Aopen+label%3APolicy)
   1. [Fees](https://github.com/openmobilityfoundation/mobility-data-specification/issues/747) - how can fees be more robust in MDS?
      - Geography, Policy, Events together with MDS data from providers can lead to compliance
      - Should MDS handle fees more robustly, penalty calcs when there are violations, permit suspension events, etc?
      - Can compliance checks/fees be part of Metrics API (since it is an output of MDS data, calculations, and methodologies)?
      - What is the priority level for this in MDS?
   1. [Trip definition](https://github.com/openmobilityfoundation/mobility-data-specification/issues/748) and how it relates to fees

**WGSC Meeting Organizers**

- Host: Michael Schnuerle, OMF
- Facilitator: Jean Kao, Populus
- Outreach: N/A
- Note taker: Michael Schnuerle, OMF

## Action Items and Decisions

1. [Leave feedback on Passenger Services Modes PR](https://github.com/openmobilityfoundation/mobility-data-specification/pull/735)
1. [Leave ideas on how to define trips in MDS, where this info could go, and how it should be worded](https://github.com/openmobilityfoundation/mobility-data-specification/issues/748)
1. Fee calculations beyond publishing them in Policy may wait till a future release

## Minutes

### Marie presentation on #735
* Leave comments, general or inline

### Jean presentation on #747 about Fees
1. * Concrete choices written down - alternatives defined
1. * Josh - Punitive fees - need to be able to appeal - a deployment violation could be mistaken for a trip end
1. * Emmett - echo sentiment
1. * Peter, Lacuna - where would fees be specified instead of where it is now?
1. * Dc doesn’t have punitive fees bc of how they would be required in our code but I think generally other cities have them.
1. * Jean - definitions and compliance can sit elsewhere 
1. * Compliance engine idea from Marie, fees in policy came in at the start, but maybe needs to be elsewhere
1. * Share links to Compliance engine, some in mds-core
1. * Policy publishes, Provider/Agency says what happens
1. * Transactions - combine policy and data to determine fees/compliance
1. * Does this sit 1) in a new endpoint/API of MDS 2) outside of MDS with compliance 3) inside Metrics since there is some methodology there?
1. * Example of policy auditing API, that is currently left up to software developers. Compliance engine, transaction calculations
1. * Cities find communication of policies valuable, but calculating commonly not consistent. Cities want to be easier, but it’s a rabbit hole.
1. * Josh - back and forth, need to be able to appeal, not have it be automated
1. * Emmett - overturned fees for compliance, bug in MDS miscategorizing events
1. * Steeping enforcement too deeply in the spec blurs the line between ideal world vs reality
1. * Emmett can see value in some calcs, maybe towards a slippery slope, data should be a tool for manual compliance and enforcement
1. * Answer the question ‘how are we doing between formal checkins?’
1. * Marie - measure against events, descriptive compliance. Providers could run Compliance engines to simulate ideas, like can I drop 100 scooters here and what is fee/compliance effect?
1. * Frederic - problems with parking issues, call police to resolve. Caps, if over, discuss fleet size calculations, providers don’t align internal data with MDS, like scooters in warehouse.
1. * Josh - not opposed to building compliance into Policy, but assessing the fees needs more flexibility 
1. * SFTMA - largely agree it’s hard to automatically do this, and appeals process
1. * DC - agree, one of the hardest pieces, companies at different levels, tweaks to how companies apply MDS to their data varies. Not always 
1. * Jean - focus on reviewing policies and simplifying common issues. Best practices on each metric. Not include compliance or enforcement yet.

### Trip fees
1. Which trips count for trip fees?
1. Josh - brought it up before, some city back and forth, trip fees are not as big a deal as caps, good to get broader agreement on.
1. Issues around really short trips? For Spin if there is a billing event, it’s a trip. 
1. Superpedestrian same way. 0 distance or duration is possible.  Cities can determine how to count this
1. MDS language is not clear enough for 0 trips. Could clarify language in the spec. ’Trip with distance or duration of 0 ….’ 
1. Could assume it’s bad or manipulated data if it’s not clear in the spec. Legitimate reasons for this, like equipment failure.
1. Important to make clear the distinction. Very few, but it’s an integrity question and how operator is viewed.
1. Only count trips where someone took a ride, to count as a trip for fee purpose?
1. DC - I don’t think anyone wants to count trips when no one rides
1. What about free low income trips? Billing for these could be no fees in MDS trip_cost
1. Put language out there for how to define trips. Adding trip definition. 
1. More work to do with reconciling this in Agency/Provider TF work.