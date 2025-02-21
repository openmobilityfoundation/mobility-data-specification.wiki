### MDS Working Group 

* **Monthly** on Thursday at 9am PT, 12pm ET, 5/6pm CET - _open to the public_
* **Zoom Registration and Join Link:** https://us02web.zoom.us/meeting/register/tZAscOmhpjIuHNakPx6CNbACpjUjw1Gsucr4
   * _One tap mobile_: +19294362866,,84170989462#,,,,*612987# US (New York) 
* **Signup to the [Mailing List](https://groups.google.com/a/openmobilityfoundation.org/g/wg-mds)** for emails and calendar invites

## **Agenda**

**Fixed Route Services**

SFMTA would like update the Passenger Services Mode for new commuter shuttle fields, and the discussion will be around their proposal for how to make this work in MDS 2.1. See Pull Request #[927](https://github.com/openmobilityfoundation/mobility-data-specification/pull/927).

1. Intro and announcements (10 min)
1. Fixed Route Services #[927](https://github.com/openmobilityfoundation/mobility-data-specification/pull/927) (40 mins)
   1. SFMTA Commuter Shuttle Overview (10 mins) - shuttle program with a focus on the shuttle data gathered
   1. Zoom Poll (10 mins) - interest in regulating/ getting data from commuter shuttles in your jurisdictions
   1. [Pull Request #927](https://github.com/openmobilityfoundation/mobility-data-specification/pull/927) (10 mins) - initial thoughts, planned changes based on comments
   1. Discussion/Comments (10 mins)

Follow-up from our Oct 24, 2024 discussion. [See recording here](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2024.10.24-(MDS-Working-Group)).

**WGSC Meeting Organizers**

- Host: Pierre Bouffort, Blue Systems
- Facilitator: Michael Schnuerle, OMF
- Preparation: Michael Schnuerle, OMF
- Outreach: Michael Schnuerle, OMF
- Note taker: Michael Schnuerle, OMF

## Action Items and Decisions

1. Review and leave comments on newly updated Fixed Route PR #[927](https://github.com/openmobilityfoundation/mobility-data-specification/pull/927)

## Minutes

- 54 Attendees
- [OMF Slides](https://docs.google.com/presentation/d/1w9wD9cBkANN8WBuUsypuaklfiiItORyRzPPJYu8j7YI/edit?usp=sharing)
- [Recording](https://us02web.zoom.us/rec/share/UM77q0s6_gqTytJe2BRhcZHwkjJGxmwGmVFbhMrYYFbKxuJ15LT_UPrlKp_Udtrj._tmxHrlhRcldko7e) - Password `Eg0%6sQ+`

### Notes

Reminded OMF members on difference between issue and pull request with respective procedures for submitting

Comment from Stephen S.: Can use GTFS stop_id in events to link to GTFS stops.txt

Change suggestions:

* Need to add gtfs_api_url documentation somewhere
* Note that gtfs_api_url maybe different depending on the jurisdiction
* Stop_sequence may not be necessary in trips or telemetry (only needs to be in events)

Matt made [updates](https://github.com/openmobilityfoundation/mobility-data-specification/pull/927#issuecomment-2669595888) to the request on Feb 19, after feedback from meeting.