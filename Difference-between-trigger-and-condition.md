### trigger – triggers trigger only when certain action is made, for example switch as been pressed
```YAML
  trigger:
    platform: state
    entity_id: binary.pir_living_room
    from: 'off’
    to: 'on'
```

### condition – controls if certain conditions are met, for example, check if time is between 16:00 and 23:00
```YAML
  condition:
    # Prefix the first line of each condition configuration
    # with a '-'' to enter multiple
    - platform: state
      entity_id: switch.living_room_led
      state: 'on'
    - platform: time
      after: '16:00:00'
      before: '23:00:00' 
```
For more info, look https://www.home-assistant.io
