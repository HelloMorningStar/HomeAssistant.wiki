嘿嘿！  
### 1，需要在sensor栏显示的内容配置举例：     
如果需要显示小米空气净化器的一些数据，例如空气质量，温度，湿度等。需要打开states，去entity找到小米空气净化器fan.kong_qi_jing_hua_qi 这个后面会用到。仔细研究以下例子，今后需要在sensor显示的内容都是这样调用的。
<pre>sensor:
<font color="#06989A">  # Weather prediction</font>
<font color="#06989A">#  - platform: yr</font>
<font color="#06989A">#    name: Weather</font>
<font color="#06989A">#    forecast: 24</font>
<font color="#06989A">#    monitored_conditions:</font>
<font color="#06989A">#     - symbol</font>
<font color="#06989A">#     - temperature </font>
<font color="#06989A">#     - precipitation </font>
<font color="#06989A">#     - windSpeed </font>
<font color="#06989A">#     - pressure </font>
<font color="#06989A">#     - windDirection </font>
<font color="#06989A">#     - humidity</font>

  - platform: darksky
    api_key: dccedf7c6933a6776bce175a14f75ccd
<font color="#06989A">    # 监测内容，可选</font>
    monitored_conditions:
      - summary
<font color="#06989A">#        - precip_type    </font>
<font color="#06989A">#        - precip_intensity    </font>
<font color="#06989A">#        - precip_probability    </font>
      - temperature
      - apparent_temperature
<font color="#06989A">#        - dew_point    </font>
<font color="#06989A">#        - wind_speed    </font>
<font color="#06989A">#        - wind_bearing    </font>
<font color="#06989A">#        - cloud_cover    </font>
<font color="#06989A">#        - humidity    </font>
<font color="#06989A">#        - pressure    </font>
<font color="#06989A">#        - visibility    </font>
<font color="#06989A">#        - ozone    </font>
<font color="#06989A">#        - minutely_summary    </font>
<font color="#06989A">#        - hourly_summary    </font>
<font color="#06989A">#      - daily_summary    </font>
<font color="#06989A">#      - temperature_max  </font>
<font color="#06989A">#      - temperature_min    </font>
<font color="#06989A">#        - apparent_temperature_max    </font>
<font color="#06989A">#        - apparent_temperature_min    </font>
<font color="#06989A">#        - precip_intensity_max    </font>
<font color="#06989A">#        - uv_index    </font>
<font color="#06989A">    #单位，可选，默认 auto</font>
<font color="#06989A">#    units: auto</font>
<font color="#06989A">    #数据更新时间间隔，默认 2 分钟</font>
<font color="#06989A">#    update_interval：00:02   </font>
  - platform: template
    sensors:
      airpurifier_aqi:
        friendly_name: 客厅空气质量
        value_template: &apos;{{ states.fan.kong_qi_jing_hua_qi.attributes.aqi }}&apos;
        unit_of_measurement: &apos;idx&apos;
      airpurifier_temp:
        friendly_name: 客厅温度
        value_template: &apos;{{ states.fan.kong_qi_jing_hua_qi.attributes.temperature }}&apos;
        unit_of_measurement: &apos;C&apos;
      airpurifier_humidity:
        friendly_name: 客厅湿度
        value_template: &apos;{{ states.fan.kong_qi_jing_hua_qi.attributes.humidity }}&apos;
        unit_of_measurement: &apos;%&apos;
</pre>    
  
### 2，得加快学习进度了，自动化配置学习：      
[automation](https://www.home-assistant.io/getting-started/automation/)
安例子配置很简单，但是自动化马上有一个问题要学习，如何对设备进行分组？特别是像小米网关下面的设备，比如switch在configuration.yaml中没有（自动发现的设备），怎么设置分组呢？  
按照以下实例：  
<pre>group:
  living_room:
    - light.gateway_light_286c0788b4c4
    - switch.wall_switch_158d00013f83df

automation:
  alias: Turn on the lights when the sun sets
  hide_entity: false
  trigger:
    platform: sun
    event: sunset
<font color="#06989A">#    offset: &quot;-01:00:00&quot;</font>
  condition:
    condition: state
    entity_id: group.all_devices
    state: &apos;home&apos;
  action:
    service: homeassistant.turn_on
    entity_id: group.living_room
</pre>