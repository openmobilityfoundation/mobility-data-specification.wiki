### MDS Working Group 

* **Monthly** on Thursday at 9am PT, 12pm ET, 5/6pm CET - _open to the public_
* **Zoom Registration and Join Link:** https://us02web.zoom.us/meeting/register/tZAscOmhpjIuHNakPx6CNbACpjUjw1Gsucr4
   * _One tap mobile_: +19294362866,,84170989462#,,,,*612987# US (New York) 
* **Signup to the [Mailing List](https://groups.google.com/a/openmobilityfoundation.org/g/wg-mds)** for emails and calendar invites

## **Agenda**

**Vehicle Lifecycle and MDS 2.1 Updates**

Review and discuss recently completed changes for the MDS 2.1 release.

_Agenda_ 
1. Intro and announcements (10 min)
1. MDS 2.1 Updates (45 mins)
   1. Vehicle Lifecycle #[899](https://github.com/openmobilityfoundation/mobility-data-specification/issues/899) - SFMTA
   1. Vehicle software/hardware properties #[705](https://github.com/openmobilityfoundation/mobility-data-specification/issues/705) - Vianova
   1. Bulk vehicles requests #[924](https://github.com/openmobilityfoundation/mobility-data-specification/issues/924) - Populus
   1. Event descriptions & passenger pickup/drop off in trips #[758](https://github.com/openmobilityfoundation/mobility-data-specification/issues/758) - Netherlands, Populus
   1. Car share attribute updates #[870](https://github.com/openmobilityfoundation/mobility-data-specification/issues/870) - Bergen Norway, Nivel
   1. Miscellaneous updates PR#[965](https://github.com/openmobilityfoundation/mobility-data-specification/pull/965) - OMF, Blue Systems

See all ‘Working Group’ tagged [issues](https://github.com/openmobilityfoundation/mobility-data-specification/issues?q=state%3Aopen%20milestone%3A2.1.0%20label%3A%22Working%20Group%22).

**WGSC Meeting Organizers**

- Host: Michael Schnuerle, OMF
- Facilitator: Michael Schnuerle, OMF
- Preparation: Michael Schnuerle, OMF
- Outreach: Michael Schnuerle, OMF
- Note taker: Michael Schnuerle, OMF

## Action Items and Decisions

1. ...

## Minutes

- 51 Attendees
- [OMF Slides](https://docs.google.com/presentation/d/1GwhwFLF1UF64T0sFAGH5_nQsKQc5R4uFc6aOy4RRP3w/edit?usp=sharing)
- [Recording](https://us02web.zoom.us/rec/share/cOWyWQapnedB3OzMB3c_tJW0vf6G82kGOgMERe6u7QvODsAsN1JwbWzyxtrvSnPm.frihXsJbkibqtynH) Passcode: `^p+z1Fi4`

## Notes

...

## Chat

* 00:04:34	Raphael Dumas:	Raphael Dumas (he/him) City of Toronto
* 00:04:57	Vignesh Ram (Serve Robotics):	Hi all! Vignesh Ram with Serve Robotics
* 00:05:02	Michael Schnuerle (OMF):	Agenda https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2026.01.15-(MDS-Working-Group)
* 00:05:33	Kelly Jones | Serve Robotics:	Kelly Jones here! Also with Serve Robotics (she/her)
* 00:05:37	Bern Grush:	Happy New Year from Bern Grush, Urban Robotics Foundation, and Pudocity, Inc. (robotaxi orchestration), Toronto.
* 00:05:42	Michele Lee - Servve Robotics:	Hi 👋 I am here with Serve Robotics too!
* 00:05:59	Kelly Jones | Serve Robotics:	Reacted to "Hi 👋 I am here with..." with 🤖
* 00:06:30	Peter Appleton:	Peter Appleton from Urban Shield crash detection.
* 00:06:50	Yariel Diaz - Serve Robotics:	Yariel Diaz - Serve Robotics
* 00:06:58	Andrew Glass Hastings (OMF):	HUGE thanks to members for helping make this work possible!
* 00:07:04	OMF Zoom:	https://calendar.google.com/calendar/u/0/embed?src=openmobilityfoundation.org_g6gsaccjvijnmlhigfpj01ngp0@group.calendar.google.com&ctz=America/Los_Angeles
* 00:07:26	OMF Zoom:	I literally JUST updated the website! You can access it from our Home Page under Participate
* 00:07:51	Halina Do-Linh (LADOT):	Love this!
* 00:08:09	Andrew Glass Hastings (OMF):	Reacted to "I literally JUST upd..." with 👏
* 00:09:02	Aylene McCallum:	Reacted to "Love this!" with ❤️
* 00:10:06	Michael Schnuerle (OMF):	Release plan https://github.com/openmobilityfoundation/governance/wiki/Release-2.1.0
* 00:14:28	Aylene McCallum, Open Mobility Foundation:	I like the fair warning Michael
* 00:18:08	michelle lee:	what is conditionally required?
* 00:20:05	Andrew Sedor (City of Calgary):	Is there anyway to see if a vehicle has been knocked over?
* 00:23:00	Peter Appleton:	Replying to "Is there anyway to s..."

* Yes we have sensors that our company has developed that detects this and sends a message and location to the owners
* 00:23:51	Andrew Sedor (City of Calgary):	Reacted to "Yes we have sensor..." with 👍
* 00:23:57	remi kuti:	Reacted to "Yes we have sensors …" with 👍
* 00:29:04	Andrew Glass Hastings (OMF):	Hi all - thanks for joining this first MDS WG of 2026. If you haven’t already please change your name in Zoom to include your org, agency or company name so the community knows who’s on the call. Scroll over your name and click the 3 dots and choose rename. Thanks all!
* 00:29:35	Michael Schnuerle (OMF):	Looking for feedback on this: https://github.com/openmobilityfoundation/mobility-data-specification/issues/705
* 00:33:01	Michael Schnuerle (OMF):	Link to bulk vehicle request proposal https://github.com/openmobilityfoundation/mobility-data-specification/tree/feature-2-1-release-cleanup/provider#vehicles---post
* 00:45:00	Steph Piperno, Denver Regional Council of Governments:	What about bike rack?
* 00:45:15	Steph Piperno, Denver Regional Council of Governments:	Oh I see it is there!
* 00:47:31	Raphael Dumas:	sorry, it took me a bit to digest the trip events PR and I have some forming thoughts
* 00:50:07	Michael Schnuerle (OMF):	Latest version of MDS development. https://github.com/openmobilityfoundation/mobility-data-specification/tree/feature-2-1-release-cleanup
* 00:55:23	Bern Grush:	Waiting should be distinguished.
* 00:56:24	Bern Grush:	waiting for passenger vs waiting for next fare.
* 00:57:20	remi kuti:	Thank you
