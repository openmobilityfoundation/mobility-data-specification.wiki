### Web Conference, 2021.03.25

**Joint Working Group** - **Provider Services**

![#red](https://placeholder.pics/svg/15x15/651010-651010/bb2222/red) **NOTE NEW TIME TWO HOURS SOONER** ![#red](https://placeholder.pics/svg/15x15/651010-651010/bb2222/red)

* Every other week call at 9am PT / 12pm ET / 6pm CET

### Conference Call Info
![#red](https://placeholder.pics/svg/15x15/651010-651010/bb2222/red) **NOTE NEW ZOOM MEETING ID/LINK/PHONE!** (as of Jan 1, 2021) 

**Meeting ID:** 841 7098 9462 - Passcode 612987  
https://us02web.zoom.us/j/84170989462?pwd=WTRlY25wOVhNeS8wQk1iM2QzYkQvUT09

**One tap mobile:** +19294362866,,84170989462#,,,,*612987# US (New York)

**Dial by phone:** +1 929 436 2866 (US) ([Find your local number](https://zoom.us/u/aeJWJsuC2b))

## **Attendees**
_Add your own name, link, and organization during call_

- [Steve Brining](https://github.com/stevebrining), BlueSystems
- [Michael Schnuerle](https://github.com/schnuerle), OMF
- [William Henderson](https://github.com/quicklywilliam), Ride Report
- [Matt Davis](https://github.com/jiffyclub), Populus
- 21 Attendees

## **Agenda**

**Main Topics**

1. Status of [MDS 1.1.0 Release](https://github.com/openmobilityfoundation/governance/wiki/Release-1.1.0) - in Board Approval - Michael
1. MDS [GitHub homepage information](https://github.com/openmobilityfoundation/mobility-data-specification/tree/release-1.1.0#cities-using-mds) relocation and simplification update - Michael
   - [552](https://github.com/openmobilityfoundation/mobility-data-specification/issues/552) third parties
1. Discussion of any [unresolved issues](https://github.com/openmobilityfoundation/mobility-data-specification/issues) that are a priority
    - Provider Operating date-ranges: https://github.com/openmobilityfoundation/mobility-data-specification/issues/628

## **Minutes**

Notes and or transcript of the call with presentation, document, GitHub links and calls to action.

**Moving Info off MDS Main Page**
- For 1.1 we will be moving a lot of information off the MDS main page to the OMF website
- Includes the cities using MDS and providers areas, and adds a third party software area. The headers and description will remain in the repo, but the link will go to the website
- Not mentioned on the call, but the Use Case link will go to the website instead of wiki page since it has more context and framing, and the Related Projects area will link to the existing Community Projects page on the website, and the Privacy Committee's State of Practice doc, since the info on the MDS page is duplicative of these areas and can be more frequently updated.
- This will help people better read and discover the information, allow better search engine results, allow better formatting and visuals/logos to be added to the data, allow us to update the information more frequently and outside of releases, creates a place to list third party companies for the first time, and provides the only place on the internet where someone is curating this information. 
- For now the formatting of these pages will be similar to what's on the GitHub site, but it will improve over time and could include tables, images, logos, etc.
- The OMF State of MDS Survey can also inform some changes and additions to this (survey closed yesterday, but let OMF Staff know if you still want to participate).

**Issue 628 Operating Date Ranges**
1. Utility - it did seem useful to everyone to know in the feed when operations started or when there are current, past, or future gaps in operation. For cities, explaining gaps in data is useful. For cities and third parties, knowing the start data of operations is good to reduce trial and error discovery and over-querying the data. For providers it could reduce the amount questions they get asking where the data is or saying the feed is broken.
1. GBFS offers some of this already with [system_information](https://github.com/NABSA/gbfs/blob/v2.2/gbfs.md#system_informationjson) (start date) and [system_calendar](https://github.com/NABSA/gbfs/blob/v2.2/gbfs.md#system_calendarjson) and system_hours. It seems better if cities/third parties could use this existing data feed than ask providers to duplicate the info or create a similar feed in MDS.
1. The system_calendar however does not yet support multiple date ranges and other flexibility. There is a new proposal [289](https://github.com/NABSA/gbfs/issues/289) opened last month with an [accompanying document](https://docs.google.com/document/d/1FN_7FnyqqK7g6unN70fqlMMhE3THIoM0jN_AlmSR4VY/edit) that would expand this. But it's not clear to me if this proposal meets the needs here since it seems to talk about hours for stations (not the whole operator system) and removed the system_hours. Maybe @mplsmitch could let us know more.
1. Another useful suggestion was to add some info at the head of an existing endpoint like /trips that has 1) a text and a link to the correct GBFS feed with more information and 2) possibly the start date of operations. 
1. The start date could alternatively be included in the proposed Requirements API, at an operator level for the city, or even more granular per operator, per MDS version, and per API endpoint if that is important.

