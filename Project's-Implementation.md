# Project’s Implementation

## IoT Device

As already said in the Project's Architecture document, the IoT Device is a ESP-32 development board, powered by a ....V and with different GPIOs (analog and digital).
The sensors are a DHT-11 for temperature and humidity measurements, and a MQ-2 for different gas measurements (CO is used in the project).

The sensors are wired to the IoT Device via breadboard: the DHT-11 uses the GPIO2 digital pin while the MQ2 uses the GPIO36 digital pin, as shown in the wiring diagram below.

Project files are divided as follows:

- `iot_device.ino`: the main sketch file, from which each operation is performed. Hosts the sketch `setup()` and `loop()` functions

- `iot_device.h`: main header files in which global variables, `#define` configuration variables and main functions are declared

- `iot_device_utility.cpp`: files that implements the `iot_device.h` declared funtions. These functions are used by the `iot_device.ino` sketch to perform its tasks

- `coap.h`: COAP protocol header files in which COAP `#define` configurations and functions declarations are stored

- `coap.cpp`: COAP protocol functions implementation

- `mqtt.h`: MQTT protocol header files in which MQTT `#define` configurations and functions declarations are stored

- `mqtt.cpp`: MQTT protocol functions implementation

These files fulfill requirements F1 to F5 and NF1 to NF3.

The data acquisition/communication actions are performed by a single thread. Specification are given in the following sections.

### Data acquisition phase

By requirement F1, the IoT Device must be able to acquire data from the sensors every `SAMPLE_FREQUENCY` seconds. This is done without blocking using a counter in the `loop()` function, that saves the previous data acquisition time and checks with the current time if `SAMPLE_FREQUENCY` seconds have elapsed.

```cpp
void loop()
{
  unsigned long currentMillis = millis();

  if (currentMillis - previousMillis >= SAMPLE_FREQUENCY)
  {
    previousMillis = currentMillis;

    // Get data from sensors

    ...
  }
}
```

`SAMPLE_FREQUENCY` is set to `60` by default.

