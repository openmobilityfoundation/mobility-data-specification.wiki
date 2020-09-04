### Web Conference, 2020.09.03 (City Services WG)

* Every other week call at 11am PT / 2pm ET

### Conference Call Info

https://zoom.us/j/671331832

Meeting ID: **671 331 832**

One tap mobile:

- +19294362866,,671331832# US

Dial by phone:

- +1 929 436 2866 (US) 

[Find your local number](https://zoom.us/u/aeJWJsuC2b)

## **Attendees**
_Add your own name, link, and organization during call_

- [Henri Bourdeau](https://github.com/retzoh), Blue Systems
- [Michael Schnuerle](https://github.com/schnuerle/), OMF
- [Kegan Maher](https://github.com/thekaveman)
- [Mark Maxham](https://github.com/karcass), E&A / LADOT
- Jascha Franklin-Hodge
- about 25 attendees

## **Agenda**

See minutes from [Provider WG meeting](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2020.08.27-(Provider-Services-WG)#minutes) last week.

1. New items
   - Self driving vehicle, off trip movement, delivery bots [#521](https://github.com/openmobilityfoundation/mobility-data-specification/issues/521)
1. 1.1.0 items ([Release Plan](https://github.com/openmobilityfoundation/governance/wiki/Release-1.1.0))
   - Metrics: [Catalog](https://github.com/openmobilityfoundation/mobility-data-specification/issues/569#issuecomment-684026574) of known city reporting requirements, street-segment metrics #[556](https://github.com/openmobilityfoundation/mobility-data-specification/issues/556)
   - Currently at end of proposal phase and starting implementation and coding according to [release process](https://github.com/openmobilityfoundation/governance/blob/main/technical/ReleaseGuidelines.md#schedule)
   - Geography API [#498](https://github.com/openmobilityfoundation/mobility-data-specification/pull/498) - will be proposed soon since so much else is dependent on it.
   - `Recommended` rule type [#557](https://github.com/openmobilityfoundation/mobility-data-specification/issues/557)
   - Policy-driven events [#480](https://github.com/openmobilityfoundation/mobility-data-specification/issues/480)
   - Policy Schema #[573](https://github.com/openmobilityfoundation/mobility-data-specification/issues/573)
1. Still time for new ideas/proposals for your city/company in [Github](https://github.com/openmobilityfoundation/mobility-data-specification/issues).  

## **Minutes**
Notes and or transcript of the call with presentation, document, GitHub links and calls to action.

- Self Driving Vehicles #521
   - Example: Repositioning scooters for maintenance
   - Moving 1-2 blocks in San Jose now, could be much longer and pull cargo, delivery
   - Could apply to any vehicle moving on its own.
   - Add trip type or trip purpose as a field? (delivery, rebalance, cargo, etc).
   - Atlanta - likes the idea, good to be broad, can cover drones too
   - Blue Systems can speak to their case with Kiwi bots in San Jose. 
   - Henri will create a new issue for delivery bots (keep this issue for off trip movement discussion)
   - Would need to add a new vehicle type
- Jurisdictions #492 - need to be added in as part of 1.1.0 release plan 
- Metrics
   - note list of existing city use cases compiled as a comment on the issue. Add more.
   - Street segments #556
      - blue system has uses for it.  E&A looked at it but it's a big discussion. 
      - What is a street segment, how to work with linear referencing?
      - welcome comments and data model discussions.
- Rule Options 
   - agreed to add a field at policy level to enumerate as required/recommended/optional
   - What to call that field? Enforcement, stipulation, rigor, condition, provision?
   - 
- Policy Schema #473
   - use the issue to discuss null or omit optional fields
   - Support for both in 1.1, pick one to support in 2.0