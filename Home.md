# Configuration

## Code Examples:

### myhome.yaml
```
f454:
  mac: 'XX:XX:XX:XX:XX:XX'
  climate:
    zona_1:
      zone: '1'
      name: Sala
      heat: True
      cool: True
      standalone: True
      manufacturer: BTicino
      model: BNTH
    zona_2:
      zone: '2'
      name: Camera 1
      heat: True
      cool: True
      standalone: True
      manufacturer: BTicino
      model: BNTH
    zona_3:
      zone: '3'
      name: Camera 2
      heat: True
      cool: True
      standalone: True
      manufacturer: BTicino
      model: BNTH
    zona_4:
      zone: '4'
      name: Camera Matrimoniale
      heat: True
      cool: True
      standalone: True
      manufacturer: BTicino
      model: BNTH
    zona_5:
      zone: '5'
      name: Bagno
      heat: True
      cool: True
      standalone: True
      manufacturer: BTicino
      model: BNTH
    zona_6:
      zone: '6'
      name: Bagnetto
      heat: True
      cool: True
      standalone: True
      manufacturer: BTicino
      model: BNTH
```
### VMC Lovelace card:
```
type: tile
entity: climate.vmc_sensor
name: Stato VMC
icon: mdi:air-filter
color: red
show_entity_picture: true
state_content:
  - state
  - last-changed
tap_action:
  action: more-info
```