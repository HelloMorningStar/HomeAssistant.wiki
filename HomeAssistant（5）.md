## 1, floorplan  
纪念一下当前的界面  
![](https://github.com/HelloMorningStar/add_pic/blob/master/Screenshot%20from%202019-04-16%2021-22-26.png)  
  
准备花点时间改变一下，画出房型图    

## 2, 吸尘器充电检测以及定时关闭电源保护电池  
Whirlpool WVC-L1496Y说明书要求充电4小时拔下充电器，我考虑利用智能插座根据功率的变化自动定时切断电源。  
利用automation  
(trigger)    if socket get power is not zero, will trigger for 4 hours   
(condition)  ?:   
(action)     Turn the gateway lights red     

automation:  
  trigger:  
    platform: state  
    entity_id: device_tracker.paulus, device_tracker.anne_therese  
    # Optional  
    from: 'not_home'  
    # Optional  
    to: 'home'  

    # If given, will trigger when state has been the to state for X time.  
    for: '01:10:05'  


