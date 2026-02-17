### MDS Working Group 

* **Monthly** on Thursday at 9am PT, 12pm ET, 5/6pm CET - _open to the public_
* **Zoom Registration and Join Link:** https://us02web.zoom.us/meeting/register/tZAscOmhpjIuHNakPx6CNbACpjUjw1Gsucr4
   * _One tap mobile_: +19294362866,,84170989462#,,,,*612987# US (New York) 
* **Signup to the [Mailing List](https://groups.google.com/a/openmobilityfoundation.org/g/wg-mds)** for emails and calendar invites

## **Agenda**

**Vehicle Hardware and Software Properties and Maintenance**

_Agenda_ 
1. Intro and announcements (10 min)
1. Vehicle Hardware and Software Properties and Maintenance #[705](https://github.com/openmobilityfoundation/mobility-data-specification/issues/705) (45 mins)
   1. Draft changes in Pull Request #[969](https://github.com/openmobilityfoundation/mobility-data-specification/pull/969)

**WGSC Meeting Organizers**

- Host: Michael Schnuerle, OMF
- Facilitator: Michael Schnuerle, OMF
- Preparation: Michael Schnuerle, OMF
- Outreach: Michael Schnuerle, OMF
- Note taker: Michael Schnuerle, OMF

## Action Items and Decisions

1. Review and comment on the Issue #[705](https://github.com/openmobilityfoundation/mobility-data-specification/issues/705) and draft changes in Pull Request #[969](https://github.com/openmobilityfoundation/mobility-data-specification/pull/969)

## Minutes

- 35 Attendees
- [OMF Slides](https://docs.google.com/presentation/d/102YSSDGKhlNQQ1KkHzd7FHEorjcr2tT1cK5s7-83KW8/edit?usp=sharing)
- [Recording](https://us02web.zoom.us/rec/share/eAbMm3Kx1mB5DXRwbuXzjBeMxVmvJHHq6wkDnMso3dtZteyU4u6dmkOJGnOPAgJ9.KVgf4h9ncyhbWA_x) - _Passcode_: `04Qq@KJB`

## Notes

Michael: We've moved the timeline of the MDS 2.1 release back about a month, maybe two, because in March we really want to have a European focus and time for feedback from the European audience. OMF will be going to Europe. The staff will be going for inter-traffic, an event there. We will be presenting at European Polis online webinar and education session about MDS. We did one for CDS. And the next working group meeting,  is going to be European focused. So we'll actually shift the date and the time to align better with European timeframes. And so we really want to drive that focus for Europe. And so before we release it, we want to make sure everything aligns. The release draft may be ready March or April, depending on how that feedback goes. And the final release approved sometime April or May timeframe.

Andrew OMF: We have an opportunity to bring some really exciting new features into MDS from crash and incident data to the expansion of delivery fields. Very relevant to cities and stakeholders in Europe. And so in partnership with Polis, the European NAPDO, if you will, were able to bring some of this work front and center and be able to engage the community in Europe and make sure that what we're doing really aligns with their needs and interests as well. So it's an exciting chance to have both virtual sessions, but also be on the ground and really promote the benefits of open source data specifications like MDS and CDS that are widely used across Europe, but are not officially endorsed specifications by the European government.

Andrew: Opportunity to respond to a request for information USDOT on their development of a digital infrastructure strategy a national digital infrastructure strategy several of you have have mentioned this brought it to our attention asked whether we were planning to respond so we wanted to make sure that we took minute or two here on the working group to highlight this opportunity to provide some insight back to USDOT on the work that the OMF and all of you are doing in this space around the digital tools like MDS and CDS as well. So you can see very high level here, they're asking, they ask a series of questions in the RFI seeking responses in these four key areas: research development and deployment, system architecture, interoperability and standards, artificial intelligence and automation, and data governance, privacy and cybersecurity. So you can see some of these topic areas are more directly relevant to the work we do and some of them a little bit less so. But we do plan on putting together a response and making sure that we're able to explain to USDOT as much as we can the work that we're doing and the relevance of digital standards like MDS and CDS.

[Link to RFI](https://www.federalregister.gov/documents/2026/02/04/2026-02236/office-of-the-assistant-secretary-for-research-and-technology-request-for-information-research-to) - Due March 6

And we know that that U.S. DOT and specifically under the Federal Highways Administration, the ITS Joint Programs Office is very interested in the work we do and interested in getting more involved in supporting our standards development work. So we want to make sure with an opportunity like this that we are able to reinforce the importance of the work you're all doing and how this co-creation of open source standards like MDS is important as a component of a broader kind of multifaceted national digital infrastructure strategy.

Michael: vehicle properties and maintenance of vehicles in MDS




## Chat

* 00:09:03	Andrew Glass Hastings (OMF):	Hello everyone! Thanks for joining. Great to see you here today. If you haven’t done so already please be sure to change your name to add your agency, company, org. Thanks!
* 00:11:03	Andrew Glass Hastings (OMF):	USDOT Digital Infrastructure RFI:
* https://www.federalregister.gov/documents/2026/02/04/2026-02236/office-of-the-assistant-secretary-for-research-and-technology-request-for-information-research-to
* 00:13:23	Michael Schnuerle (OMF):	Please introduce yourself in the chat if you’d like!
* 00:20:50	Kim Ramkishun (IATR):	Kim Ramkishun, Executive Director, International Association of Transportation Regulators (IATR)
* 00:21:03	Andrew Glass Hastings (OMF):	Reacted to "Kim Ramkishun, Execu..." with 👋
* 00:25:13	Remi Kuti Founder & CEO  (UrbarnShield):	Hi everyone — I’m Remi Kuti, Founder of UrbanShield (UK).
* We’re building shared helmet safety infrastructure for micromobility fleets, integrating crash detection, emergency ID, and fleet safety data to support operators and city reporting.
* Great to be here and looking forward to the discussion.
* 00:28:28	Andrew Glass Hastings (OMF):	Reacted to "Hi everyone — I’m Re..." with 👋
* 00:29:45	Matt Davis (Populus/IPS):	We had a use case once where the city wanted to see that the operator was deploying an updated generation of vehicles (for safety reasons) via our platform. I don’t remember exactly how we handled it.
* 00:35:38	Michael Schnuerle (OMF):	Issue https://github.com/openmobilityfoundation/mobility-data-specification/issues/705
* 00:42:11	Michael Schnuerle (OMF):	For those wanting to see the details, here is the draft pull request. https://github.com/openmobilityfoundation/mobility-data-specification/pull/969
* 00:52:01	Aylene McCallum (OMF):	Just want to remind all of the OMF Members on the call that we are hosting our first OMF Academy session on March 4th and March 19th (duplicate sessions)
* 00:52:16	Aylene McCallum (OMF):	If you did not receive the registration link, feel free to email me: aylene@openmobilityfoundation.org
* 00:52:37	Aylene McCallum (OMF):	These sessions are limited to OMF Members only so if your organizations is curious about joining - please also reach out.
