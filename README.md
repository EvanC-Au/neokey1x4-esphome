# NeoKey 1x4 Component for ESPHome

Adds support to ESPHome for Adafruit's NeoKey 1x4 I2C keyswitch/LED module (https://www.adafruit.com/product/4980)

Presents as 4 RGB lights and 4 buttons, all of which can optionally be made internal only.

Found in the ***add-neokey1x4*** branch of my esphome repo fork at:  
https://github.com/EvanC-Au/esphome/tree/add-neokey1x4/esphome/components/neokey1x4

Mostly vibe coded with Claude but LGTM 🤷‍♂️

## Basic usage 

### Load the external component
```yaml
external_components:
  - source:
      type: git
      url: https://github.com/EvanC-Au/esphome/
      ref: add-neokey1x4
    components: [neokey1x4]
```

### Initialise the module
```yaml
i2c:
  sda: ${sda_pin}
  scl: ${scl_pin}

neokey1x4:
  # All of the following are optional
  id: neokey1                   # Needed if using more than one
  interrupt_pin: ${int_pin}     # A good idea if running on battery
  address: 0x30                 # Defaults to 0x30
```

If you have more than one module, set them up as follows:
```yaml
neokey1x4:
  - id: neokey1                   
    interrupt_pin: ${int_pin1}   # Must be different per-module - omit if you can't do that
    address: 0x30             
  - id: neokey2               
    interrupt_pin: ${int_pin2} 
    address: 0x31         
```


### Create the sensors and lights
Add as many as you're using. All the standard esphome options can be used.
```yaml
binary_sensor:
  - platform: neokey1x4
    neokey1x4_id: neokey1
    channel: 0                  # Channels 0-3 for each module
    name: Key A

light:
  - platform: neokey1x4
    neokey1x4_id: neokey1
    channel: 0
    id: led_a
    name: LED A
    default_transition_length: 0s
    restore_mode: ALWAYS_OFF
```
