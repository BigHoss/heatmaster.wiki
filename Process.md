![Heating Distribution](https://github.com/BigHoss/heatmaster/blob/master/materials/heating_distribution.jpg)


# Stages

## Raspberry Pi (Raspbian)
The Raspberry Pi is the server of the whole installation.

### Services/applications:
* HomeKit Bridge
* MQTT Broker
* Calculation + Trigger + Reporting Module (.Net Core)
* Temperature sensing - to control the fan of the rack where it's mounted

### Additional parts
* DS18B20

## ESP-01 (Arduino)
Temperature & Humidity sensing

### Services/applications:
* MQTT Client

### Additional parts
* DHT22

##ESP-12 (Arduino)
Temperature sensing of the supply pipe, control of the 4 valves

###Services/applications:
* MQTT Client

### Additional parts
* DS18B20
* MOSFETS
* 24VDC Valves
