## A Simple Octopus Saving Session Dashboard - I may create a separate HA integration if popular

The below example will create a simple dashboard to charge your battery between set hours and discharge whenever the `Octopus Saving Session` starts.

- Add the following time sensors onto your `configuration.yaml`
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

### - Let's focus on items needed for `CHARGING` and `DISCHARGING`:

- Helpers

![image](https://github.com/alienatedsec/solis-ha-modbus-cloud/assets/73167064/f76b9b2f-1899-4dee-96d3-7aa363aeddd1)

![image](https://github.com/alienatedsec/solis-ha-modbus-cloud/assets/73167064/93b54343-f4f6-44df-b600-9716fb96b98e)

- Automations

`Battery Charge Automation` - it turns `input_boolean.battery_charge` ON at specific time defined in `input_datetime.battery_charging_start`

```
alias: Battery Charge Automation
description: ""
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

TBC

