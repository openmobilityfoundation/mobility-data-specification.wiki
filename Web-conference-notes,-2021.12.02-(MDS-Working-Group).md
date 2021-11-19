### Web Conference

**MDS Working Group** 

* Every other Thursday at 9am PT / 12pm ET / 6pm CET

### Conference Call Info

**Zoom Registration Link:** https://us02web.zoom.us/meeting/register/tZAscOmhpjIuHNakPx6CNbACpjUjw1Gsucr4

**One tap mobile:** +19294362866,,84170989462#,,,,*612987# US (New York) - though we encourage Zoom

## **Attendees**

_Note_: Attendees register upon entry into the Zoom meeting. An attendee count will be posted here after the meeting:

X Attendees

## **Agenda**

**Main Topics**

- Policy in MDS 2.0 (Michael)
  - Update on Policy work by WGSC
- Continuation of discussion about adding new modes in MDS 2.0 (review before meeting)
  - Draft [Extending MDS to New Modes](https://docs.google.com/document/d/1fcvSozqDq5iozcexVAc9mtMxOflNFhj8a27pcphVS-E/edit#) document
  - [Discussion and Feedback](https://github.com/openmobilityfoundation/mobility-data-specification/discussions/652)
  - [New: Modes Open Issues](https://docs.google.com/document/d/1q6cHyBEsvv8PHJiE0Gv5-XprAogKGMweo2b9dNiaMqs/edit?usp=sharing) document

**Preparatory work**

- Previous WG discussions about modes
  - [Web conference, 2021.10.14](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2021.10.14-(MDS-Working-Group)) - New Modes Discussion, part 2
  - [Web conference, 2021.10.07](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2021.10.07-(MDS-Working-Group)) - New Modes Discussion, part 1
  - [Web conference, 2021.07.01](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2021.07.01-(Joint-Working-Group)) - New Modes Discussion
  - [Web conference, 2021.01.28](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2021.01.28-(Joint-Working-Group)) - Modes, Robots

**WGSC Meeting Organizers**

- Host: Jascha Franklin-Hodge, Michael Schnuerle
- Facilitator: Sébastien Berthaud, Blue Systems
- Outreach: Michael Schnuerle
- Note taker: TBD

## Action Items and Decisions



- Journey and Trip ID setups looks good for the first pass and we'll see if there are situations where it doesn't work as we get into release work.
- May have common trip attributes names across modes (like 'passengers') and _could_ set default values (like '0' for micromobility). But for the most part each mode will have its own trip attributes defined.
- For rideshare, we need operator expertise to know if passengers are tracked for all trips (even 'solo' ones where you bring a friend).
- Can we provide some guidance on what a trip is? Eg is it a transaction (trip, ride, customer delivery) or is it a payload or vehicle state? Likely transaction unless defined otherwise, and the rest is handled in attributes, with journey connection, and in state machine.
- Leave feedback/comments on open [Discussions](https://github.com/openmobilityfoundation/mobility-data-specification/discussions?discussions_q=label%3AModes)

## Minutes

...



