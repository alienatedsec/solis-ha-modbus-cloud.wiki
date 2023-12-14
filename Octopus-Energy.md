## A Simple Octopus Saving Session Dashboard

I may create a separate HA integration if popular.

The below example will create a simple dashboard to charge your battery between set hours and discharge whenever the `Octopus Saving Session` starts.
It's worth highlighting that when you export, you need to disable your iBoost and Eddi devices. The below automation does not account for that.

* Add the following time sensors onto your `configuration.yaml`.
```
input_datetime:
  octopus_saving_session_start:
    name: Octopus Saving Session Start
    has_date: false
    has_time: true
  octopus_saving_session_stop:
    name: Octopus Saving Session Stop
    has_date: false
    has_time: true
  battery_charging_start:
    name: Battery Charging Start
    has_date: false
    has_time: true
  battery_charging_stop:
    name: Battery Charging Stop
    has_date: false
    has_time: true
```

Reboot your Home Assistant

The inverter settings are switched to `Backup/Reserve` when charging and `Timed Charge/Discharge` when discharging. It uses several helpers, and a few automations to function independently.

### Items needed for `CHARGING`:

- Helpers

![image](https://github.com/alienatedsec/solis-ha-modbus-cloud/assets/73167064/f76b9b2f-1899-4dee-96d3-7aa363aeddd1)

* Automations'

`Battery Charge Automation` - it turns `input_boolean.battery_charge` ON at specific time defined in `input_datetime.battery_charging_start`

```
alias: Battery Charge Automation
description: "
trigger:
  - platform: template
    value_template: >-
      {{ states('sensor.time') ==
      (states.input_datetime.battery_charging_start.attributes.timestamp | int |
      timestamp_custom('%H:%M', False)) }}
condition: []
action:
  - service: input_boolean.turn_on
    data: {}
    target:
      entity_id: input_boolean.battery_charge
mode: single
```

`Charge Automation ON` - it changes the mode on the inverter to `Backup/Reserve` where the `Backup SoC` is set at `100`.

```
alias: Charge Automation ON
description: Sets the Battery to charge from the grid.
trigger:
  - platform: state
    entity_id:
      - input_boolean.battery_charge
    from: "off"
    to: "on"
condition: []
action:
  - if:
      - condition: device
        device_id: [your inverter device id]
        domain: select
        entity_id: [your inverter entity id]
        type: selected_option
        option: Backup/Reserve
    then: []
    else:
      - device_id: [your inverter device id]
        domain: select
        entity_id: [your inverter entity id]
        type: select_option
        option: Backup/Reserve
mode: single
```

`Charge Automation OFF` - it changes the mode on the inverter to `Timed Charge/Discharge` and disables the automation `Battery Charge Automation`

```
alias: Charge Automation OFF
description: >-
  Sets the Battery to Not Discharge to the grid. 
trigger:
  - platform: state
    entity_id:
      - input_boolean.battery_charge
    from: "on"
    to: "off"
condition: []
action:
  - if:
      - condition: device
        device_id: [your inverter device id]
        domain: select
        entity_id: [your inverter entity id]
        type: selected_option
        option: Backup/Reserve
    then:
      - device_id: [your inverter device id]
        domain: select
        entity_id: [your inverter entity id]
        type: select_option
        option: Timed Charge/Discharge
  - if:
      - condition: state
        entity_id: automation.battery_charge_automation
        state: "on"
    then:
      - service: automation.turn_off
        data:
          stop_actions: false
        target:
          entity_id: automation.battery_charge_automation
mode: single
```

`Battery Charge Cut off` - it stops charging at the specific time defined in `input_datetime.battery_charging_stop`

```
alias: Battery Charge Cut off
description: Stops battery charging at 16:00 with battery charging enabled
trigger:
  - platform: template
    value_template: >-
      {{ states('sensor.time') ==
      (states.input_datetime.battery_charging_stop.attributes.timestamp | int |
      timestamp_custom('%H:%M', False)) }}
condition:
  - condition: state
    entity_id: input_boolean.battery_charge
    state: "on"
action:
  - service: input_boolean.turn_off
    data: {}
    target:
      entity_id: input_boolean.battery_charge
mode: single
```

### Items needed for `DISCHARGING`:

- Helpers

![image](https://github.com/alienatedsec/solis-ha-modbus-cloud/assets/73167064/93b54343-f4f6-44df-b600-9716fb96b98e)

- Automations' 

`Octopus Saving Session` - it turns `input_boolean.battery_discharge` ON at specific time defined in `input_datetime.octopus_saving_session_start`

```
alias: Octopus Saving Session
description: ""
trigger:
  - platform: template
    value_template: >-
      {{ states('sensor.time') ==
      (states.input_datetime.octopus_saving_session_start.attributes.timestamp |
      int | timestamp_custom('%H:%M', False)) }}
action:
  - service: input_boolean.turn_on
    data: {}
    target:
      entity_id: input_boolean.battery_discharge
```

`Discharge Automation ON` - it sets the inverter's mode to `Timed Charge/Discharge` - 15:59 (Start) - 18:59 (Stop) - `solislan` is my inverter's sensor entity id (name) in the SolaX integration.

```
alias: Discharge Automation ON
description: >-
  Sets the Battery to Discharge to the grid between 15:59 and 18:59
trigger:
  - platform: state
    entity_id:
      - input_boolean.battery_discharge
    from: "off"
    to: "on"
condition: []
action:
  - parallel:
      - service: number.set_value
        data:
          value: "15"
        target:
          entity_id: number.solislan_timed_discharge_start_hours
      - service: number.set_value
        data:
          value: "59"
        target:
          entity_id: number.solislan_timed_discharge_start_minutes
      - service: number.set_value
        data:
          value: "18"
        target:
          entity_id: number.solislan_timed_discharge_end_hours
      - service: number.set_value
        data:
          value: "59"
        target:
          entity_id: number.solislan_timed_discharge_end_minutes
  - delay:
      hours: 0
      minutes: 0
      seconds: 2
      milliseconds: 0
  - service: button.press
    data: {}
    target:
      entity_id:
        - button.solislan_update_charge_discharge_times
  - if:
      - condition: device
        device_id: [your inverter device id]
        domain: select
        entity_id: [your inverter entity id]
        type: selected_option
        option: Timed Charge/Discharge
    then: []
    else:
      - device_id: [your inverter device id]
        domain: select
        entity_id: [your inverter entity id]
        type: select_option
        option: Timed Charge/Discharge
mode: single
```

`Discharge Automation OFF` - It sets `Timed Charge/Discharge` to 15:59 (Start) - 15:59 (Stop) and turns OFF the `Octopus Saving Session` automation.

```
alias: Discharge Automation OFF
description: >-
  Sets the Battery to Not Discharge to the grid.  Both Solax discharge values
  set to 15:59
trigger:
  - platform: state
    entity_id:
      - input_boolean.battery_discharge
    from: "on"
    to: "off"
condition: []
action:
  - parallel:
      - service: number.set_value
        data:
          value: "15"
        target:
          entity_id: number.solislan_timed_discharge_start_hours
      - service: number.set_value
        data:
          value: "59"
        target:
          entity_id: number.solislan_timed_discharge_start_minutes
      - service: number.set_value
        data:
          value: "15"
        target:
          entity_id: number.solislan_timed_discharge_end_hours
      - service: number.set_value
        data:
          value: "59"
        target:
          entity_id: number.solislan_timed_discharge_end_minutes
  - delay:
      hours: 0
      minutes: 0
      seconds: 2
      milliseconds: 0
  - service: button.press
    data: {}
    target:
      entity_id:
        - button.solislan_update_charge_discharge_times
  - if:
      - condition: state
        entity_id: automation.octopus_saving_session
        state: "on"
    then:
      - service: automation.turn_off
        data:
          stop_actions: false
        target:
          entity_id: automation.octopus_saving_session
mode: single
```

`Battery Discharge Cut Off` - Stops battery discharge when the battery hits 30% or at the time defined in `input_datetime.octopus_saving_session_stop`.

```
alias: Battery Discharge Cut Off
description: >-
  Stops battery discharging if the remaining SoC drops to 30% or at a specific time, whichever comes first, and if the battery discharging is enabled
trigger:
  - platform: state
    entity_id:
      - sensor.solislan_battery_soc
    from: "31"
    to: "30"
  - platform: template
    value_template: >-
      {{ states('sensor.time') ==
      (states.input_datetime.octopus_saving_session_stop.attributes.timestamp |
      int | timestamp_custom('%H:%M', False)) }}
condition:
  - condition: state
    entity_id: input_boolean.battery_discharge
    state: "on"
action:
  - service: input_boolean.turn_off
    data: {}
    target:
      entity_id: input_boolean.battery_discharge
mode: single
```

### `Dashboard`:

```
title: Octopus Saving Session Time
type: entities
show_header_toggle: false
entities:
  - entity: automation.octopus_saving_session
  - entity: sensor.time
    name: Current Time
  - entity: input_datetime.octopus_saving_session_start
    name: Start Automation At
  - entity: input_datetime.octopus_saving_session_stop
  - entity: automation.battery_charge_automation
  - entity: input_datetime.battery_charging_start
  - entity: input_datetime.battery_charging_stop
```

![image](https://github.com/alienatedsec/solis-ha-modbus-cloud/assets/73167064/471552a5-aa2c-4222-8bb4-f4a626e931de)

