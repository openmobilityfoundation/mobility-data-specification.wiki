Web conference notes, 2020.01.09 : City Services WG

* biweekly call at 11am PST / 2pm EST

## **Attendees**

* [Henri Jouhaud](https://github.com/henrij), BlueSystems
* [Jascha Franklin-Hodge](https://github.com/jfh01/), Open Mobility Foundation
* [Sean Roberts](https://github.com/sarob/), Open Mobility Foundation
* [Henri Bourdeau](https://github.com/retzoh), BlueSystems
* [Antoine Garcia](https://github.com/toniogarcia07), BlueSystems
* [Mark Maxham](https://github.com/karcass), Ellis and Associates
* [Geoffrey Bir](https://github.com/geobir), Urban Radar
* Philippe Rapin, Urban Radar
* [JR Heard](https://github.com/jrheard), Ride Report
* [Thibaud Febvre](https://github.com/Thiburce), Vianova
* Jean Kao, Populus
* [Regina Clewlow](https://github.com/mobilitygirl), Populus

## **Agenda & minutes**

### Overview of the City Services Working Group operations

```
Goal : Introduce the working group, the frequency and typical agenda of meetings
Non-goal : Discuss in detail operations. The discussions will be taken offline on the ML and a specific meeting will be held
Timing : 5 minutes
Audience : Everybody interested
```

By [Jascha Franklin-Hodge](https://github.com/jfh01/) & [Sean Roberts](https://github.com/sarob/)

The OMF has 2 open-source WG :
* Provider Services : Provider API
* City Services : Agency & Policy APIs + https://github.com/openmobilityfoundation/mds-core + https://github.com/openmobilityfoundation/mds-compliance-mobile
* [Working group operations wiki page](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Working-Group-Operations-(wg-ops))
* Mailing list email address <wg-ops@gopenmobilityfoundation.org>
* Mailing list history can be found in the [wg-ops archive](https://groups.google.com/a/openmobilityfoundation.org/forum/#!forum/wg-ops)
* **We should follow up on the wg-ops mailing list the outstanding implementation(s) of 0.4.0 that may delay the release of 0.4.1 and if the release schedule has or will slipped due to the holidays**. [Existing 0.4.1 release schedule](https://github.com/openmobilityfoundation/mobility-data-specification/wiki#041)

### Discussion on a community survey

```
Goal : Gauge community interest in creating a survey to understand the maturity level of the stakeholders (who uses which API and for what purpose) and actual needs
Non-goal : Discuss in detail the content of such survey. Another specific meeting will be held
Timing : 5 minutes
Audience : Everybody interested
```

By [Henri Bourdeau](https://github.com/retzoh)

Interested agencies :
* LADOT
* Long Beach

=> [Henri Bourdeau](https://github.com/retzoh) will share the draft on the ML for further discussion https://groups.google.com/a/groups.openmobilityfoundation.org/forum/#!forum/mds-city-services

### Overview of mds-core

```
Goal : Presentation by Mark Maxham of an open source implementation of the agency & policy APIs
Non-goal : Go into the implementation detail of the software
Timing : 5 minutes
Audience : Technical
```

By [Mark Maxham](https://github.com/karcass)

Code repository : https://github.com/openmobilityfoundation/mds-core
Only LA is using it for now

* Question by Andrew Scherkus : Does LA or E&A handle the deployment ? E&A
* Question by Michael Schnuerle (Louisville) : Automated deployment ? An Azure & GCP deployment systems are being prototyped. **Long-term goal is to be cloud agnostic (using Docker&Kubernetes)**
* Question by Jascha : State of documentation ? Documentation is mostly outstanding. Mark needs to know what the community considers to be documentation priorities. Mark and Sean Holman discussed how to implement locally using Helm. **This would be a good place to start on detailed documentation with the community at large.**
* Question by Michael Schnuerle (Louisville) : Fee to deploy system ? Offer will exist in the future

### Review 0.4.1 milestone issues & PRs

```
Goal : Review issues & PRs for the 0.4.1 milestone
Timing : 30 minutes
Audience : Technical
```

* Agency: Autogenerate image documentation https://github.com/openmobilityfoundation/mobility-data-specification/issues/375
* Agency: additional events https://github.com/openmobilityfoundation/mobility-data-specification/pull/275
* Agency: Agency: Additional event_types https://github.com/openmobilityfoundation/mobility-data-specification/issues/274
* Policy: JSON Schemas for the Policy Endpoints https://github.com/openmobilityfoundation/mobility-data-specification/issues/389
* Agency, Policy, Provider: Align provider and agency event_type and event_type_reason https://github.com/openmobilityfoundation/mobility-data-specification/issues/271

### Prioritize other issues & PRs for 0.5.0 milestone or later if not ready

```
Goal : Select issues & PRs for the next milestone
Non-goal : Go into detail
Timing : remaining time
Audience : Technical
```
