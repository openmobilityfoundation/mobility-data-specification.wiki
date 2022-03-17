### Web Conference

**MDS Working Group** 

* Every other Thursday at 9am PT, 12pm ET, 5/6pm CET

### Conference Call Info

**Zoom Registration Link:** https://us02web.zoom.us/meeting/register/tZAscOmhpjIuHNakPx6CNbACpjUjw1Gsucr4

**One tap mobile:** +19294362866,,84170989462#,,,,*612987# US (New York) - though we encourage Zoom

## **Attendees**

_Note_: Attendees register upon entry into the Zoom meeting. An attendee count will be posted here after the meeting:

27 attendees

## **Agenda**

**Main Topics**

- Kickoff - Michael Schnuerle, OMF
- [Modes Architecture](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Modes-Architecture-WG-Task-Force) Task Force Update - Marie Maxham, Lacuna
    - Review latest pull request details and technical solution for implementing modes in general in MDS, splitting out micromobility into its own mode, and allowing space for other new modes to be added.
        - [Pull Request](https://github.com/openmobilityfoundation/mobility-data-specification/pull/733) - leave comments
        - [Browsable spec changes](https://github.com/openmobilityfoundation/mobility-data-specification/tree/feature-modes#modes)
    - Refactoring work to be done to bring existing taxi work into passenger services - [see PR](https://github.com/openmobilityfoundation/mobility-data-specification/pull/735)
- [Policy Reimagining](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Policy-Reimagining-WG-Task-Force) Task Force - Jean Kao, Populus
   1. [Policy In Practice FAQ](https://github.com/openmobilityfoundation/mobility-data-specification/commit/f99c06f8da26e5aaac37fff5d7354a7e6586df25) - [commit for comments/feedback](https://github.com/openmobilityfoundation/mobility-data-specification/commit/f99c06f8da26e5aaac37fff5d7354a7e6586df25) - [wiki page](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Policy-in-Practice) - Marie Maxham, Lacuna 
      - note this is now moved to [governance repo](https://github.com/openmobilityfoundation/governance/pull/11/files)
   1. [Prioritization of Policies](https://github.com/openmobilityfoundation/mobility-data-specification/issues/752) 
   1. [vehicle "heartbeat"](https://github.com/openmobilityfoundation/mobility-data-specification/issues/750) - part of Unification work?
   1. [Standardize lookback period](https://github.com/openmobilityfoundation/mobility-data-specification/issues/749)
   1. [Trip definition](https://github.com/openmobilityfoundation/mobility-data-specification/issues/748)
- [Unification Task Force](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Unification-WG-Task-Force) - Marie Maxham
   - [Defining Possibile Options](https://docs.google.com/document/d/19st5iquPKZ81aKDxiXZVFZUcEdruV8Hi1RWXsyn73NM/edit#) - please request access

**WGSC Meeting Organizers**

- Host: Michael Schnuerle, OMF
- Facilitator: Jean Kao, Populus
- Outreach: N/A
- Note taker: Sanjiv Nanda, SANGAG 🌟 

## Action Items and Decisions

1. ...

## Minutes

...

**Relevant Chat log:**

* Sharada Strasmore to Everyone (12:34 PM)
* Is there a way to confirm that all companies have received a policy? That’s the reason I send an email asking for confirmation
* Me to Everyone (12:34 PM)
* FYI: the FAQ commit content likely won’t be a PR, since it’s going into the wiki not the MDS spec, but the commit allows comments and feedback before the more final version is pulled back into the wiki page.
* Sharada Strasmore to Everyone (12:34 PM)
* ESP. In emergency situations
* Me to Everyone (12:36 PM)
* Good question Sharada, there is not way built into MDS that sends some kind of confirmation that they got the updated Policy activity. So external communication is needed.
* Matt Davis (Populus, he/him) to Everyone (12:36 PM)
* I’d prefer this not be in the wiki in order to facilitate this kind of discussion. I don’t think Github wiki’s have many facilities for comments.
* William Henderson (Ride Report, he/him) to Everyone (12:37 PM)
* +1
* [editor’s note: we may move it to the OMF governance repo]
* [talking about heartbeat]
* William Henderson (Ride Report, he/him) to Everyone (12:44 PM)
* It is contained in Agency, just not Provider
* Me to Everyone (12:45 PM)
* Provider does have last_event_time, but it’s meant for when an event changes.
* Neil Goldader (E&A) to Everyone (12:51 PM)
* It feels like this is trying to solve a data quality issue where events are not being sent accurately.
* Matt Davis (Populus, he/him) to Everyone (12:53 PM)
* No, for us this is more about wanting to be able to differentiate vehicles that are sitting idle from vehicles that have left the PROW without an event.
* William Henderson (Ride Report, he/him) to Everyone (1:00 PM)
* Not in Vehicles endpoint plz
* William Henderson (Ride Report, he/him) to Everyone (1:00 PM)
* Policy is designed around status, seems really problematic to have policy-impacted data outside of status
* Matt Davis (Populus, he/him) to Everyone (1:01 PM)
* Def needed in status changes, not sure about /vehicles
* William Henderson (Ride Report, he/him) to Everyone (1:01 PM)
* To clarify, I’m fine with it going in vehicles as long as it is not *just* there