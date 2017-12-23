# Raspberry to Arduino protocol
## Objetive: 
* Actuator control
* Easy
* Status monitoring
* Safe
## Commands & Answers
* Ping & Pong
````     
cmd: PING
ans: PONG
````
* Set relay status
````
cmd: TTT;RRRR
aws: TTT;RRRR
````
* Get relay status
````
cmd: STATUS
ans: TTT;RRRR
````
