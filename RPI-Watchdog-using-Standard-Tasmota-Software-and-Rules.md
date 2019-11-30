
Requirements for the RPI Watchdog:
1) Listens on GPIO0 for periodic pulses (HI->LO), about 4.5 minutes apart.
2) Send out a custom MQTT message at each input pulse.
3) If the next pulse doesn't show up within 5 minutes, trip a relay on GPIO2 for 2 seconds and send a different MQTT message.

Here's how to do that just using the standard Tasmota software and Rules:

Assume the hardware at [WatchDog Hardware](https://github.com/rebel7580/Sonoff-Tasmota-RPI-WatchDog/blob/master/ESP8266%20RPI%20Watchdog%20v2%20sch.pdf).

Configure a Generic module with

```
GPIO0  = switch1  // Input from RPI.
GPIO2  = relay1i  // Relay that it is NC and supplying power to the RPI.

SwitchMode1 = 4   // The switch will send a command when changing to ON.
                  // Nothing happens when changing to OFF
SwitchTopic = 0   // so can use switch event in rules
PulseTime = 20    // relay 2 pulses for 2 sec when turned on
PowerOnState = 0  // make sure relays stay off on power up
StateText3 = CYCLE // indicate switch1 changed
setoption4 on     // return %COMMAND% instead of RESULT
MQTTTopic = WatchDog
```
Rule1:
```
on switch1#state do backlog ruletimer1 300; publish cmnd/WD/POWER WD endon
on rules#timer=1 do power 1 endon
on power#state=1 do event cycle endon
on event#cycle do backlog var5 %var4%; var4 %var3%; var3 %var2%; var2 %var1%; var1 %timestamp%; event wdstat endon
on event#wdstat do publish stat/WatchDog/POWER {"CYCLE":{"W1":"%var1%","W2":"%var2%","W3":"%var3%","W4":"%var4%","W5":"%var5%"}} endon
```
Combined on one line:
```
on switch1#state do backlog ruletimer1 10; publish cmnd/WDtest/POWER CYCLE endon on rules#timer=1 do power 1 endon on power1#state=1 do event cycle endon on event#cycle do backlog var5 %var4%; var4 %var3%; var3 %var2%; var2 %var1%; var1 %timestamp%; event wdstat endon on event#wdstat do publish stat/WatchDog/POWER {"CYCLE":{"W1":"%var1%","W2":"%var2%","W3":"%var3%","W4":"%var4%","W5":"%var5%"}} endon
```
Explanation:
- The first "on" detects the input pulse from the RPI and sets a ruletimer for 5 minutes, then sends an MQTT message to report the pulse. If another pulse comes in before the ruletimer expires, it gets reset to 5 minutes.
- The second "on" responds to the ruletimer expiring (missed an input from the RPI) and turns on power (relay, which momentarily (PulseTime = 20) cuts power to the RPI);
- The third "on" detects the power on and sets an event "cycle". (Doing a "power on" via other means will force a reset cycle. Useful if the RPI is still sending watchdog pulses but otherwise needs a restart.)
- The fourth "on" is the "cycle" event actions. Save the current timestamp, and shift the last two watchdog timeout timestamps in storage, pulse the relay for two seconds to power cycle the RPI, and then set event "wdstat".
- The fifth "on" is the "wdstat" event action which publishes an MQTT message indicating a watchdog timeout, with the last four timeouts in the payload. (This event can be run by itself to report the current list of timeouts. I.e., "cmnd/WatchDog/EVENT wdstat".)


Why use events instead of combining all of that into one backlog? There are two reasons. The foremost is that since vars are evaluated at the beginning of a "on", the watchdog timeout MQTT message would contain the old values of the timestamps, not the new ones. Calling a separate "wdstat" event after the vars are assigned results in the event using the newer values. The "cycle" event split out from the ruletimer timeout "on" is not strictly needed. However, doing so allows a "manual" watchdog timeout to be forced via an MQTT message (cmnd/WatchDog/event cycle), via the web console or via an http command (http://WatchDog-xxxx.local/cm?cmnd=event%20cycle).