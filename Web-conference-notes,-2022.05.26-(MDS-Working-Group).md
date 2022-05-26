### Web Conference

**MDS Working Group** 

* Every other Thursday at 9am PT, 12pm ET, 5/6pm CET

### Conference Call Info

**Zoom Registration Link:** https://us02web.zoom.us/meeting/register/tZAscOmhpjIuHNakPx6CNbACpjUjw1Gsucr4

**One tap mobile:** +19294362866,,84170989462#,,,,*612987# US (New York) - though we encourage Zoom

## **Attendees**

_Note_: Attendees register upon entry into the Zoom meeting. An attendee count will be posted here after the meeting:

X attendees

## **Agenda**

**Main Topics**

- Kickoff - Steve Brining, Blue Systems (5 mins)
- Rethinking the use of ‘Unknown’ state 
   - https://github.com/openmobilityfoundation/mobility-data-specification/issues/749
- Unification
   - https://github.com/openmobilityfoundation/mobility-data-specification/issues/759#issuecomment-1131402128 
- Policy: defining standard rule types
   - https://github.com/openmobilityfoundation/mobility-data-specification/issues/764#issuecomment-1129963329 

**WGSC Meeting Organizers**

- Host: Steve Brining, Blue Systems
- Facilitator: Michael Schnuerle, OMF
- Outreach: Michael Schnuerle, OMF
- Note taker: Alex Demisch, SFMTA

## Action Items and Decisions

1. ...

## Minutes

...

## Chat

* Oliver Jägle to Everyone (12:02 PM)
* I’m a software engineer and it’s my first time joining this meeting. Therefore, quick intro: I’m working for Deutsche Bahn (public railway company in Germany) and I’ll probably keep quiet for today until we cross the topic of rule-types ;)
* Steve Brining to Everyone (12:03 PM)
* https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2022.05.26-(MDS-Working-Group)
* Peter Panov (Lacuna) to Everyone (12:03 PM)
* Hello Oliver!
* Sharada strasmore (DDOT) to Everyone (12:04 PM)
* Wooot! Indy sounds fun!
* Oliver Jägle to Everyone (12:04 PM)
* …with the scooter...
* Sharada strasmore (DDOT) to Everyone (12:06 PM)
* DB is a great train system! I loved the great app and booking system when I was in Germany. 

* Welcome Oliver!
* Me to Everyone (12:06 PM)
* Welcome Oliver
* Cami Cabrera to Everyone (12:06 PM)
* Welcome Oliver
* Me to Everyone (12:09 PM)
* First issue: https://github.com/openmobilityfoundation/mobility-data-specification/issues/749
* William Henderson (ceo @ Ride Report, he/him) to Everyone (12:15 PM)
* Who should be in charge of whether a vehicle in a weird state is considered in the PROW?
* Sharada strasmore (DDOT) to Everyone (12:24 PM)
* @michael, standardized look back period with the chance to opt out?
* William Henderson (ceo @ Ride Report, he/him) to Everyone (12:25 PM)
* opt out = look back period is 0 (uknown vehicles immediately dont count)?
* its not clear that is shouldnt count
* some cities, in some areas, will want it to count
* Alex Demisch (SFMTA) to Everyone (12:30 PM)
* I like the idea of using the vehicles endpoint to count devices, but don't we still need to have consensus over how 'unknown' is implemented?
* William Henderson (ceo @ Ride Report, he/him) to Everyone (12:31 PM)
* @alex yep! just making the case that we need an unknown state (and an explicit incentive for operators to put it in that state in a timely way)
* im saying we replace the "look back” period with a Policy object where it's a time limit for vehicles in the uknown state
* and we have a suggested default
* Jay Williams (Bird) to Everyone (12:35 PM)
* I get that, and I kind of like it, just trying to wrap up the discussion for now 🙂
* William Henderson (ceo @ Ride Report, he/him) to Everyone (12:35 PM)
* 👍🏻
* Thank you Jay!
* Steve Brining, Blue Systems to Everyone (12:38 PM)
* https://github.com/openmobilityfoundation/mobility-data-specification/issues/759#issuecomment-1131402128
* Matt Davis (Populus, he/him) to Everyone (12:38 PM)
* https://docs.google.com/document/d/134DrPFjSpapW1auTT2M_BuL2E9tdO1At0yu6VII1cPA/edit#
* Me to Everyone (12:39 PM)
* Issue 2: https://github.com/openmobilityfoundation/mobility-data-specification/issues/759#issuecomment-1131402128
* Steve Brining, Blue Systems to Everyone (12:42 PM)
* Emma with Blue Systems > but also off today unfortunately > I'll ask for clarifications on responses to her post proposing an option 5!
* Me to Everyone (12:43 PM)
* Ah gotcha Steve. Just posted a comment here about that: https://github.com/openmobilityfoundation/mobility-data-specification/issues/759#issuecomment-1138769299
* William Henderson (ceo @ Ride Report, he/him) to Everyone (12:45 PM)
* i think option 4 is the essentially what what i originally proposed? agree with Marie - i dont think option 5 meets the aims there
* Jean Kao (Populus, she/her) to Everyone (12:48 PM)
* I have to go - fire alarm - apologies!
* Me to Everyone (12:48 PM)
* Jean ok be safe!
* William Henderson (ceo @ Ride Report, he/him) to Everyone (12:49 PM)
* Option 1 feels like a half-step. I'm a bit torn on whether that's a good thing or a bad thing
* William Henderson (ceo @ Ride Report, he/him) to Everyone (12:53 PM)
* Anyone from Oslo here?
* would love to know what they are using Agency. my educated guess is that it is because it is easier for new operators to implement
* Me to Everyone (12:56 PM)
* https://github.com/openmobilityfoundation/mobility-data-specification/issues/764#issuecomment-1129963329
* William Henderson (ceo @ Ride Report, he/him) to Everyone (12:58 PM)
* +1
* @Oliver i sugggested that as well
* William Henderson (ceo @ Ride Report, he/him) to Everyone (12:58 PM)
* https://github.com/openmobilityfoundation/mobility-data-specification/issues/764#issuecomment-1134901329
* Me to Everyone (1:00 PM)
* Oliver I see now that you are @mrsimpson in the comments. Thanks for attending!
* William Henderson (ceo @ Ride Report, he/him) to Everyone (1:00 PM)
* IMO it's a tension between the original design goals and the actual use of MDS in practice today
* Marie Maxham (Lacuna) to Everyone (1:00 PM)
* Agreed @William
* Angela Giacchetti (OMF) to Me (Direct Message) (1:01 PM)
* Is this something to bring in the tech council to weigh in on/discuss?
* William Henderson (ceo @ Ride Report, he/him) to Everyone (1:01 PM)
* correct me if i am wrong, but i dont think any operator has built a Generalized Policy Interpreter. most of them are not even automatically consuming the API yet
* some of them are consuming it any ignoring everything besides no parking/ride zones
* Marie Maxham (Lacuna) to Everyone (1:02 PM)
* LA has one 🙂
* oh
* Provider
* yeah correct
* William Henderson (ceo @ Ride Report, he/him) to Everyone (1:02 PM)
* yeah
* Oliver Jägle to Everyone (1:02 PM)
* If there’s going to be a „task force“ on „the rule type“ I’ll be happy to join
* Marie Maxham (Lacuna) to Everyone (1:02 PM)
* Well we're trying to FOSS ours 🙂
* Yes @Oliver, reach out to @Jean