As suggested in the problem analysis, the [GitHub - adafruit/DHT-sensor-library](https://github.com/adafruit/DHT-sensor-library) and the [GitHub - miguel5612/MQSensorsLib](https://github.com/miguel5612/MQSensorsLib) are used to get the measurements from the DHT-11 and MQ2 sensors respectively. This is done in two functions, respectively `void get_dht_data(DHT_Unified *dht, String *data)` and `float get_mq2_data(MQUnifiedsensor *MQ2, String *data)`. These two functions take measurements from the respective sensors and append them to the data String, passed by reference to them. The mq2 function also returns the gas value, to be used in AQI computations by the `int computeAQI(float gas)` function. The AQI returned by this function is also appended to the data String.

Once all the sensor data are acquired, this phase ends with the task appending the RSSI value to the data String, and calling the void `send_data(String data)` function that starts the data communication phase.

### Data communication phase

As per F2 requirement, data are sent to the Data Proxy with either the COAP or MQTT protocol, depending on the value of the `PROTOCOL` global variable, as suggested by the problem analysis phase:

```bash
0 -> CoAP
1 -> MQTT
```

Indipendently of the protocol, the sent data String is formatted as follows:

```bash
int(DEVICE_ID), String(GPS ->lat,long), float(TEMP), float(HUM), float(GAS), int(AQI), int(RSSI)
```

#### COAP case

In the COAP case, the [GitHub - hirotakaster/CoAP-simple-library](https://github.com/hirotakaster/CoAP-simple-library) is used to perform POST requests to the Data Proxy. Responses from the Data Proxy are collected by the `void callback_response(CoapPacket &packet, IPAddress ip, int port)` callback.

Actually, the used library didn't have a `POST` function implemented, so we adapted one of the available functions to use the  `POST` method:

```cpp
void post(IPAddress dest, int port, char *resource, uint8_t * payload, size_t size)
{
  coap.send(dest, port, resource, COAP_CON, COAP_POST, NULL, 0, payload, size);
}
```

#### MQTT case

In the MQTT case, the [GitHub - knolleary/pubsubclient](https://github.com/knolleary/pubsubclient) is used to connect to the MQTT broker on the Data Proxy machine. The publishing is done on the `/sensor-data` topic, indipendently of the device's `DEVICE_ID`. 

### Configuration change

As per requirement F5 and NF1, NF3, the `SAMPLE_FREQUENCY`, `MIN_GAS_VALUE`, `MAX_GAS_VALUE` and `PROTOCOL` are configurable at runtime by subbing to specific MQTT topics:

- `/devices/{DEVICE_ID}/parameters` for `SAMPLE_FREQUENCY`,`MIN_GAS_VALUE` and `MAX_GAS_VALUE` configuration changes

- `/devices/{DEVICE_ID}/protocol`  for `PROTOCOL` configuration changes

All these variables are global variables defined in the `iot_device.h`.

MQTT has been employed for its intrinsic asynchronicity, so the `void callback(char *topic, byte *payload, unsigned int length)` has been registered to accept configuration changes in the data acquisition idle times (i.e. while waiting for `SAMPLE_FREQUENCY` seconds).

//TODO: maybe insert code lines for conf changes example

### Performance evaluation

Performance evaluation of the COAP and MQTT protocol, during the data communication phase is also put in place by calculating:

- The Packet Delivery Ratio (PDR): as the number of received packets over the sent ones

- The average packets round trip time: as the sum of round trip times delays over the received packets

To do so, different global variables have been declared:

- `long coap_pkt_time`: the time on which the coap request packet has been sent, to calculate the round trip time once the relative response arrives

- `long coap_pkt_delay_tot`:  summation of all the previos round trip times

- `int coap_pkt_sent`: counter of coap request packet sent

- `int coap_pkt_rcv`: counter of coap response packet received

The same variables are also declared for the MQTT protocol in the `iot_device.h` header file.

A performance evaluation is initiated by receiving the number of packets to perform the evaluation with on the `/devices/{DEVICE_ID}/performance/activate` topic. Aggregated result of the evaluation, once perfomed on the received number of packets, are published on the`/devices/{DEVICE_ID}/performance/evaluation` topic.

### Multitasking option

The so far descripted iot_device code is single threaded. Although non blocking because it does not use the `delay()` function, it can happen that the data will be gathered not exactly every `SAMPLE_FREQUENCY` seconds, but some milliseconds after (i.e. if a configuration change or performance evaluation message arrives on the mqtt topics just before the `SAMPLE_FREQUENCY` time limit).

To mitigate this behaviour, a two-task version of the same code is available under the `iot_device_multitask` folder of the project. It leverages the two cores of the ESP-32 board and the [GitHub - FreeRTOS/FreeRTOS-Kernel](https://github.com/FreeRTOS/FreeRTOS-Kernel) (expecially the `tasks` and `queue` libraries) to divide the data acquisition and communication phases and the configuration phase in two tasks each assigned to a dedicated core to be run in parallel:

```cpp
xTaskCreatePinnedToCore(
      data_task,   /* Function to implement the task */
      "Data Task", /* Name of the task */
      1000,        /* Stack size in words */
      NULL,        /* Task input parameter */
      1,           /* Priority of the task */
      &DataTask,   /* Task handle. */
      0);          /* Core where the task should run */

  xTaskCreatePinnedToCore(
      configuration_task,   /* Function to implement the task */
      "Configuration Task", /* Name of the task */
      1000,                 /* Stack size in words */
      NULL,                 /* Task input parameter */
      10,                   /* Task priority*/
      &ConfigurationTask,   /* Task handle. */
      1);                   /* Core where the task should run */
```

The two tasks communicate via 3 Queues:

```cpp
parameter_queue = xQueueCreate(1, 3 * sizeof(int));
protocol_queue = xQueueCreate(1, sizeof(int));
performance_queue = xQueueCreate(1, sizeof(int));
```

For instance, the configuration task, will populate the queues with parameter/procol value changes or with the number of packets to start the performance evaluation and the data task will check on the queues if some new values are present before initiating the acquisition/communication phases. 

```cpp
//CONFIGURATION TASK
char *topic; // In this case topic = "/devices/1/protocol"
if (strcmp(topic, PROTOCOL_TOPIC))
{
    int protocol = atoi((char *) payload);
    xQueueOverwrite(protocol_queue, (void *)&protocol);
    // Save new conf on EEPROM
    EEPROM.put(0, proto);
}
....
....
// DATA TASK
int proto;
if (xQueueReceive(protocol_queue, &proto, (TickType_t)0) == pdTRUE)
{
    PROTOCOL = proto;
}
```

In this code example, a protocol change has arrived in the protocol topic. The configuration task will read the value of the protocol change from the topic and write it in the protocol queue. The Data task will check if a protocol change has been commanded, just before sending the data to the Data Proxy and change its protocol accordingly. The new configuration is also saved permanently on EEPROM, to survive device's faults

## Data Proxy

The Data Proxy logical component, already identified in the Problem Analysis, has been split into two microservices, namely the Configuration microservice and the Data microservice.

![DataProxy Implementation.png](./DataProxy%20Implementation.png)

Project files are divided as follows:

- `configuration-microservice/`: subfolder that stores all the configuration-microservice files
  
  - `index.js`: main Node.js application that implements the microservice
  
  - `Dockerfile`: dockerfile to build the configuration-microservice as a docker image
  
  - `docs/`: documentation folder
    
    - `configuration-microservice-api.yaml`: yaml Swagger UI configuration file. This file can be uploaded to //TODO... to see the REST APIs documentation

- 

These files fulfill requirements F6-F7 and NF4-NF5.

### Configuration microservice

The configuration microservice is delegated to getting configuration/protocol changes requests from the Administration dashboard and publishing them to the mosquitto broker in the Data Proxy machine.

The microservice is developed in Node.js and accepts specific REST APIs from the Administrator dashboard to perform its duties. A comprehensive documentation of the  accepted REST APIs can be found under the folder  `configuration-microservice/docs`. The microservice listens for HTTP `PUT`  requests on port `tcp/3000`, when a REST request arrives, it checks if the request contains at least one parameter value and/or a protocol value, and then publishes the received values on the right topics on the mosquitto broker (e.g. `/devices/{DEVICE_ID}/parameters` for conf. changes, `/devices/{DEVICE_ID}/protocol` for protocol changes).  

### Data microservice

The data microservice is delegated to getting sensor data from the IoT Device and storing them on the InfluxDB.

The microservice is developed in Python and listens to COAP `POST` requests on port `udp/8080` and it is subbed to the `/sensor-data` topic on the mosquitto broker.

### Performance Evaluation

## Data Management System

## Alert/report management

## Data Analytics

## Additional Components

### Outdoor Temperature Component

### Telegram Bot

### Administrator Web Dashboard