With the major 1.0.0 MDS release, a lot of things have changed.  This guide will help you understand some of the more complicated changes since 0.4.1.

## Vehicle States and Events

Major work was done to reconcile the names of statues, vehicle states, and event types across all of MDS (Agency, Provider, Policy), and to capture more possible vehicles states and transitions that previously. 

- **Vehicle event types and reasons in 0.4.1** 
   - A [table showing](https://github.com/openmobilityfoundation/mobility-data-specification/tree/release-0.4.1-patch-1/agency#vehicle-events) the values of `event_type` and `event_type_reason` and possible `status` values, with a state machine diagram below.
- **Vehicle states and events in 1.0.0** 
   - [Vehicle States](https://github.com/openmobilityfoundation/mobility-data-specification/blob/release-1.0.0/general-information.md#vehicle-states) - table of all `vehicle_state` values
   - [Event Types](https://github.com/openmobilityfoundation/mobility-data-specification/blob/release-1.0.0/general-information.md#event-types) - list of all `event_type` values
   - [Vehicle State Events](https://github.com/openmobilityfoundation/mobility-data-specification/blob/release-1.0.0/general-information.md#vehicle-state-events) - combination of `vehicle_state` and `event_type` pairings
   - [State Machine Diagram](https://github.com/openmobilityfoundation/mobility-data-specification/blob/release-1.0.0/general-information.md#state-machine-diagram)

The field `event_type` is now called `vehicle_state`, and `event_type_reason` is now `event_type`. For Agency, `status` is now `vehicle_state`.

### Provider Changes


### Agency Changes
