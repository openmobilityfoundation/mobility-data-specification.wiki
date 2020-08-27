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


Previous _old_ (0.4.1) `event_type` and `event_type_reason` values used in Provider and their _new_ (1.0.0) `vehicle_state` and `event_type` values.

|	event_type _(old)_	|	event_type_reason _(old)_	|	vehicle_state _(new)_	|	event_type _(new)_	|
|---|---|---|---|
|	available	|	service_start	|	available	|	**unspecified**	|
|	available	|	service_start	|	available	|	**battery_charged**	|
|	available	|	service_start	|	available	|	**on_hours**	|
|	available	|	rebalance_drop_off	|	available	|	**provider_drop_off**	|
|	available	|	maintenance_drop_off	|	available	|	**maintenance**	|
|	available	|	agency_drop_off	|	available	|	agency_drop_off	|
|	available	|	user_drop_off	|	available	|	**trip_end**	|
|	reserved	|	user_pick_up	|	reserved	|	**reservation_start**	|
|	unavailable	|	low_battery	|	**non_operational**	|	**battery_low**	|
|	unavailable	|	maintenance	|	**non_operational**	|	maintenance	|
|	removed	|	service_end	|	removed	|	** off_hours**	|
|	removed	|	rebalance_pick_up	|	removed	|	rebalance_pick_up	|
|	removed	|	maintenance_pick_up	|	removed	|	maintenance_pick_up	|
|	removed	|	agency_pick_up	|	removed	|	agency_pick_up	|

Items in **bold** indicate a changed value.

Note this chart does not include **new** values created for 1.0.0, only every 0.4.1 value and its updated value.  

Note `available`,`service_start` now has 3 possible value for use: `unspecified`, `battery_charged`, and `on_hours`. The others have a 1:1 correlation.

### Agency Changes
