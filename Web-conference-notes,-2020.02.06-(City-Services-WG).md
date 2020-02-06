Web conference notes, 2020.02.06 : City Services WG

* biweekly call at 10am PST / 1pm EST

## **Attendees**

* [Jascha Franklin-Hodge](https://github.com/jfh01/), Open Mobility Foundation
* [Sean Roberts](https://github.com/sarob/), Open Mobility Foundation
* [Henri Bourdeau](https://github.com/retzoh), BlueSystems
* [Mark Maxham](https://github.com/karcass), Ellis & Associates
* [Michael Durling](https://github.com/drtyh2o), Ellis & Associates
* [Tom Santinelli](https://github.com/tomsant), Bird
* [Andrew Scherkus](https://github.com/ascherkus), Roundtrip
* [Neil Goldader](https://github.com/avatarneil), Ellis & Associates
* [Regina Clewlow](https://github.com/mobilitygirl), Populus
* [JR Heard](https://github.com/jrheard), Ride Report
* [Matt Davis](https://github.com/jiffyclub), Populus
* ... (add your name)

## **Agenda & minutes**

### Discussion on the community survey

```
Goal : Present and discuss the results of the survey
Timing : 10 minutes
Audience : Everybody interested
```

By [Marc Chetcuti](https://github.com/mchetcuti/) & [Henri Bourdeau](https://github.com/retzoh/)

Link to respond to the survey:
https://docs.google.com/forms/d/e/1FAIpQLSeYbsbR9NqAL2ctxid1xHgPasi9CdjMGkbghXe6PNSjz7UfwQ/viewform

The responses to the survey will be shared on the OMF mailing lists.

### MDS-core transition

```
Goal : Present the plans to integrate and maintain MDS-core in the OMF
Timing : 15 minutes
Audience : Everybody interested
```

By [Jascha Franklin-Hodge](https://github.com/jfh01/).

Issue: https://github.com/openmobilityfoundation/mds-core/issues/244

Mds-core is an reference implementation of the various MDS APIs, usable by agencies.
Its main purpose is that of a validator.

It is NOT:
* the only implementation of MDS.
* the specification.

Work to be done before v 0.1:
* appoint members of the steering commitee.
* define a release process.
* define the features to be added in v 0.1.

### PR's review

```
Goal: Review issues & PRs for the 0.4.1 milestone
Timing: 35 minutes
Audience: Technical
```

#### New subjects to be discussed next time:

* Agency, Policy, Provider: Align provider and agency event_type and event_type_reason 
  * Issue: https://github.com/openmobilityfoundation/mobility-data-specification/issues/271
  * Mail thread by Mark Maxham: https://groups.google.com/a/groups.openmobilityfoundation.org/forum/#!topic/mds-city-services/PqqwcxNiPGk
* Agency & Provider: add `missing` status 
  * Issue: https://github.com/openmobilityfoundation/mobility-data-specification/issues/67
  * Provider PR: https://github.com/openmobilityfoundation/mobility-data-specification/pull/443
  * Agency PR: https://github.com/openmobilityfoundation/mobility-data-specification/pull/429
* Agency & provider: add Stops API 
  * Issue: https://github.com/openmobilityfoundation/mobility-data-specification/issues/374
  * Provider PR: https://github.com/openmobilityfoundation/mobility-data-specification/pull/427
  * Agency PR: https://github.com/openmobilityfoundation/mobility-data-specification/pull/430

#### Discussed subjects:

* Agency & Policy: API versioning 
  * Issue: https://github.com/openmobilityfoundation/mobility-data-specification/issues/422 
  * Agency PR: https://github.com/openmobilityfoundation/mobility-data-specification/pull/444

> The versioning specification should be separated from the Provider API in a separate file.
> This file would then be referenced to by the various API specs.
> PRs to be done by [Henri Bourdeau](https://github.com/retzoh/).

* Agency: Autogenerate image documentation https://github.com/openmobilityfoundation/mobility-data-specification/issues/375

> [Mark Maxham](https://github.com/karcass) will investigate how the generation script adapts to the solutions proposed for issue #271. This will let us decide if we move this subject to the 0.5.0 timeframe.