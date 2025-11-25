### MDS Working Group 

* **Monthly** on Thursday at 9am PT, 12pm ET, 5/6pm CET - _open to the public_
* **Zoom Registration and Join Link:** https://us02web.zoom.us/meeting/register/tZAscOmhpjIuHNakPx6CNbACpjUjw1Gsucr4
   * _One tap mobile_: +19294362866,,84170989462#,,,,*612987# US (New York) 
* **Signup to the [Mailing List](https://groups.google.com/a/openmobilityfoundation.org/g/wg-mds)** for emails and calendar invites

## **Agenda**

<img src="https://i.imgur.com/bw2O9t8.png" width="200" align="right" alt="MDS Modes - Delivery Robots" border="0">

**Delivery Details**

Building on our last public [working group meeting](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2025.10.23-(MDS-Working-Group))

_Agenda_ 
1. Intro and announcements (10 min)
1. MDS Delivery Overview (10 mins)
1. Delivery Details (30 mins)
   1. Review [Discussion area](https://github.com/openmobilityfoundation/mobility-data-specification/issues/957)
   1. Review [Pull Request](https://github.com/openmobilityfoundation/mobility-data-specification/pull/959) of suggested changes
   1. Review Action Item updates from [last meeting](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2025.10.23-(MDS-Working-Group)#action-items-and-decisions)

**WGSC Meeting Organizers**

- Host: Pierre Bouffort, Blue Systems
- Facilitator: Michael Schnuerle, OMF
- Preparation: Michael Schnuerle, OMF
- Outreach: Michael Schnuerle, OMF
- Note taker: Michael Schnuerle, OMF

## Action Items and Decisions

1. Review [Pull Request](https://github.com/openmobilityfoundation/mobility-data-specification/pull/959) of suggested changes and leave comments now
1. Merge changes to the MDS 2.1 development branch by early December
1. Boston to review proposal to see if it meets their needs now

## Minutes

- 49 Attendees
- [OMF Slides](https://docs.google.com/presentation/d/1jDm1sNaBubi-U9RNZRWOqIRKazapuz_fiO5px4pok7c/edit?usp=sharing)
- [Recording](https://us02web.zoom.us/rec/share/8jOyhtjGfbt1JXTQHmloo2F8Vx3zB1xIZlV7-UYp0ffqdCRoUY75nRStypJ05BH9.9THacieAXRy0p6RE?startTime=1763658313000)
Passcode: `$Ski=w8o`

## Notes

**MDS Overview**

- New MDS Overview diagram to showcase modes and programs better ([slide](https://docs.google.com/presentation/d/1jDm1sNaBubi-U9RNZRWOqIRKazapuz_fiO5px4pok7c/edit?slide=id.g3a577d4673b_0_21#slide=id.g3a577d4673b_0_21))

**Delivery Recap**

- Boston kicked off the idea with a new ordinance which includes delivery vehicle data
- Additional data opportunities, like illegal operations (will be covered as parts of unexpected incidents, a la DC DDOT) - not in ordinance, so not immediate need, bur valuable for others
- Boston idea for stop type of 'restaurant' or 'commercial' to then provide lat/lon details, but may not solve for it anyway

**Delivery Action Items Review**

- New view/naming/branding/icons of all the modes for MDS, as part of this work ([slide](https://docs.google.com/presentation/d/1jDm1sNaBubi-U9RNZRWOqIRKazapuz_fiO5px4pok7c/edit?slide=id.g3a577d4673b_0_129#slide=id.g3a577d4673b_0_129))
- INRIX question, are incidents being used yet? No will be in MDS 2.1 in Q1 2026, DC may use it before then. ([meeting recap](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2025.07.10-(MDS-Working-Group)))
- Review of the new shift, route, journey, trip, order combination examples added to spec using [Mermaid code](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).

_Diagrams_

- Journeys are flexible, can be adapted to tie trips together in a way that makes sense for the city program and vendors. 
- Overlapping orders can be tracked separately (optional) from first order, start of delivery, to stop at location, to hand off to customer, in an array
- Route ID allows breakdown of journeys, not tied to a worker or shift
- Similarities to SFMTA transit services. Many of these concepts could apply to transit. Route_id in Passenger?
- Diagrams will be updated in other modes using Mermaid and better examples

_Caps_

- MDS Policy does support caps on one operator for any defined geography
- Not possible across all operators, specify for each provider
- Would need a new MDS endpoint under Policy maybe, something like a /status or /information endpoint, that can broadcast collective information about the state of the city, like how many vehicles of which types are in which geographies. The city would get this data from each operators via MDS, then process and broadcast this out for everyone, and then could include total caps for an area that everyone would have to adjust to. A global cap would need an 'orchestrator' (ie, city). Example of max counts of robots in any crosswalk.

_Location details_

- How to fuzz start and not the end, with connected trips overlapping.
- Could use order pickup_address field as the start, stat area could be used on both sides of trip
- Pickup in middle of journey, would get pickup address details, but not details of drop offs
- Could add lat/lon order start fields?
- Delivery companies concerned about how orders are grouped. Conflict between what operator wants vs what ordinance requires.
- MDS Metrics is only for public agencies to use, after processing data retrieved from operators, and may not meet ordinance needs 
- Instead could use Policy Requirements to require or remove data as needed for your program
- Just getting order restaurant address but not start/end details may work well here.
- Massachusetts public records laws are strong, so how to keep the data secure, like data intermediary vendor. 

**Action Items from comments**

- Are Incidents enough to track "unsafe and illegal operations by delivery drivers - i.e. speeding, illegal turn, double-parking, etc." - may need more incident types, like CDS [Enforcements and Violations](https://github.com/openmobilityfoundation/curb-data-specification/blob/release-1.1.0/data-types.md#enforcement)
   - Added [Enforcement](https://github.com/openmobilityfoundation/mobility-data-specification/blob/feature-delivery/data-types.md#enforcement) and Violation as an option as part of Incidents. See this [commit](https://github.com/openmobilityfoundation/mobility-data-specification/pull/959/commits/2be8286916fd5e3bbb2b5a3ae93a5d4eae3f7887)
- Clarify that shifts are made up of journeys, journeys made up of trips. Trips could have multiple orders, orders could have multiple packages. 
   - Done, see [commit](https://github.com/openmobilityfoundation/mobility-data-specification/pull/959/commits/11d039380cb180762db39ff10a97b116e41d6424)
   - Shift_id allows chaining of journeys. Is this the right name (some term bigger than a journey for freight solution), or is there another additional field needed? Done, with same commit, added route_id. 
- Might need an array of package/orders details (delivery type, order_id, costs). 
   - Done, see [commit](https://github.com/openmobilityfoundation/mobility-data-specification/pull/959/commits/5488df3d63d29029bba29fda28e8ec20d974b15d)
- Digital policy - how does MDS Policy support density? Eg cap on number of vehicles in an area. New policy type needed?
   - MDS Policy already supports this with [Rules and rule types](https://github.com/openmobilityfoundation/mobility-data-specification/tree/feature-delivery/policy#rules). You can specify a max count of vehicles in any state (eg. on trip or stopped) for any defined geography. 
- Statistical areas - Change to array from string? Is there only one area per event?
   - Yes this was meant to be an array. Clarified with this [commit](https://github.com/openmobilityfoundation/mobility-data-specification/pull/959/commits/5bd3e59a95b34de394a9481fc9fba43b8fdb1fae).
- If you want a statistical area for an end, but lat/lon for a start, how do you account for privacy? What change in spec could support this?
   - The only solution may be to not know the start location, and use statistical area instead. Ordinance issue?  Use lat/lon but round to 2 decimal places (about 1.1km)?


## Chat

* 00:06:28	Yariel Diaz - Serve Robotics:	Hi folks, Yariel Diaz with Serve Robotics
* 00:06:32	Chay Mosqueda:	Chay Mosqueda, Transportation Planner with the Wastach Front Regional Council in UT.
* 00:06:36	Lauren Wilson:	Reacted to "Hi folks, Yariel Dia…" with ❤️
* 00:06:36	Jerad Weiner (San Francisco Public Works, CA, USA):	Hello Everyone, Jerad Weiner, Asset Management Program Manager with San Francisco Public Works.  San Francisco, California, USA.
* 00:06:42	Rachel Castignoli (Austin):	Reacted to "Hi folks, Yariel Dia..." with ❤️
* 00:06:47	Rachel Castignoli (Austin):	Rachel Castignoli - City of Austin - doing autonomous vehicle work!
* 00:06:56	Jerad Weiner (San Francisco Public Works, CA, USA):	Reacted to "Hi folks, Yariel Dia..." with ❤️
* 00:07:02	Jerad Weiner (San Francisco Public Works, CA, USA):	Reacted to "Chay Mosqueda, Trans..." with 👍
* 00:07:05	Jerad Weiner (San Francisco Public Works, CA, USA):	Reacted to "Rachel Castignoli - ..." with 👍
* 00:07:14	Lauren Wilson:	Lauren Wilson at Zoox! 👋
* 00:07:15	Aylene McCallum (OMF):	Hello everyone!  My name is Aylene McCallum, Director of Partnerships & Development at the OMF.  I can be your main point person for learning how to engage with the OMF, either as an existing member or prospective member!  I always welcome emails from the community to learn how to get more involved: aylene@openmobilityfoundation.org
* 00:07:25	Lauren Wilson:	Reacted to "Rachel Castignoli - …" with 👋
* 00:07:27	Aylene McCallum (OMF):	Reacted to "Rachel Castignoli - ..." with 👋
* 00:07:31	Jerad Weiner (San Francisco Public Works, CA, USA):	Reacted to "Lauren Wilson at Zoo..." with 👍
* 00:07:33	Jerad Weiner (San Francisco Public Works, CA, USA):	Reacted to "Hello everyone!  My ..." with 👍
* 00:07:34	Aylene McCallum (OMF):	Reacted to "Lauren Wilson at Zoo..." with 👋🏻
* 00:07:42	Aylene McCallum (OMF):	Reacted to "Chay Mosqueda, Trans..." with 👋🏻
* 00:07:43	Alia Verloes (Blue Systems):	Reacted to Hello everyone!  My ... with "👍"
* 00:07:45	Aylene McCallum (OMF):	Reacted to "Hello Everyone, Jera..." with 👋🏻
* 00:07:59	Lawrence Fan (CurbIQ - Arcadis):	Hi everyone, Lawrence Fan with CurbIQ, an Arcadis product. First time at one of these meetings, but our product head Jacob Malleau was at Comotion and other meetings!
* 00:08:07	Jerad Weiner (San Francisco Public Works, CA, USA):	Reacted to "Hi everyone, Lawrenc..." with 👍
* 00:08:15	Aylene McCallum (OMF):	Reacted to "Hi everyone, Lawrenc..." with 👋🏻
* 00:09:05	Bern Grush:	Thank you for this work.  My reason for participating is the issue of digital twin needed for cloud orchestration of robotic vehicle use of the curb. A company called Pudocity is deploying ISO DTS 25614 as an orchestrator. I think MDS/CDS should be used. A demonstration of this system is being prepared for a trial in the UK.
* 00:09:38	Adrian Nunez (Zoox):	Hi Everyone - Adrian Nuñez with Zoox!
* 00:12:52	Jerad Weiner (San Francisco Public Works, CA, USA):	Reacted to "Hi Everyone - Adrian..." with 👍
* 00:13:00	Jerad Weiner (San Francisco Public Works, CA, USA):	Reacted to "Thank you for this w..." with 👍
* 00:13:33	Jaime Ventura:	Hey all, Jaime Ventura here, from Portugal.
* I’ve been working for the city of Porto until around 2020, where much into MDS. 
* Im trying to get back to the cities ecosystem, and so im looking forward to hear what’s new in MDS since then.
* 00:14:57	Michael Schnuerle (OMF):	Agenda https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2025.11.20-(MDS-Working-Group)
* 00:15:09	Michael Schnuerle (OMF):	Boston discussion https://github.com/openmobilityfoundation/mobility-data-specification/issues/957
* 00:15:13	Jerad Weiner (San Francisco Public Works, CA, USA):	Reacted to "Hey all, Jaime Ventu..." with 👍
* 00:15:44	Michael Schnuerle (OMF):	MDS changes: https://github.com/openmobilityfoundation/mobility-data-specification/pull/959
* 00:16:37	Andrew Glass Hastings (OMF):	Hi all - thanks for joining this discussion! If you haven’t already please change your name in Zoom to add your city/company/org next to your name so the community knows who’s on the call. You can change your name by scrolling over your picture and clicking the 3 dots then Rename. Thanks all!
* 00:17:08	Jerad Weiner (San Francisco Public Works, CA, USA):	Reacted to "Hi all - thanks for ..." with 👍
* 00:17:49	Alex Demisch (SFMTA):	Love the proposed new icons - a small but important touch!
* 00:23:07	Bern Grush:	What about robots on sidewalk and crosswalk that are not for delivery, such as security and other service robots in the same public, shared spaces?
* 00:26:34	Jeff Lambart (Boston):	This looks great from my perspective - I feel like that would give us a practical way to define and collect this information in the future if needed
* 00:26:47	Sam Brenner:	Reacted to "This looks great fro..." with ➕
* 00:28:16	Michael Schnuerle (OMF):	Incidents meeting : https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2025.07.10-(MDS-Working-Group)
* 00:42:00	Bern Grush:	Can you tell us the name of the mermaid(?) tool once again?  This is very useful.
* 00:46:42	Bern Grush:	that will not work without an orchestrator!
* 00:47:28	Bern Grush:	ISO 4448 constraints PMR caps as a multi-agent number!
* 00:48:10	Bern Grush:	individual caps are not workable!
* 00:48:45	Michael Schnuerle (OMF):	Mermaid https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams
* 00:49:35	Bern Grush:	Thanks.  GANTT is what I needed!
* 00:52:36	Bern Grush:	Thank you, Michael.  I need to leave early.  Lets have a one-on-one in December.
* 00:54:41	Sean Bouffiou, King County, WA:	2 decimal points is .69 miles.
* 01:00:21	Michael Schwartz, INRIX:	The orders approach would reveal grouping by businesses, but if the dropoff is fuzzed enough, then it still doesn’t reveal detailed order bundling
