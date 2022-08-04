### Web Conference

**MDS Working Group** 

* Every other Thursday at 9am PT, 12pm ET, 5/6pm CET

### Conference Call Info

**Zoom Registration Link:** https://us02web.zoom.us/meeting/register/tZAscOmhpjIuHNakPx6CNbACpjUjw1Gsucr4

**One tap mobile:** +19294362866,,84170989462#,,,,*612987# US (New York) - though we encourage Zoom

## **Attendees**

_Note_: Attendees register upon entry into the Zoom meeting. An attendee count will be posted here after the meeting:

X Attendees

## **Agenda**

**Main Topics**

Agency Provider Unification Proposal
- See [Agency and Provider Proposal](https://docs.google.com/document/d/134DrPFjSpapW1auTT2M_BuL2E9tdO1At0yu6VII1cPA/edit#heading=h.p87pym8wz2i) for comments from agencies
  - Review ‘option 5’ which is to align as much as possible between Agency and Provider
  - See linked doc but here is the idea:

<meta charset="utf-8"><div dir="ltr" style="margin-left:0pt;" align="left">

Function | Provider 1.x | Agency 1.x | Provider 2.0 | Agency 2.0 | Notes
-- | -- | -- | -- | -- | --
Devices | GET /vehicles | POST, GET, or PUT /vehicles | GET or POST /devices | POST or PUT /devices | Agency: add bulk option; Provider: Vehicle make/model/etc. info, last event, or both; single or bulk
Events | GET /status_changes | POST /vehicles/{device_id}/event | GET /events | POST /events | Provider: rename, drop device details. Note status_changes is removed in favor of events; Agency: rename, add bulk POST
Trips | GET /trips | n/a | GET /trips | POST /trips | Provider: drop device details, make route_info optional via telemetry
Telemetry | n/a | POST /telemetry | GET /telemetry | POST /telemetry | Add nullable trip_id to each telemetry point
Stops | GET /stops | POST /stops | GET /stops | POST /stops | Unchanged
Reports | GET /reports | n/a | GET /reports | n/a? | Should we add a POST to Agency?

</div>

Based on working meeting with eps from SFMTA, OMF, Blue Systems, E&A, and Populus developed the proposal draft based on a public Working Group call for participants.

**WGSC Meeting Organizers**

- Host: Sebastian Berthaud, Blue Systems (Steve Brining = stand-in host
- Facilitator: Michael Schnuerle, OMF
- Outreach: Michael Schnuerle, OMF
- Note taker: TBD

## Action Items and Decisions

1. Action item 1 
1. Action item 2

## Minutes

* here