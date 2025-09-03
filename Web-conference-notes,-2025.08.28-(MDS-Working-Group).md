### MDS Working Group 

* **Monthly** on Thursday at 9am PT, 12pm ET, 5/6pm CET - _open to the public_
* **Zoom Registration and Join Link:** https://us02web.zoom.us/meeting/register/tZAscOmhpjIuHNakPx6CNbACpjUjw1Gsucr4
   * _One tap mobile_: +19294362866,,84170989462#,,,,*612987# US (New York) 
* **Signup to the [Mailing List](https://groups.google.com/a/openmobilityfoundation.org/g/wg-mds)** for emails and calendar invites

## **Agenda**

**Car share updates w/ Bergen, Nivel and WWC**

_Agenda_ 
1. Intro and announcements (5 min)
1. Presentation - Bloomberg [What Works Cities Certification](https://whatworkscities.bloomberg.org/assessment/) and MDS (10 min) - Gene Leynes, Chicago
1. [Car share in MDS](https://github.com/openmobilityfoundation/mobility-data-specification/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22Car%20Share%22%20author%3Abergenklem) - Bergen Norway and [Nivel](https://www.nivel.no/)

**WGSC Meeting Organizers**

- Host: Pierre Bouffort, Blue Systems
- Facilitator: Michael Schnuerle, OMF
- Preparation: Michael Schnuerle, OMF
- Outreach: Michael Schnuerle, OMF
- Note taker: Michael Schnuerle, OMF

## Action Items and Decisions

1. Review comments on **[Minor additions to vehicle attributes // Car sharing](https://github.com/openmobilityfoundation/mobility-data-specification/issues/870)**
1. Review comments on **[Car_type as an vehicle attribute](https://github.com/openmobilityfoundation/mobility-data-specification/issues/869)**
1. Wait for real world feedback on **[Round-trip car sharing and reservation/reserved](https://github.com/openmobilityfoundation/mobility-data-specification/issues/867)**

## Minutes

- 35 Attendees
- [OMF Slides](https://docs.google.com/presentation/d/11--NABOBJB1FO91URCrZNVuXeiVMzDU5zuqyJ2OWbWk/edit?usp=sharing)
- [Recording](https://us02web.zoom.us/rec/share/Tj-WXgGzDbWIVZqG80pdkOBxeBW3qkEalgjE1K8Cpfo90yTIss5ORYVXxKkyl7pr.SQrMUiBsLd-RyKM0) - Password `.b0iY+DA`
   - [What Works Cities](https://us02web.zoom.us/clips/share/mj3ww8rwSBynCmTcLI1AXw) presentation clip

### Notes

**Bloomberg [What Works Cities Certification](https://whatworkscities.bloomberg.org/assessment/) and MDS**

- Overview of the What Works Cities program. https://whatworkscities.bloomberg.org/assessment/
- Available across the America's and the world
- Connects work the OMF and city DOTs are doing with the greater city programs and departments, and the value of the data

**[Minor additions to vehicle attributes // Car sharing](https://github.com/openmobilityfoundation/mobility-data-specification/issues/870)**

- Adding a new accessories sub area with many of these proposed new optional fields
- Make sure fields are optional, including prior required field Wheel Drive
- Use custom attributes area for this and maybe all modes, [like in CDS](https://github.com/openmobilityfoundation/curb-data-specification/pull/182/files). 

**[Car_type as an vehicle attribute](https://github.com/openmobilityfoundation/mobility-data-specification/issues/869)**

- Would like to keep it more generic than the GBFS descriptions, because the specific make/model in examples may not apply to all countries, and change over time (eg Subaru Outback wagon to SUV)
- Might be better to rely on make/model/year lookup
- Maintaining a classification would be hard over time. Even general terms like Microcar can change based on country.
- Classify by number of seats? Add a 'number_of_seats' field, or `rider_capacity` like GBFS
- Align to [MDS vehicle types](https://github.com/openmobilityfoundation/mobility-data-specification/blob/main/data-types.md#vehicle-types)?
- Cubic centimeters of interior space? CCs of engine? Weight? Max length/width/height? Top speed? Number of wheels? 
   - Add some of these to the [vehicles object](https://github.com/openmobilityfoundation/mobility-data-specification/blob/main/data-types.md#vehicles)? cargo_volume_capacity, cargo_load_capacity, door_count, max_permitted_speed, rated_power and others from [GBFS](https://github.com/MobilityData/gbfs/blob/v2.3/gbfs.md#vehicle_typesjson)
- What about customization? Make/model/year might not be all that's needed - could have huge tires, or large fenders, etc.
- But this is usually car share companies will have more standard form factors and not heavy mods
- Another place to have custom attributes
- Use of form factor in tenders is important use case
- Proposers might need to make an interim standard 
- Could create well-known values like in CDS, but could add your own as needed, allows jurisdiction to specify some things that work for them.
- Similar problem with bicycles: no pedals, throttle, ride on only, assist, cargo

**[MDS 2.0 - round-trip car sharing and reservation/reserved](https://github.com/openmobilityfoundation/mobility-data-specification/issues/867)**

- No action taken for this one, moved to MDS 3.0 scope 
- Haven't been able to demand this data from the operators yet

#### Chat

* 00:27:58	Andrew Glass Hastings (OMF):	Hello everyone! Thanks for joining the working group today!
* 00:28:42	Nivel | Harald Sævareid:	Reacted to "Hello everyone! Than..." with ❤️
* 00:28:49	Andrew Glass Hastings (OMF):	As always the meetings will be recorded and you can share the link to the recording with any colleagues who weren’t able to join. Recording link will be in the meeting notes email sent out in next couple of days.
* 00:29:08	Michael Schnuerle (OMF):	Agenda is here https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2025.08.28-(MDS-Working-Group)
* 00:30:08	Nivel | Harald Sævareid:	Hi, I am Harald, CEO of Nivel, infrequent participant in this group - but passionate MDS evangelist. Happy to connect:  
* https://www.linkedin.com/in/haraldsaevareid/
* 00:30:25	Michael Schnuerle (OMF):	Please add your organization/city name in the Participant list
* 00:30:53	Michael Schnuerle (OMF):	Hi Harald! Others, feel free to introduce yourself in the chat.
* 00:31:17	Raphael Dumas (City of Toronto):	Reacted to "Please add your orga..." with 👍
* 00:31:46	Andrew Glass Hastings (OMF):	Reacted to "Hi, I am Harald, CEO..." with 👋
* 00:34:48	Aylene McCallum (OMF):	We are welcome to share with you overview slides or print ready logos of the OMF/MDS/CDS. Also, please let us know if YOU will be presenting at any Fall conference and referencing OMF/MDS/CDS - we would love to help promote your presence and broaden your reach
* 00:36:10	Michael Schnuerle (OMF):	Overview of the What Works Cities program. https://whatworkscities.bloomberg.org/assessment/
* 00:36:45	Pierre Bouffort (Blue Systems):	Meant no offense Gene ahaha
* 00:44:59	Raphael Dumas (City of Toronto):	What's the latest process for public agencies joining OMF?
* 00:49:15	stefan w: Seattle DOT:	Really interesting intersection overview
* 00:49:45	Aylene McCallum (OMF):	The process for public agencies to join the OMF is very simple - just submitting a signed application
* 00:50:13	Alex Demisch (SFMTA):	Reacted to "Really interesting i..." with ➕
* 00:50:46	Aylene McCallum (OMF):	chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://www.openmobilityfoundation.org/wp-content/uploads/2025/07/OMF-Public-Membership-2025-FINAL.pdf
* 00:51:19	stefan w: Seattle DOT:	Well said, @Vladimir Gallegos (LADOT)
* 00:52:04	Raphael Dumas (City of Toronto):	Reacted to "chrome-extension://e..." with 🙏
* 00:53:16	Gene Leynes | Chicago | MDS Working Group:	WWC Link to Practice Areas Includes strategy, criteria, guidance, examples, resources, etc.
*  https://certification.results4america.org/s/practice-area/Practice_Area__c/Default?language=en_US


* Link to Results For America Community Forum: https://community.results4america.org/
* Chicago’s Gold Certification Announcement: https://whatworkscities.bloomberg.org/news/june-2023-certification/
* 00:53:30	Andrew Glass Hastings (OMF):	@Raphael Dumas (City of Toronto) would love to have Toronto join. We have several Canadian cities involved. And you have a great director in Barbara Gray. We worked together in Seattle!
* 00:53:38	Gene Leynes | Chicago | MDS Working Group:	Reacted to "Well said, @Vladimir..." with 👍
* 00:53:46	Raphael Dumas (City of Toronto):	Reacted to "@Raphael Dumas (City..." with ❤️
* 00:53:53	Raphael Dumas (City of Toronto):	Replying to "@Raphael Dumas (City..."

* We'll get on it!
* 00:53:56	Gene Leynes | Chicago | MDS Working Group:	Replying to "Well said, @Vladimir..."

* Indeed! Thanks so much for the comment
* 00:56:06	Michael Schnuerle (OMF):	Link to new attributes proposed for car share add your own: https://github.com/openmobilityfoundation/mobility-data-specification/issues/870
* 01:00:08	Raphael Dumas (City of Toronto):	I thought the (North American) Subaru Outback had been promoted to an SUV
* 01:00:43	Michael Schnuerle (OMF):	Vehicle type details added to MDS: https://github.com/openmobilityfoundation/mobility-data-specification/issues/869
* 01:00:53	Michael Schnuerle (OMF):	Reacted to "I thought the (North..." with 👍
* 01:02:52	Nivel | Harald Sævareid:	Proposal from Bergen: city-car, family-car, mpv, van
* 01:05:08	Gene Leynes | Chicago | MDS Working Group:	@Pierre Bouffort (Blue Systems) I agree on the make model year specification, I would also add "customized"
* 01:06:21	Gene Leynes | Chicago | MDS Working Group:	Replying to "Proposal from Bergen..."

* City car and family car are not terms I've heard in the US!
* 01:09:11	Christopher Shelley:	Speaking of cultural differences, do we have a "rolling coal" attribute?
* 01:11:17	Pierre Bouffort (Blue Systems):	Reacted to "Speaking of cultural..." with 😂
* 01:11:30	Alex Demisch (SFMTA):	Reacted to "Speaking of cultural..." with 😂
* 01:11:35	Pierre Bouffort (Blue Systems):	Replying to "Speaking of cultural..."

* had to Google that, so that tells you there is a cultural difference there
* 01:11:46	Michael Schnuerle (OMF):	Reacted to "Speaking of cultural..." with 😂
* 01:12:09	Michael Schnuerle (OMF):	Reacted to "Speaking of cultural..." with 🌪️
* 01:12:22	Michael Schnuerle (OMF):	Reacted to "@Pierre Bouffort (Bl..." with 👍
* 01:15:08	Michael Schnuerle (OMF):	Round trip car sharing reservations https://github.com/openmobilityfoundation/mobility-data-specification/issues/867
* 01:20:46	Chay Mosqueda | WFRC:	Thank you!
* 01:20:47	Raphael Dumas (City of Toronto):	Thank you!
* 01:20:49	stefan w: Seattle DOT:	Thank you all
