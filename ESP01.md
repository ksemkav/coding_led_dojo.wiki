# Some useful info about ESP-01

## Pinouts for ESP-01
![image](https://user-images.githubusercontent.com/12181700/153605584-2f64c8e9-b9c3-4534-aa21-54ad149eed4e.png)

## How to connect to TTL for flashing

![image](https://user-images.githubusercontent.com/12181700/153605975-62de3a65-75df-412f-9fa6-bafb2009ecbe.png)

## How to start the board after flashing. 

Connecting of 3.3V  and GND is not enough! CH_EN must always be pulled up, otherwise the chip simply does nothing that's why it is called "Chip Enable".