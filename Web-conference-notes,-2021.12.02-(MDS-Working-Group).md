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

### Main Topics

- Policy in MDS 2.0 (Michael)
  - Update on Policy work for 2.0. 
    - Reminder to [put your public or private Policy API links here](https://docs.google.com/document/d/1rgQiIisWT49WItF-NL0zJFgT1xYlUe9UbaZhy2SKW7Q/edit#heading=h.ajd6fl8h8kd). Call out to Bergen/Nivel and Baltimore/Populus for direct MDS links
    - We will discuss connection ideas between Modes and Policy today.
- Continuation of discussion about adding new modes in MDS 2.0 (review before meeting)
  - Draft [Extending MDS to New Modes](https://docs.google.com/document/d/1fcvSozqDq5iozcexVAc9mtMxOflNFhj8a27pcphVS-E/edit#) document
  - [Discussion and Feedback](https://github.com/openmobilityfoundation/mobility-data-specification/discussions/652)
  - [New: Modes Open Issues](https://docs.google.com/document/d/1q6cHyBEsvv8PHJiE0Gv5-XprAogKGMweo2b9dNiaMqs/edit?usp=sharing) document
  - Have a [feature branch](https://github.com/openmobilityfoundation/mobility-data-specification/tree/feature-modes) now and a [Pull Request](https://github.com/openmobilityfoundation/mobility-data-specification/pull/733) where work can start

### Preparatory work

- **Policy ideas based on real-world usage**
  - See [LADOT work](https://github.com/lacuna-tech/mobility-data-specification/tree/add-taxi-mode/policy#rules) to incorporate taxis via a 'modality' option. Updates to [existing Rules](https://github.com/openmobilityfoundation/mobility-data-specification/tree/feature-modes/policy#rules)
    - In Policy API Rules, they add `modality`, `accessibility_options` array, and `service_type` (essentially, if the vehicle is on a trip, is it a luxury, shared, or standard ride - not in spec draft yet)
    - [Modality](https://github.com/lacuna-tech/mobility-data-specification/blob/add-taxi-mode/general-information.md#modalities) has 'micromobility' and taxi' as options. And this note "Given the nature of the differing operational flows, and need for regulators to capture this information, each modality may have different state machines, and different data requirements throughout MDS."
    - [Accessibility Options](https://github.com/lacuna-tech/mobility-data-specification/blob/add-taxi-mode/general-information.md#accessibility-options) has one option 'wheelchair_accessible' and note "currently only used by the Taxi mode, and is not used by micromobility".
    - Includes different state machines per mode. [Micromobility](https://github.com/lacuna-tech/mobility-data-specification/blob/add-taxi-mode/general-information.md#micromobility-vehicle-states--events) and [Taxi](https://github.com/lacuna-tech/mobility-data-specification/blob/add-taxi-mode/general-information.md#taxi-vehicle-states--events).
    - Taxi gets its own [state machine diagram too](https://raw.githubusercontent.com/lacuna-tech/mobility-data-specification/add-taxi-mode/taxi-state-machine-diagram.svg).
    - What about geographies? Any other rule changes needed?

- Previous WG discussions about modes
  - [Web conference, 2021.12.02](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2021.12.02-(MDS-Working-Group)) - Modes in MDS (today)
  - [Web conference, 2021.10.14](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2021.10.14-(MDS-Working-Group)) - New Modes Discussion, part 2
  - [Web conference, 2021.10.07](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2021.10.07-(MDS-Working-Group)) - New Modes Discussion, part 1
  - [Web conference, 2021.07.01](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2021.07.01-(Joint-Working-Group)) - New Modes Discussion
  - [Web conference, 2021.01.28](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2021.01.28-(Joint-Working-Group)) - Modes, Robots

### WGSC Meeting Organizers

- Host: Jascha Franklin-Hodge, Michael Schnuerle
- Facilitator: Sébastien Berthaud, Blue Systems
- Outreach: Michael Schnuerle
- Note taker: TBD

## Action Items and Decisions

...

## Minutes

...



