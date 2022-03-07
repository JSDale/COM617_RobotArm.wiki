## Bluetooth
### PyBluez
The library pybluez and an apt package called libbluetooth-dev can be used on a pi to listen for Bluetooth connections. A simple guide to using it can be found [here](https://geektechstuff.com/2020/06/01/python-and-bluetooth-part-1-scanning-for-devices-and-services-python/). The GitHub repo for this library can be found [here](https://github.com/pybluez/pybluez)

## Wi-Fi
### Messaging services
#### About
There are many different message brokers to use for communication over Wi-Fi, however for this project I would suggest the use of MQTT as it is lightweight does not require a dedicated machine to act as a broker server, unlike RabbitMQ. It is also supported on both Kotlin and Python. A example of MQTT for python can be found [here](https://pypi.org/project/paho-mqtt/). An example of MQTT on Kotlin can be found [here](https://www.emqx.com/en/blog/android-connects-mqtt-using-kotlin).

#### Limitations
- The pi will have to be connected to the local network at setup time, which could prove to be too technical as the pi is headless.