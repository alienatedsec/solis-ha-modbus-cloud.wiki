## Charging/Discharging - Positive/Negative Battery Values

```
sensor:
  - platform: template
    sensors:
      solislan_battery_power_display:
        friendly_name: "SolisLAN Battery Power Display"
        unit_of_measurement: "W"
        value_template: >
          {% if states('sensor.solislan_battery_input_energy')|float > 0 %}
            +{{ states('sensor.solislan_battery_input_energy') }}
          {% elif states('sensor.solislan_battery_output_energy')|float > 0 %}
            -{{ states('sensor.solislan_battery_output_energy') }}
          {% else %}
            0
          {% endif %}
        icon_template: >
          {% if states('sensor.solislan_battery_input_energy')|float > 0 %}
            mdi:battery-plus
          {% elif states('sensor.solislan_battery_output_energy')|float > 0 %}
            mdi:battery-minus
          {% else %}
            mdi:battery-unknown
          {% endif %}
```
![image](https://github.com/alienatedsec/solis-ha-modbus-cloud/assets/73167064/986f03ad-fc12-4c01-9c46-16042b5b01ff)

