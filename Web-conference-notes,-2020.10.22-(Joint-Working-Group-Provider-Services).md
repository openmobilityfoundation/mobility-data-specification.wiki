### Web Conference, 2020.10.22 

**Joint Working Group** - **Provider Services**

![#red](https://placeholder.pics/svg/15x15/651010-651010/bb2222/red) **NOTE NEW TIME TWO HOURS SOONER** ![#red](https://placeholder.pics/svg/15x15/651010-651010/bb2222/red)

* Every other week call at 9am PT / 12pm ET / 6pm CET

### Conference Call Info

![#red](https://placeholder.pics/svg/15x15/651010-651010/bb2222/red) **NOTE NEW ZOOM MEETING ID/LINK/PHONE NUMBER** ![#red](https://placeholder.pics/svg/15x15/651010-651010/bb2222/red)

**Meeting ID:** 671 331 832 - https://zoom.us/j/671331832

**One tap mobile:** +19294362866,,671331832# US

**Dial by phone:** +1 929 436 2866 (US) ([Find your local number](https://zoom.us/u/aeJWJsuC2b))

## **Attendees**
_Add your own name, link, and organization during call_

- [Michael Schnuerle](https://github.com/schnuerle), OMF
- [Jonathan Internicola](https://github.com/Internicola), NYC TLC
- [Kegan Maher](https://github.com/thekaveman)
- [Neil Goldader](https://github.com/avatarneil), E&A
- [Josh Johnson](https://github.com/joshuaandrewjohnson1), Spin
- [Bill Dirks](https://github.com/billdirks), Ride Report
- [Mitch Vars](https://github.com/mplsmitch), Mobility Data IO
- [Matt Davis](https://github.com/jiffyclub), Populus
- [Alex Demisch](https://github.com/alexdemisch), SFMTA

## **Agenda**

### Policy Driven Events
   - Issue: #[480](https://github.com/openmobilityfoundation/mobility-data-specification/issues/480), PR #[503](https://github.com/openmobilityfoundation/mobility-data-specification/pull/503)
- Ride Report will run through part of presentation given to OMF Privacy Committee. Cover context, motivation and example use cases.
- Update on resolved comments/issues with E&A
    - Merged upstream geometry changes from dev
    - Fixed potential for stale geometries
    - New event types
        - [ ]  Mini-discussion: Two events vs one
        - [ ]  Suggestion: No heading/speed/accuracy data in GPS. File a new issue or building on [#51](https://github.com/openmobilityfoundation/mobility-data-specification/issues/51).
- [policy events public - #585](https://github.com/openmobilityfoundation/mobility-data-specification/pull/585). not necessarily required but def related. Cover how we see these two PRs working together.
- How to make this a non-breaking change? Make new events type only conditionality required

    *The only aspect of this that is a breaking change is that it is implicit requirement for issuing the new events. From my view, these events should only be required for agencies/providers that opt for policy-driven events (as a beta feature and/or in lieu of full route data). Discuss ideas for how we can make this distinction explicit in the specification.*

- If time, cover future work around: MDS Policy "data contract"

## **Minutes**
Notes and or transcript of the call with presentation, document, GitHub links and calls to action

**TOPIC**
* ...