### Web Conference, 2020.10.01

**Joint Working Group** - **City Services**

* Every other week call at 9am PT / 12pm ET / 6pm CET

### Conference Call Info

**Meeting ID:** 671 331 832 - https://zoom.us/j/671331832

**One tap mobile:** +19294362866,,671331832# US

**Dial by phone:** +1 929 436 2866 (US) ([Find your local number](https://zoom.us/u/aeJWJsuC2b))

## **Attendees**
_Add your own name, link, and organization during call_

- [Henri Bourdeau](https://github.com/retzoh), Blue Systems
- [Michael Schnuerle](https://github.com/schnuerle/), OMF
- [Ryan Arellano](https://github.com/Sigma-Enigma)
- [Kegan Maher](https://github.com/thekaveman)
- [Clemens Rath](https://github.com/c-rath) (new)
- [Mark Maxham](https://github.com/karcass) E&A / LADOT
- [Alex Demisch](https://github.com/alexdemisch), SFMTA
- [Matt Davis](https://github.com/jiffyclub), Populus
- [Joseph Yawn](https://github.com/jyawn), ARC
- [Thibault Castagne](https://github.com/tybaltspark), Vianova
- ... about 30 attendees total

## **Agenda**

1. *State Machine - unauthorized, service pause*
   - "unauthorized" transitions #[527](https://github.com/openmobilityfoundation/mobility-data-specification/issues/527)
   - Service Pause #[509](https://github.com/openmobilityfoundation/mobility-data-specification/issues/509)
   - Unregistered telemetry error #[565](https://github.com/openmobilityfoundation/mobility-data-specification/pull/565)
1. JSON format #[573](https://github.com/openmobilityfoundation/mobility-data-specification/issues/573)
1. No distance trips #[399](https://github.com/openmobilityfoundation/mobility-data-specification/issues/399)

## **Minutes**
Notes and or transcript of the call with presentation, document, GitHub links and calls to action.

Each of these discussions generated some action items that were left in the relevant issues and PRs.  

**Unauthorized**

Use cases? 
Vianova: when a device is being moved between operational zones. 
Alex SF - Unknown might be enough to know - Thibault agreed. 
Kegan - cap counting was a case in Santa Monica.
Michael left a [comment](https://github.com/openmobilityfoundation/mobility-data-specification/issues/527#issuecomment-702278313) summarizing, and Bill replied.
Looks like this can be closed now and the 'unknown' state can be used.

**Service Pause**

Michael left a [comment](https://github.com/openmobilityfoundation/mobility-data-specification/issues/509#issuecomment-702279102). 
This may be addressed with #506 in July 1.  
We will likely close this issue.

**Unregistered**

Michael left [comment](https://github.com/openmobilityfoundation/mobility-data-specification/pull/565#issuecomment-702279786).
Max will review and leave a [comment](https://github.com/openmobilityfoundation/mobility-data-specification/pull/565#pullrequestreview-500603910) for feedback.
When consensus Michael can merge to dev.

**Schema Null**

Should optional fields be null or leave them out?
Both supported now in the spec and the schemas. 
This is now closed and [commented](https://github.com/openmobilityfoundation/mobility-data-specification/issues/573#issuecomment-702255844) on by Kegan.

**Trips no distance**

Needs some use cases to know if it's need in /trips. 

Some use cases came up related to this, like knowing across a city the percent of fleet devices in use at a time (Blue Systems). Though this could be determined from /events or /status_changes though. Another use case is policies that charge a fee when a reservation is made. Thought this is contained within Policy and relies on /status_changes (and /events maybe in the future), so /trips data is not needed either.

There was a hypothetical use case about if the trip was charged, there may be some useful analysis in looking at the fees, but didn't get a city on the call to confirm this. So we need to get some city feedback.

See details in Michael's [comment](https://github.com/openmobilityfoundation/mobility-data-specification/issues/399#issuecomment-702269832).

A new issue [#583](https://github.com/openmobilityfoundation/mobility-data-specification/issues/583) was opened to talk about sse cases for cost data on /trips if reservation made but no ride is taken.