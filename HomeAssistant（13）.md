# auto slide curtain with dooya sunflower moto   
## 1, install auto slide curtain rail and sunflower moto   
cost: 320RMB (about 42.59 us dollar) incloud 3.5m one slide rail and one sunflower moto kt320e and 433MHz remoter.   
## 2, the first method is use 4lines dry connector ADBC by esp01 with 2 relay to control auto curtain  
 
![](https://github.com/HelloMorningStar/add_pic/blob/master/Skype_Picture_2019_10_14T08_49_15_820Z.jpeg)
![](https://github.com/HelloMorningStar/add_pic/blob/master/Skype_Picture_2019_10_14T08_48_51_710Z.jpeg)
    
### 1) prepare 1 esp01s/ 2 relays/ 1 switch input 220v and output 5.0v power supply   
`sudo gedit configuration.yaml`   make a boolean switch
<pre>
input_boolean:
  curtain1:
    name: (关/开)窗帘 #（close/open curtain）
    initial: off
</pre>   
`sudo gedit automations.yaml` #use boolean values as a trigger for closing or opening curtain  
<pre>
#automation:
  - alias: close curtain
    initial_state: true
    hide_entity: true
    trigger:
      - platform: state
        entity_id: input_boolean.curtain1
        from: 'on'
        to: 'off'
    action:
      - service: script.master_room_curtain1_close
        entity_id: input_boolean.curtain1
  - alias: open curtain
    initial_state: true
    hide_entity: true
    trigger:
      - platform: state
        entity_id: input_boolean.curtain1
        from: 'off'
        to: 'on'
    action:
      - service: script.master_room_curtain1_open
        entity_id: input_boolean.curtain1
</pre>    
`sudo gedit scripts.yaml` #script actions    
<pre>
master_room_curtain1_open:
  sequence:
    - service: homeassistant.turn_off
      entity_id: 'switch.sonoff'
    - service: homeassistant.turn_on
      entity_id: 'switch.sonoff2_4'
master_room_curtain1_close:
  sequence:
    - service: homeassistant.turn_off
      entity_id: 'switch.sonoff2_4'
    - service: homeassistant.turn_on
      entity_id: 'switch.sonoff'
</pre>    
last, in the homeassistant -> overview -> configura UI    
add entity input_boolean.curtain1    
now, we can control auto curtain close or open in homeassistant and homekit   
## 3, the 2nd method is use RF433 transmit and receive to control dooya kt320e moto  
install rpi on raspberry https://pypi.org/project/rpi-rf/    
