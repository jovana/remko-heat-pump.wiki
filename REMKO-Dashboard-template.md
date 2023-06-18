# REMKO dashboard
Below is the custom dashboard for showing the details of the REMKO heat pump information.

### Requirements:
- The custom:button-card from https://github.com/custom-cards/button-card
- The custom:text-divider-row from https://github.com/iantrich/text-divider-row

Copy the below code into a dashboard YAML editor.

```yaml
title: REMKO Dashboard
views:
  - path: default_view
    title: Home
    cards:
      - type: vertical-stack
        cards:
          - text: Cooling Home
            type: custom:text-divider-row
          - square: false
            columns: 3
            type: grid
            cards:
              - type: custom:button-card
                aspect_ratio: 1.2/1
                color_type: icon
                icon: mdi:snowflake
                name: Cooling BG
                entity: input_boolean.<NAME>
                state:
                  - color: rgb(69, 139, 116)
                    value: 'on'
                  - color: rgb(200,0,0)
                    icon: mdi:snowflake-off
                    name: Cooling BG - Off
                    value: 'off'
              - type: custom:button-card
                aspect_ratio: 1.2/1
                color_type: icon
                icon: mdi:snowflake
                name: Cooling Above
                entity: input_boolean.<NAME>
                state:
                  - color: rgb(69, 139, 116)
                    value: 'on'
                  - color: rgb(200,0,0)
                    icon: mdi:snowflake-off
                    name: Cooling Above - Off
                    value: 'off'
              - type: custom:button-card
                aspect_ratio: 1.2/1
                color_type: icon
                icon: mdi:snowflake
                name: Cooling Attic
                entity: input_boolean.<NAME>
                state:
                  - color: rgb(69, 139, 116)
                    value: 'on'
                  - color: rgb(200,0,0)
                    icon: mdi:snowflake-off
                    name: Cooling Attic - Off
                    value: 'off'
          - text: Heating Home
            type: custom:text-divider-row
          - square: false
            columns: 3
            type: grid
            cards:
              - type: custom:button-card
                aspect_ratio: 1.2/1
                color_type: icon
                icon: mdi:radiator
                name: Heating BG
                entity: input_boolean.<NAME>
                state:
                  - color: rgb(69, 139, 116)
                    value: 'on'
                  - color: rgb(200,0,0)
                    icon: mdi:radiator-off
                    name: Heating BG - Off
                    value: 'off'
              - type: custom:button-card
                aspect_ratio: 1.2/1
                color_type: icon
                icon: mdi:radiator
                name: Heating Above
                entity: input_boolean.<NAME>
                state:
                  - color: rgb(69, 139, 116)
                    value: 'on'
                  - color: rgb(200,0,0)
                    icon: mdi:radiator-off
                    name: Heating Above - Off
                    value: 'off'
              - type: custom:button-card
                aspect_ratio: 1.2/1
                color_type: icon
                icon: mdi:radiator
                name: Heating Attic
                entity: input_boolean.<NAME>
                state:
                  - color: rgb(69, 139, 116)
                    value: 'on'
                  - color: rgb(200,0,0)
                    icon: mdi:radiator-off
                    name: Heating Attic - Off
                    value: 'off'
      - type: gauge
        entity: sensor.remko_current_watertank_temperature
        needle: true
        severity:
          green: 30
          yellow: 30
          red: 60
        max: 100
        name: Watertank
      - type: gauge
        entity: sensor.remko_power_consumption
        min: 0
        needle: true
        severity:
          green: 0
          yellow: 1500
          red: 6500
        name: Heatpump power
        max: 13000
      - type: entities
        entities:
          - entity: sensor.remko_current_status_heating
            secondary_info: last-changed
            icon: mdi:heat-pump-outline
          - entity: sensor.remko_current_heating_circuit_temperature
          - entity: input_boolean.remko_heating
            secondary_info: last-changed
            state:
              - value: 'On'
                color: green
              - value: 'Off'
                color: red
        title: REMKO Room climate status
        state_color: false
      - type: entities
        entities:
          - entity: sensor.remko_current_operating_status
            secondary_info: last-changed
            icon: mdi:run
          - entity: sensor.remko_power_consumption
            icon: mdi:lightning-bolt
          - entity: sensor.remko_current_heating_water_temperature
          - entity: sensor.remko_current_outside_temperature
        title: REMKO Heatpump status
        state_color: false
      - type: entities
        entities:
          - entity: sensor.remko_current_status_hot_water
            icon: mdi:water
            secondary_info: last-changed
          - entity: sensor.remko_requested_watertank_temperature
            secondary_info: last-changed
          - entity: sensor.remko_current_watertank_temperature
          - entity: input_boolean.remko_dhw_status
            secondary_info: last-changed
            state:
              - value: 'On'
                color: green
              - value: 'Off'
                color: red
        title: REMKO Hotwater status
        state_color: false
```