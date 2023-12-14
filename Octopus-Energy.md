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

### - Let's focus on items needed for `CHARGING` first:

- Helpers

![image](https://github.com/alienatedsec/solis-ha-modbus-cloud/assets/73167064/f76b9b2f-1899-4dee-96d3-7aa363aeddd1)

![image](https://github.com/alienatedsec/solis-ha-modbus-cloud/assets/73167064/93b54343-f4f6-44df-b600-9716fb96b98e)

- Automations

`Charge Automation ON`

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
....... TBC

