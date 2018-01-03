# Raspberry to Arduino protocol
## Objetive: 
* Actuator control
* Easy
* Status monitoring
* Safe
## Commands & Answers
Main command is a time value and relay requested activation, after this time all relay will go to disconnected status. That is a number of seconds and a string of desired relay status, these values are joined by a special character ";".


For instance, the cmd `010;1100` is asking for activation for 1st and 2nd relay for 10 seconds.

* Set relay status
````
cmd: TTT;RRRR
ans: TTT;RRRR
````
* Get relay status
````
cmd: STATUS
ans: TTT;RRRR

cmd: S
ans: TTT;RRRR
````
