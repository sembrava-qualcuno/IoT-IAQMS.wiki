# Project’s Architecture

## Problem Analysis

### IoT Device-Sensors communication

The sensors will be physically attached to the IoT Device digital pins. Since the IoT Device is an ESP-32 board, the development will be carried out in C++ language; specifically, the [GitHub - adafruit/DHT-sensor-library](https://github.com/adafruit/DHT-sensor-library) will be used to read values from the DHT11 temperature and humidity sensor, and the [GitHub - miguel5612/MQSensorsLib](https://github.com/miguel5612/MQSensorsLib) will be used to read values from the MQ-2 sensor.

### Runtime parameters change

Requirement F5 says that the `SAMPLE_FREQUENCY`, `MIN_GAS_VALUE` and `MAX_GAS_VALUE` parameters must be configurable at runtime. The actual ways to do this will be explored later in this document, but it is recommended to permanently store the current values of these parameters on both the IoT Device and Data Proxy, to avoid desynch of parameters between them if one of them should fail and reboot, thus achieving fault tolerance. 

For the IoT Device, these values could be stored in the EEPROM memory (how to actually save the values is an implementation matter and will be decided in the Project Implementation phase). For the Data Proxy, the values could be stored in a file on persistent storage.

This problem express the need of a new non-functional requirement that goes as follows:

- NF12: the IoT Device  must be able to persistently store the `SAMPLE_FREQUENCY`, `MIN_GAS_VALUE` and `MAX_GAS_VALUE` parameters in its EEPROM to be fault tolerant. The Data Proxy should do the same in a file.

How to implement the parameter change, is independent on the messaging protocol used for data communication (as per NF3). 

### IoT Device-Data Proxy communication

The IoT Device must be able to communicate with the Data Proxy via a WiFi link, as per requirements F1 and F2. To do so, considering that the device is an ESP-32 development board that has a 2.4GHz WiFi antenna already embedded, we only need to use the "WiFi.h" library to manage the WiFi link and performance/configuration details.

As per the application layer communication protocols, requirements F2 and NF1 say that we have to use at least two between the HTTP, CoAP and MQTT protocols, and that the current protocol should be configurable. For every protocol, it should be considered both the case in which the IoT Device acts as the client and in which the Data Proxy acts as the client. Hereby a description of these protocols and their features/problems considering our requirements is given (actual choice of which protocol to use is an implementation matter).

#### HTTP case

Since it is a unicast protocol, it requires the client, who initiates the communication with the first request, to know the position (IP) of the server. In our case, this can be achieved by both statically determining the IP of the server (both if the server is the IoT Device or the Data Proxy), or by utilizing a low cost discovery protocol, as mDNS, if the devices are local to the same local network ([Multicast DNS - Wikipedia](https://en.wikipedia.org/wiki/Multicast_DNS)).

##### IoT Device as a Client

If the IoT Device acts as a client, it must manage data acquisition/data communication cycles. For this problem, it seems best that the device immediatelly sends the data to the proxy after acquiring them and computing the AQI. One problem arises: since the write to socket task is blocking, and sending an HTTP request will wait for a response for a number of seconds before giving up, the ESP-32 could block in this task and miss the next data acquisition phase. This can be avoided by using the `select` C primitive or by using the two cores of the ESP-32 in parallel.

##### Data Proxy as a Client

If the Data Proxy acts as a client, it should wait for the IoT Device to have fresh data before polling them through an HTTP request. Some sort of synchronization should be in use. A simple way to achieve this, is to set a `SAMPLE_FREQUENCY+1` parameter, which is the time that the Data Proxy has to wait between requests to have fresh and not repeated values.

#### CoAP case

Observer mode for the CoAP protocol is not supported on the ESP-32 device, so the protocol should be used as a plain HTTP-like request-response protocol. Even in this case, some sort of discovery protocol is needed by the client to know the IP of the server (or it can be statically configured).

The rest of the discussion will be simply identical to that made for HTTP, unless for the fact that CoAP is an asynchronous protocol, so the request and the relative response can be exchanged in separate connections and sessions. Thus, the blocking problem found for the IoT Device is not present here.

#### MQTT case

For the MQTT case, there is no point as defining the two devices as Server or Client. Instead, one could argue on the position of the message broker, essential component of the MQTT architecture. As the IoT device is a constrained device, it is better to place the broker locally to the Data Proxy.  As in the other cases, the location (IP) of the broker could be statically configured, as well as discovered by the devices dinamically.

In this case, the IoT Device will play the role of message producer, while the Data Proxy will be the message consumer.

#### Runtime protocol change

As per the configurable parameters, it should be noted that also the communication protocol currently in use could be saved in persistent storage by both the IoT Device and Data Proxy to ensure fault tolerance. The protocol can be saved in a file in the Data Proxy persistent storage, storing the name of the protocol. As per the IoT Device, one can think of a more efficient way to store this information in the EEPROM. Some examples are hereby presented but the choice is an implementation matter:

```bash
 # Proposal n1: use bit encoding (HTTP and CoAP case)
 0 -> HTTP
 1 -> CoAP
 # or (CoAP and MQTT case)
 0 -> CoAP
 1 -> MQTT 
 # and so on 
```

This problem express the need of a new non-functional requirement that goes as follows:

- NF13: the IoT Device must be able to persistently store the current protocol in use in its EEPROM to be fault tolerant. The Data Proxy should do the same in a file.

Moreover, as said in the Runtime parameter change section, the protocol in use for this configuration is also independent from the messaging protocol used in the data communication. Due to the importance of the synchronization of this information on both devices, we deem important to use some kind of reliable communication of this configuration change: one could use the CoAP protocol for its being lightweight and leveraging its possibility to send "CONFIRMABLE" messages, which are messages that have to be acknowledged from the other end, and so are also resent if the message is not confirmed on time. One should note that the same can be achieved by HTTP, thanks to the underlying reliable transport protocol, but this application protocol is a bit heavier than CoAP.
The option to use MQTT for this feature seems the most scalable one, as the IoT Device could subscribe to a configuration channel, in which the Data Proxy will send configuration data to a specific topic for that specific device to change protocol/parameters. Of course, this should have a higher quality of service, as this messages are important for the sake of synchronization of both the client and the server.

## Data Management System

The Data Management System is composed by an Influx Database and a Grafana web dashboard, both located on the same machine as the Data Proxy.

#### Data Proxy-Influx DB communication

Once the data proxy has obtained fresh data from the IoT Device, it has to store them as a time series in the Influx DB. To do so, developer APIs are available for the most important programming languages available, thus the Data Proxy-Influx DB communication will not constrain the choice of what programming language to use in order to develop the Data Proxy (the choice is left to the implementation phase). 

To be consistent with the NF5 requirement, data from the Data Proxy to the Influx DB should be saved as follows:

```bash
'measurement,deviceid=1, position="41.40338, 2.17403", temp=25, hum=60, gas=1, AQI=0, RSSI=-34'
```

Where deviceid and position are influx tags, and all the other keys are related to field values.

#### Influx DB-Grafana integration

Once the data is loaded onto the Influx Database, it must be also shown to the user by using a Grafana Web dashboard. Conveniently, Grafana ships with built-in support for InfluxDB. The plugin is already installed in Grafana.

#### Alert management

As per requirement F8, an alert should be raised if the AQI values surpassess 1. This can be done in both Influx or Grafana.

##### Alert with Influx

There is no straightforward method to fire an alarm in Influx and then visualize it in Grafana, as the alert should be sent to an url via an HTTP request. Moreover, letting Influx take care of alerting will violate the Single Responsibility Principle, for which Influx should be only concerned with the data storage.

##### Alert with Grafana

Grafana has a simple way to generate alerts from input data and visualize it separately in the dashboard under the alert tab as well as on the respective panel on the dashboard. It is also very easy to send the alert to a notification endpoint ( i.e. a Telegram Bot for F20 ). 

### Data Analytics

The use of the Facebook Prophet library is advised as it has a great integration with the InfluxDB time series database, and it is a simple, easy to configure tool that ensures good forecasting with little effort from the developers.

### Additional Components

#### Outdoor temperature

There are many libraries that can be used to retrieve the outdoor temperature from Open API Weather by the IoT device's position (e.g. the meteo-stat Python library https://github.com/meteostat/meteostat-python ). This process can be carried out by another service on the same machine (Outdoor Temperature Component) of the data proxy or by the data proxy itself.

The OTC should also be able to save the average of the new outdoor temperature data in the DMS, by storing it in the Influx DB. Also grafana should be able to show this in a separate graph.

#### Web dashboard

The admin dashboard should let the administrator add a new device by simply entering its ID in a form. We suppose that the ID is unique in the system for the sake of simplicity. The dashboard should also let the administrator configure the IoT devices configurable parameters. This can be achieved by sending a HTTP request (in the form of a REST API) to the Data Proxy, that subsequentially will initiate the configuration change mechanism with the IoT Device. To show the IoT Device's position on a map on the admin dashboard, the position will be provided by the and shown in a web frame using one of the available open API for map management (e.g. Google Maps open API). To let the administrator access the grafana dashboard, a simple URL link will suffice.

## Logical Architecture

Considering the conducted problem analisys, we decided to implement the following logical architecture.

<img src="./Project%20Architecture.png" title="" alt="Project Architecture.png" data-align="center">

In the image, the IoT device will play the role of the client for data communication, using the CoAP protocol, due to its being lightweight, and the data being less important than the parameter/protocol change, so an unreliable transport protocol is preferred for its speed. We preferred to give the role of the client to the IoT device because it is the one to know when it has fresh data to send, unlike the Data Proxy which would have to "guess" when to make a request and hope that the IoT Device has just finished the data acquisition phase. The second chosen protocol for data communication is MQTT, for which the IoT device will play the part of message producer and the Data Proxy of message consumer. The parameter change will be performed via MQTT, and will be initiated by the Data Proxy, thus the IoT device will be playing a subscriber role.