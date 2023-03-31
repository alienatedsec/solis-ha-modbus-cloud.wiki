## Inverter Status Changes

The below is useful if there is no Solis Cloud connectivity and you want to be informed about all alarms raised by the inverter.

```
alias: Inverter Status
description: ""
trigger:
  - platform: state
    entity_id:
      - sensor.solislan_inverter_status
    from: Generating
  - platform: state
    entity_id:
      - sensor.solislan_inverter_status
    to: Generating
condition: []
action:
  - service: telegram_bot.send_message
    data:
      title: INVERTER STATUS CHANGED
      message: Inverter status is {{ states ('sensor.solislan_inverter_status') }}
mode: single
```