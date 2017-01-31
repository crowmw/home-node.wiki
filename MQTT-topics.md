#MQTT Topics#
[http://www.hivemq.com/blog/mqtt-essentials-part-5-mqtt-topics-best-practices](http://www.hivemq.com/blog/mqtt-essentials-part-5-mqtt-topics-best-practices)

##onoff/# ##
Swtiches which can be on / off, # - can be switch name.

```
{
   "name":"kitchen", --switch name
   "value":1, --toggle value (0 - off / 1 - on)
}
```

##stat/weather##
Information about temperature and humidity

```
{
   "probe":"kitchen", --probe name
   "temperature":25, --temperature value
   "humidity":35,  --humidity value
   "updated":"2017-01-31 19:11:59"  --measurement date time
}
```