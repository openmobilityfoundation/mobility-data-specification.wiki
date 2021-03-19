### Web Conference, 2021.03.18

**Joint Working Group** - **City Services**

* Every other week call at 9am PT / 12pm ET / 6pm CET

### Conference Call Info
![#red](https://placeholder.pics/svg/15x15/651010-651010/bb2222/red) **NOTE NEW ZOOM MEETING ID/LINK/PHONE!** (as of Jan 1, 2021) 

**Meeting ID:** 841 7098 9462 - Passcode 612987  
https://us02web.zoom.us/j/84170989462?pwd=WTRlY25wOVhNeS8wQk1iM2QzYkQvUT09

**One tap mobile:** +19294362866,,84170989462#,,,,*612987# US (New York)

**Dial by phone:** +1 929 436 2866 (US) ([Find your local number](https://zoom.us/u/aeJWJsuC2b))

## **Attendees**
_Add your own name, link, and organization during call_

- [Michael Schnuerle](https://github.com/schnuerle), OMF
- [Matt Davis](https://github.com/jiffyclub), Populus
- [William Henderson](https://github.com/quicklywilliam), Ride Report
- [Steve Brining](https://github.com/stevebrining), BlueSystems
- [Marie Maxham](https://github.com/karcass), Ellis & Associates
- 18 attendees

## **Agenda**

**Main Topics**

1. Temporary City Services WG chair and open position
1. Discussion of any [unresolved issues](https://github.com/openmobilityfoundation/mobility-data-specification/issues) that are a priority
    - Clarifying provider API: https://github.com/openmobilityfoundation/mobility-data-specification/pull/437
    - Crash reporting: https://github.com/openmobilityfoundation/mobility-data-specification/issues/613
    - Provider Operating date-ranges: https://github.com/openmobilityfoundation/mobility-data-specification/issues/628
1. Ending a bit early for the [OMF Federal Transportation webinar](https://www.eventbrite.com/e/using-data-and-open-standards-to-advance-federal-transportation-goals-tickets-144560479285?aff=social).
1. Reminder: Take the [State of MDS Survey](https://www.openmobilityfoundation.org/announcing-the-state-of-mds-survey/) and share it to your partners!

## **Minutes**

**Provider API "data processing" message** - Issue 437
- would be good to add more things. As is it’s not breaking. 
- William. What you know and don’t. Tag providers
- Most operators are sending back 200 response. 
- Maybe add 102 response - server is working on this
- 400 class errors don’t capture this. It’s not an error. 

**Crash Reporting** - Issue 613
- accident info for cities. Knowing there is a place for crashes. 
- Request from city clients
- Could be monthly but needs to have more granular data
- What is a crash, need to define what it is
- Could add injury to capture more data 
- Should be aggregate
- Do cities get this already? Some ask for nature of crash, types of vehicles, location/date/time, alcohol. 
- SF takes in self reported data knowing it has data quality issues. Pulling in other sources, try to link incident at hospital with where/it happens. 
- Maybe give exact location and hour, but not day. 
- Police reports are sometimes public record. But other injuries may not be reported for a reason. 
- Does it save providers any work? Not if it loses data cities get now. 
- Quality of data is an issue, self reported. 
- Getting it through policy reports is more reliable, but harder to get 
- Could add more data with everything that could be a crash, so there are lots of data points. Perception and interpretation of this could be bad. Renamed to ‘sudden deceleration’
- Use cases: infrastructure and public communication 
- San Jose -  collision data. Some under influence. Could not be more detailed. 
- Deceleration events - if hardware makes it possible. 

Three main ways this idea could go:
1. detailed location info, privacy, but cities can get this internaly already when there are injuries
2. aggregated reports for some cities
3. sudden deceleration - may not have this info, maybe for future