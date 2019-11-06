## 1, need two homeassistant servers if you can't access to your https homeassistant server through your ipad  
1) https server is just serive for your location service and use ios homeassistant APP control from outside   
2) usually http server used at home and you can cotrol it through homekit if you are staying outside  
3) two servers can backup for each other(manual backup), and you can try to program new functions in one server can't affect your autohome    
  
## 2, planning two servers    
1) http server   
`sudo gedit configuration.yaml`      
open homekit in http server
<pre>   
discovery:
  ignore:
    - yeelight
#    - xiaomi_gw
#    - homekit
  enable:
    - homekit
    - xiaomi_gw  
</pre>
use include_entities:(these are old exclude_entities, I think that use include_entities is more efficient)   
<pre>  
homekit:
  filter:
    include_domains:
#      - sensor.xiaomi_ap_aqi
#      - sensor.xiaomi_ap_humid
    exclude_entities:
      - person.android
      - remote.bei_wo_shi_yao_kong_qi
      - switch.sonoff2_catcat_nose
      - climate.aqara_air_conditioning_companion
      - climate.xiaomi_air_conditioning_companion
      - device_tracker.iphone
      - sensor.dark_sky_apparent_temperature
      - binary_sensor.sonoff_curtain_button1
#      - sensor.morningstar_battery_level
#      - sensor.morningstar_battery_state
      - device_tracker.mstulip_ipad
      - device_tracker.ipad
      - automation.power_state_on_ha_start_up
      - remote.zhu_wo_yao_kong_qi
      - script.xiaomi_air_conditioner_power_off
      - script.xiaomi_air_conditioner_power_on
      - script.xiaomi_air_conditioner_power_off_cooler
      - script.xiaomi_air_conditioner_power_on_cooler
      - script.xiaomi_air_conditioner_power_off_wind
      - script.xiaomi_air_conditioner_power_on_wind
      - script.xiaomi_air_conditioner_power_off_heater
      - script.xiaomi_air_conditioner_power_on_heater
      - script.xiaomi_air_conditioner_turn_on_sleep_in_heater
      - script.xiaomi_air_conditioner_turn_on_sleep_in_cooler
      - script.xiaomi_air_conditioner_turn_on_ea_in_heater
      - script.xiaomi_air_conditioner_turn_off_sleep_in_heater
      - script.xiaomi_air_conditioner_turn_off_sleep_in_cooler
      - script.xiaomi_air_conditioner_turn_off_ea_in_heater
      - script.timer_off1
      - script.timed_switch1
      - script.timer_off2
      - script.timed_switch2
      - script.timer_off3
      - script.timed_switch3
      - script.master_room_curtain1_close
      - script.master_room_curtain1_open
      - automation.north_room_lamp_auto_turn_on_off
      - automation.north_room_lamp_auto_turn_on_off_in_day_with_lights_sensor
      - automation.turn_on_the_lamp_when_human_body_sensor_detect_somebody_in_kitchen
      - automation.turn_off_input_boolean_light1
      - automation.turn_on_input_boolean_light1
      - automation.turn_on_livingroom_night_light
      - automation.xiaomi_ap_get_mode
      - automation.xiaomi_ap_set_mode
      - automation.xiaomi_socket_in_use
      - automation.xiaomi_socket_not_in_use
      - automation.turn_on_the_ac1_cooler
      - automation.turn_off_the_ac1_cooler
      - automation.turn_on_the_ac1_wind
      - automation.turn_off_the_ac1_wind
      - automation.turn_on_the_ac1_heater
      - automation.turn_on_the_ac1_dehumidifier
      - automation.turn_off_the_ac1_heater
      - automation.turn_off_the_ac1_dehumidifier
      - automation.turn_on_the_workspace_lights_when_open_the_kitchen_door
      - automation.turn_on_the_lights_when_the_sun_sets
      - automation.turn_on_the_lamp_when_open_the_bath_room_door_of_the_guest
      - automation.turn_off_livingroom_night_light
      - automation.turn_off_the_lamp_15_minutes_after_close_the_bath_room_door
      - automation.turn_off_the_lamp_45_minutes_after_close_the_kitchen_room_door
      - automation.kitchen_hood_auto_turn_on_off
      - automation.close_curtain
      - automation.open_curtain  
      - automation.bedroom_cover1    
      - sensor.sonoff_dht11_humidity
      - sensor.sonoff_dht11_temperature
      - switch.sonoff_kitchen_socket
      - switch.sonoff2_2
      - switch.sonoff2_3
      - switch.sonoff2
      - input_boolean.airconditioner1 #主卧空调dehumidifier开关
      - input_boolean.airconditioner1_wind #主卧空调wind开关
      - input_boolean.airconditioner1_heater #主卧空调heater开关
      - input_boolean.airconditioner1_cooler ##主卧空调cooler开关
      - input_boolean.curtain1 #open or close curtain
      - switch.sonoff_3 #厨房顶部，原电饭煲可改为厨房顶灯
      - switch.shu_zhuo_dian_yuan      
      - switch.wall_switch_left_158d0002234aaf
      - switch.wall_switch_right_158d0002234aaf
      - switch.sonoff
      - switch.sonoff2_4
      - cover.mqtt_cover    
</pre>  