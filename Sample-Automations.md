## Inverter Status Changes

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