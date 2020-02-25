Web conference notes, 2020.02.13 (Provider Services wg)

* biweekly call at 11am PST / 2pm EST
* Join Zoom Meeting https://zoom.us/j/627957166

Meeting ID: 627 957 166

One tap mobile:
* +16699006833,,627957166# US (San Jose)
* +19294362866,,627957166# US (New York)

Dial by your location:
* +1 669 900 6833 US (San Jose)
* +1 929 436 2866 US (New York)

Find your local number: https://zoom.us/u/aeJWJsuC2b 

## Attendees

*add your name at beginning or end of call*

* [Matt Davis](https://github.com/jiffyclub), Populus
* [Thibaud Febvre](https://github.com/Thiburce), Vianova
* [Kegan Maher](https://github.com/thekaveman), City of Santa Monica
* [Jay Williams](https://github.com/wellorder), Bird
* [Neil Goldader](https://github.com/avatarneil), Ellis & Associates
* [Jascha Franklin-Hodge](https://github.com/jfh01/), Open Mobility Foundation
* [Sean Roberts](https://github.com/sarob/), Open Mobility Foundation
* [James Hsu](https://github.com/mrjameshsu), Lyft
* [Naman Gupta](https://github.com/namangupta98), University of Maryland
* [Mike McDonald](https://github.com/mike-mcdonald), Portland Bureau of Transportation
* [Mark Maxham](https://github.com/karcass), Ellis & Associates
* Brian Ng, Ellis & Associates

## Agenda

* 0.4.1 timeline check
  * https://github.com/openmobilityfoundation/mobility-data-specification/wiki#041
* Align Provider and Agency
  * https://github.com/openmobilityfoundation/mobility-data-specification/issues/271
* Reserved state ambiguity
  * https://github.com/openmobilityfoundation/mobility-data-specification/pull/439
* Missing/lost event
  * https://github.com/openmobilityfoundation/mobility-data-specification/pull/443
* /vehicles endpoint
  * https://github.com/openmobilityfoundation/mobility-data-specification/issues/310
  * https://github.com/openmobilityfoundation/mobility-data-specification/pull/376
* Docked Bike Share / Stops
  * https://github.com/openmobilityfoundation/mobility-data-specification/issues/374
  * https://github.com/openmobilityfoundation/mobility-data-specification/pull/427
  * https://github.com/openmobilityfoundation/mobility-data-specification/pull/441
  * https://github.com/openmobilityfoundation/mobility-data-specification/pull/442

## Minutes

0.4.1 Notes
* Next call will be final call for release schedule
* Mar 1 is target for release
* Pull pull requests will be merged by Kegan before next week’s call

Align Provider and Agency
* Max and Henri - working to align event types and semantics
* Break away group recommends that the goal to do it once with a big change
* Jascha - 0.5.0
* Expect notice about email list and separate meeting to discuss this
* Not too late to join this party
* Reserved state ambiguity in Provider API
* Dirk submitted a PR #439
* Noting that reserved has been interpreted in different ways
* 0.4.1 highlights the ambiguity

Missing/lost event to provider spec
* Proposal to add missing/lost event type to spec
* Assuming that we want vehicles in 0.4.1, does it make sense now? 
* Should be done in 0.5.0; group agrees
* Adam - As long as vehicles endpoint can move forward now, can wait until 0.5.0

Vehicles endpoint
* Not going to worry about missing/lost state for in 0.4.1
* Essentially ready to go
* Jascha - this solves an alignment issue with GBFS. Existing users of GBFS would benefit

Issues to resolve in Vehicle endpoint:
* Make “optional” and “required” language clear
* Background explanation - Suggest to put in readme unless it gets too wordy
* Ben - would like some help with vehicles JSON schema
* Pagination
* Stale data: For the consumers of the endpoint, for comparison, GBFS has a frequent refresh rate. 
* Ride Report (consumer) - as real time as possible; 15 minutes may be too long (average micro mobility ride length is less than 15 min)
* 5 min max TTL seems reasonable for a fresh endpoint
* Last_event_time also in the spec

Question on size and scope of MDS--getting complicated
* Vehicles endpoint--is this a replacement for status change?
* Use case: Point-in-time vehicle counts - can now use vehicles endpoint instead of status change endpoint. It lowers the barrier to answering this question.
* What other things can we use to simplify? It’s easier to add than to subtract
* Kegan - let’s get this out there and see how things are used.

Docked Bike share/stops
* Kegan: suggests to hold off until after 0.4.1
* “Get it right” before release
