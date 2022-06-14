# Project’s Implementation

## IoT Device

As already said in the Project's Architecture document, the IoT Device is a ESP-32 development board with different GPIOs (analog and digital).
The sensors are a DHT-11 for temperature and humidity measurements, and a MQ-2 for different gas measurements (CO is used in the project).

The sensors are wired to the IoT Device via breadboard: the DHT-11 uses the GPIO2 digital pin while the MQ2 uses the GPIO36 digital pin, as shown in the wiring diagram below.![ESP32-DOIT-DEVKIT-V1-Board-Pinout-36-GPIOs-updated.png](./ESP32-DOIT-DEVKIT-V1-Board-Pinout-36-GPIOs-updated.png)

Project files are divided as follows:

- `iot_device.ino`: the main sketch file, from which each operation is performed. Hosts the sketch `setup()` and `loop()` functions

- `iot_device.h`: main header files in which global variables, `#define` configuration variables and main functions are declared

- `iot_device_utility.cpp`: files that implements the `iot_device.h` declared funtions. These functions are used by the `iot_device.ino` sketch to perform its tasks

- `coap.h`: COAP protocol header files in which COAP `#define` configurations and functions declarations are stored. Also, hardcoded IP address and port of the COAP  server are present.

- `coap.cpp`: COAP protocol functions implementation

- `mqtt.h`: MQTT protocol header files in which MQTT `#define` configurations and functions declarations are stored. Also, harcoded hostname and port of the MQTT broker are present.

- `mqtt.cpp`: MQTT protocol functions implementation

- `StringTokenizer.h.c`: stores utility functions for string tokenizing

These files fulfill requirements F1 to F5 and NF1 to NF3 and NF8-NF9.

The data acquisition/communication actions are performed by a single thread. Specification are given in the following sections.

### Data acquisition phase

By requirement F1, the IoT Device must be able to acquire data from the sensors every `SAMPLE_FREQUENCY` seconds. This is done without blocking using a counter in the `loop()` function, that saves the previous data acquisition time and checks with the current time if `SAMPLE_FREQUENCY` seconds have elapsed.

```cpp
void loop()
{
  unsigned long currentMillis = millis();

  if (currentMillis - previousMillis >= SAMPLE_FREQUENCY * 1000)
  {
    previousMillis = currentMillis;

    // Get data from sensors
    [...]

  }
}
```

`SAMPLE_FREQUENCY` is set to `60` by default.

As suggested in the problem analysis, the [GitHub - adafruit/DHT-sensor-library](https://github.com/adafruit/DHT-sensor-library) and the [GitHub - miguel5612/MQSensorsLib](https://github.com/miguel5612/MQSensorsLib) are used to get the measurements from the DHT-11 and MQ2 sensors respectively. This is done in two functions, respectively `void get_dht_data(DHT_Unified *dht, String *data)` and `float get_mq2_data(MQUnifiedsensor *MQ2, String *data)`. These two functions take measurements from the respective sensors and append them to the data String, passed by reference to them. The mq2 function also returns the gas value, to be used in AQI computations by the `int computeAQI(float gas)` function. The AQI returned by this function is also appended to the data String.

Once all the sensor data are acquired, this phase ends with the task appending the RSSI value to the data String, and calling the `void send_data(String data)` function that starts the data communication phase.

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

AQI calculations are sent only after the first 5 measurements, as it needs to calculate the average of the last 5 data to work.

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

MQTT has been employed for its intrinsic asynchronicity, so the `void callback(char *topic, byte *payload, unsigned int length)` has been registered to accept configuration changes in the data acquisition idle times (i.e. while waiting for `SAMPLE_FREQUENCY` seconds). The publishing employs QoS 1.

```cpp
void callback(char *topic, byte *payload, unsigned int length)
{
    payload[length] = '\0';
    String topicString = String(topic);
    String payloadString = String((char*)payload);

    Serial.print("Message arrived - topic [");
    Serial.print(topicString);
    Serial.println("] ");
    Serial.print("payload: [");
    Serial.print(payloadString);
    Serial.println("]");

    if(topicString == PARAMETERS_TOPIC)
    {
        Parameters p;
        StringTokenizer tokens(payloadString, ",");

        String token = tokens.nextToken();
        if(token != " ") 
            SAMPLE_FREQUENCY = token.toInt();
        token = tokens.nextToken();
        if(token != " ") 
            MIN_GAS_VALUE = token.toInt();
        token = tokens.nextToken();
        if(token != " ") 
            MAX_GAS_VALUE = token.toInt();

        p.sample_frequency = SAMPLE_FREQUENCY;
        p.min_gas_value = MIN_GAS_VALUE;
        p.max_gas_value = MAX_GAS_VALUE;
        EEPROM.put(sizeof(int), p);
        EEPROM.commit();
    }
    else if(topicString == PROTOCOL_TOPIC)
    {
        Serial.println("Switch protocol");
        PROTOCOL = atoi((char *) payload);
        int protocol = PROTOCOL;
        EEPROM.put(0, protocol);
        EEPROM.commit();
    }
```

To fulfill requirement NF13, the iot_device will store all these configuration, once changed, in its EEPROM, to implement some sort of fault tolerance and read these values at every reboot:

```cpp
void get_conf_eeprom()
{
  Parameters p;
  int proto = PROTOCOL;
  // Empty EEPROM, initialize with default values
  if(EEPROM.read(0) == 255)
  {
    Serial.println("Empty EEPROM, initialize with default values");
    EEPROM.put(0, proto);

    p.sample_frequency = SAMPLE_FREQUENCY;
    p.min_gas_value = MIN_GAS_VALUE;
    p.max_gas_value = MAX_GAS_VALUE;
    EEPROM.put(sizeof(int), p);
    EEPROM.commit();
  }
  else
  {
    EEPROM.get(0, proto);
    PROTOCOL = proto;
    EEPROM.get(sizeof(int), p);
    SAMPLE_FREQUENCY = p.sample_frequency;
    MIN_GAS_VALUE = p.min_gas_value;
    MAX_GAS_VALUE = p.max_gas_value;
    Serial.println("Got conf from EEPROM:");
    Serial.print("SAMPLE_FREQUENCY: "); Serial.println(SAMPLE_FREQUENCY);
    Serial.print("MIN_GAS_VALUE: "); Serial.println(MIN_GAS_VALUE);
    Serial.print("MAX_GAS_VALUE: "); Serial.println(MAX_GAS_VALUE);
    Serial.print("PROTOCOL: "); Serial.println(PROTOCOL);
  }
}
```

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

For the CoAP case, the `pkt_time` is calculated right before sending the CoAP request. The RTT is calculated in the response callback, and addedd to the `pkt_delay_tot`; also, the `pkt_rcv` counter is updated.

```cpp
// Request sending phase
if(performance_eval)
    coap_pkt_time = millis(); 
post(COAP_SERVER, COAP_PORT, COAP_RESOURCE, (uint8_t *) payload, strlen(payload));
if(performance_eval)
    coap_pkt_sent++;

[...]

// Response callback
if(PERFORMANCE_EVAL != 0)
{
    long pkt_RTT = millis() - coap_pkt_time;
    coap_pkt_delay_tot += pkt_RTT;
    coap_pkt_rcv++;
    Serial.print("Packet RTT: "); Serial.println(pkt_RTT);
}
```

For the MQTT case, the `pkt_time` is calculated right before publishing data on the `sensor-data` topic. Then, the publishers subsribes to the same topic it has published into, to verify that the data are actuyally sent and received by the broker. Once the message arrives, the subscription callback fires. The RTT is calculated in the callback, and addedd to the `pkt_delay_tot`; also, the `pkt_rcv` counter is updated. 

```cpp
// Subscription callback
if(PERFORMANCE_EVAL != 0)
{
    long pkt_RTT = millis() - mqtt_pkt_time;
    mqtt_pkt_delay_tot += pkt_RTT;
    mqtt_pkt_rcv++;
    Serial.println("[MQTT Packet arrived to broker]");
    Serial.print("Packet RTT: "); Serial.println(pkt_RTT);
}
```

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

For instance, the configuration task, will populate the queues with parameter/protocol value changes or with the number of packets to start the performance evaluation and the data task will check on the queues if some new values are present before initiating the acquisition/communication phases. 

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

[...]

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
    
    - `configuration-microservice-api.yaml`: yaml configuration file. This file describes the REST APIs that the configuration-microservice will respond to. The file format is useful to the Swagger UI service, that will render the documentation in html.
    - `swagger-ui/`: folder containing the swagger UI service on the local machine. Open the `REST-APIdocs.html` file in a browser to see the html render of the documentation.

- `data-microservice/`: subfolder that stores all the data-microservice files
  
  - `data-microservice.py`: main Python3 script that implements the microservice.
  
  - `Dockerfile`: dockerfile to build the data-microservice as a docker image
  
  - `requirements.txt`: python modules and their versions needed for the right configuration of the microservice. Used  by the Dockerfile to let pip know what modules to install. To install locally, create a python virtual environment with `python3 -m venv .venv/`, then activate it `source .venv/bin/activate.sh` and finally `pip install -r requirements.txt`

- `conf/`: folder storing the configuration files for the mosquitto MQTT broker

- `data/configuration-microservice.env`: environment variables for the data/configuration microservices to be injected in the respective docker containers

- `docker-compose.yml`: docker deployment file. It pulls the latest microservice and mosquitto images from DockerHub and run the respective containers.

These files fulfill requirements F6-F7 and NF4-NF5-NF8-NF9.

### Configuration microservice

The configuration microservice is delegated to getting configuration/protocol changes requests from the Administration dashboard and publishing them to the mosquitto broker in the Data Proxy machine.

The microservice is developed in Node.js, using the express module for Web backend capabilities and accepts specific REST APIs from the Administrator dashboard to perform its duties. A comprehensive documentation of the  accepted REST APIs can be found under the folder  `configuration-microservice/docs`. The microservice listens for HTTP `PUT`  requests on port `tcp/3000`, when a REST request arrives, it checks if the request contains at least one parameter value and/or a protocol value, and then publishes the received values on the right topics on the mosquitto broker (e.g. `/devices/{DEVICE_ID}/parameters` for conf. changes, `/devices/{DEVICE_ID}/protocol` for protocol changes).  

```js
app.put('/devices/:deviceId', (req, res) => {
    const deviceId = req.params.deviceId
    const parameters = req.body
    var validParameters = false
    var resultParameters = {}

    // Check if there is the sample frequency and if it is positive
    if(typeof parameters.sampleFrequency != 'undefined') {
        if(parameters.sampleFrequency <= 0)
            res.status(400).json(apiErrorNegative)
        else {
            validParameters = true
            resultParameters.sampleFrequency = parameters.sampleFrequency
        }
    }

    // Check if there is the min gas value and if it is not negative
    if(typeof parameters.minGasValue != 'undefined') {
        if(parameters.minGasValue < 0)
            res.status(400).json(apiErrorNegative)
        else {
            validParameters = true
            resultParameters.minGasValue = parameters.minGasValue
        }
    }

    // Check if there is the max gas value and if it is not negative
    if(typeof parameters.maxGasValue != 'undefined') {
        if(parameters.maxGasValue < 0)
            res.status(400).json(apiErrorNegative)
        else {
            validParameters = true
            resultParameters.maxGasValue = parameters.maxGasValue
        }
    }

    if(validParameters) // At least one parameter is valid
        mqttClient.publish(`/devices/${deviceId}/parameters`, encodeParameters(resultParameters), {"qos":1});

    // Check if there is the protocol and if it is a supported protocol
    if(typeof parameters.protocol != 'undefined') {
        if(!(parameters.protocol in supportedProtocols))
            res.status(400).json(apiErrorProtocol)
        else {
            validParameters = true;
            mqttClient.publish(`/devices/${deviceId}/protocol`, String(supportedProtocols[parameters.protocol]), {"qos":1})
        }
    }
```

### Data microservice

The data microservice is delegated to getting sensor data from the IoT Device and storing them on the InfluxDB.

The microservice is developed in Python and listens to COAP `POST` requests on port `udp/8080` and it is subbed to the `/sensor-data` topic on the mosquitto broker.

It acts as both a COAP server and a MQTT subscriber, on separate threads, to accept iot_device sensor data on both protocol at any time, as per requirement NF4; this also prevents us from storing the protocol in use in a file as suggested in requirement NF13. Once data arrives, it parses it to see if data are complete and not corrupted, in which case are discarded. If data are valid, they are sent to InfluxDB on the DMS machine. As per requirement NF5, data are sent as an Influx Point as values, except from the device id and GPS information, which are set as tags:

```python
measurement : str # The data from the sensors
data_list = measurement.split(",")

# Data parsing
[...]

p = influxdb_client.Point("IoT-Device").tag("device_id", int(data_list[0])).tag("GPS", str(data_list[1])+","+str(data_list[2])).field(
            "temp", float(data_list[3])).field("hum", float(data_list[4])).field("gas", float(data_list[5])).field("RSSI", int(data_list[7]))
    print("Influx record: ", p)
    write_api.write(bucket=bucket, org=org, record=p)
    print("Data successfully sent to Influx")
```

### Performance Evaluation

Outside the `Data Proxy ` folder, the `Performance Evaluation` folder holds the python script `performance-evaluation.py` that starts a possible performance evaluation on the IoT Device and collects the results once it ended. The script comes with different arguments to be called with:

- `-d` or `-- deviceID`: device id to start the performance evaluation on. (Default: 1)

- `-n` or `--npackets`: the number of packets to be used in the evaluation (Default: 20)

- `--host`: the MQTT broker ip address/ hostname (Default, for Docker use: mosquitto)

Once called, it publishes the specified number of packets on the MQTT `/devices/{DEVICE_ID}/performance/activate` topic and waits for performance evaluation result on the MQTT `/devices/{DEVICE_ID}/performance/evaluation` topic.

## Data Management System

The Data Management System is logically composed by the InfluxDB, the Grafana dashboard, Data Analytics script and reporting Telegram Bot (which will be discussed later on), but are phisically deployed in the same machine of the Data Proxy.

Project files are divided as follows:

- `config/`: InfluxDB instance configuration folder. Stores default Influx org, url and administrator token.

- `data/`: InfluxDB instance data folder. Stores a local copy of the data, along with other useful configuration explained below
  
  - `influxd.bolt`: db that stores influx metadata such as Users, Buckets, API Tokens and so on.

- `provisioning/`: grafana folder that contains configurations to be provided to the grafana folder at startup to auto configure some features
  
  - `dashboards/`: contains a yaml file that configure what dashboards have to be on your grafana instance
  
  - `datasources/`: contains a yaml file that automatically creates specified datasources with all the needed config parameters (in our case, the influxdb url and API token to correctly access in read mode all the buckets)
  
  - `IoT_AQMS/`: contains a yaml file that specifies how to build up the system dashboard
  
  - `notifiers/`: sets up the notification endpoints

These files fulfill requirements F8-F9 and NF6.

### InfluxDB

The Influx time series Database has been configured to store data using  3 different buckets:

- `sensor-data`: bucket in which the data-microservice stores data coming from the sensors through the IoT Device. The data-microservice has write permissions, while the Outdoor Temperature Component, Data Analytics, Telegram Bot and grafana dashboard have read permissions on the bucket.

- `data-analytics`: bucket in which forecasted values are stored. Data Analytics script has write permissions, while grafana has read permissions on it.

- `outdoor-temperature-data`: bucket in which the Outdoor temperature Component stores data gathered from the external OpenAPI Weather serivice. The OTC has write permissions, while grafana has read permissions on it.

Of course, appropriate API tokens are generated to give read/write permissions to the project components as described before.

### Grafana

The grafana web dashboard is configured to fulfill all the given requirements. The dashboard holds a graph for every data measured by the sensors, along with an AQI and RSSI graph as well. Finally, a graph holding the Average outdoor temperature data at the location of the IoT device is added. Moreover, the Temperature, Humidity and Gas graphs also have the forecasted values shown. 

An alert is shown on the AQI graph by the grafana dashboard once the AQI value gets higher than 0. The alert status is shown both with a heart icon next to the "AQI" graph title (green heart: all is well, red broken heart: alert fired), as well as on the graph with a vertical dotted line that indicates the point in time in which the alert has been fired. The alert has been configured using the built-in alert utility of grafana.

![dashboard.png](./dashboard.png)

## Data Analytics

The data analytics is a python script that also can be built as a Docker image. The deployment is actually paired with the one of the DMS, so calling the docker compose script will also spawn up a data analytics container.

The actual forecasting is made with the help of the Prophet module. The script begins by fetching some data from the `sensor-data` bucket in the Influx DB, to train the prophet model. The data interval to fetch is configurable using environmental varibles, with the default interval that spans from the current time to 30 days prior. These data are provided to the prophet module, to train it. Then, the actual forecasting is performed. The result is written on the `data-analytics` bucket in the Influx DB. The process repeats three times, once per measurement to forecast (i.e. temperature, humidity, gas concentration).

The script actually spawns up a daemon, which repeats the process every minute by default. The number of minutes to wait is configurable, as the number of points to forecast per run, defaulting to 1. So the default actually tries to forecast 1 point of data of the next minute.

### Performance Evaluation

We used the diagnostics prophet modules to perform the Mean Squared Error computation for our chosen forecasting algorithm. The script that starts the forecasted algorythm assessment is  `Data Analytics/mse.py`. It uses the prophet cross validation function to load a set of actual data and perform a forecast using different parameters (i.e. the size of the forecast horizon, of the initial training period and the spacing between cutoff dates). The output of this function is a dataframe that is sent as an input to the performance metrics prophet funtion that performs different metrics computation over the actual and forecasted data, of which we are intereseted in the MSE. The output of the performance metrics (only MSE) is saved on a file. A sample can be found at `Data Analytics/performance.txt`

## Additional Components

### Outdoor Temperature Component

The outdoor temperature component is a separate component that runs in the Data Proxy machine. To do so, it leverages the `meteostat` python module, an openAPI wheater service that takes measurement from different stations from around the world.

To get the Iot Device GPS coordinates, the component firstly queries the `sensor-data` Influx DB bucket for these information. Once the longitude and latitude are acquired, they are passed to the meteostat module to find the nearest wheater station. Once found, measurement from that wheater station are fetched every hour. The returned value is an average of the temperature calculated at every minute of that hour.

The component runs as a daemon that, every hour, fetches new data of the past hour from the station and writes them in the `outdoor-temperature-data` bucket in the InfluxDB.

```python
def fetch_and_send():
    gps_list = gps.split(",") # gps got from InluxDB
    latitude = float(gps_list[0])
    longitude = float(gps_list[1])

    # Getting last hour hourly values for the chosen locality
    print("Getting last hour outdoor temperature value through meteostat")
    data = meteostat.Hourly(meteostat.Point(latitude, longitude),
                  datetime.datetime.now() - datetime.timedelta(hours=1), datetime.datetime.now(), timezone="Europe/Rome").fetch()
    print("Sending fetched data to influxdb")
    print(data)
    send_otc_data(data)


schedule.every().hour.do(fetch_and_send)
```

This component fulfills requirement F16 to F19.

### Telegram Bot

A telegram bot has been developed to take care of the periodic reporting and alerting. The telegram bot will send an average of the three measurement to a telegram every mintue. The average is calculated on measurement of the last day. How often to send averages is configurable with environment variables. The Telegram Bot can also be called on command, by clicking the average button on Telegram. It also checks every 10 seconds if the system is in alert state: to do so, it stores the value of the last received AQI, if the current AQI rises from 0 to 1 or 2, it sends an alarm. If it stays that way, no alarm is raised, to avoid an overflow of alarms.

```python
def main():
    application = Application.builder().token(bot_token).build()
    job_queue = application.job_queue

    job_queue.run_repeating(callback_minute, interval=bot_interval_averages, first=10) # Get measurement averages every bot_interval_averages minutes 

    job_queue.run_repeating(get_AQI, interval=bot_interval_alert, first=10) # Check for AQI status every bot_interval_alert seconds

    average_handler = CommandHandler('averages', get_average_command) # Add an handler for the averages button
    application.add_handler(average_handler)

    application.run_polling()
```

The bot is also spawned as a Docker container with the DMS docker compose. It fulfills requirement F20.

### Administrator Web Dashboard

The optional administrator web dashboard has been implemented using Node.js and the express module for Web/REST APIs backend, as well as static html and javascript files.

Project files are divided as follows:

- `public/`: subfolder that stores public site resources
  
  - `app.js`: javascript front-end utility functions
  
  - `index.html`: homepage that shows all available devices and let the administrator add new ones
  
  - `device.html`: page template for single device information such as map position and grafana dashboard link

- `docs/`: subfolder that holds the documentation for the REST APIs that the component can answer to
  
  - `configuration-microservice-api.yaml`: yaml configuration file. This file describes the REST APIs that the configuration-microservice will respond to. The file format is useful to the Swagger UI service, that will render the documentation in html.
  
  - `swagger-ui/`: folder containing the swagger UI service on the local machine. Open the `REST-APIdocs.html` file in a browser to see the html render of the documentation.

- `index.js`: main Node.js application that implements the backend: accepts REST API calls from the front-end and triggers device information fetching from InfluxDB.

- `Dockerfile`: dockerfile to build the administration dashboard as a docker image

- `docker-compose.yml`: docker deployment file. It pulls the latest dashboard image from DockerHub and run the respective container.

These files fulfill requirements F21-F24.

#### Front End

The front end is simply divided into two html templates. The `homepage.html` holds the list of  available devices to inspect. Furthermore, it hosts a simple form that allows the administrator to insert a new Device Id, to add a new device to the dashboard.  

![homepage.png](./homepage.png)

Every device comes with a "Show Device Info" button, that switches the view to a new page, the `device.html` page. This page will show further information for the chosen device, as the location on a map, and a link to the grafana dashboard which shows its measurements. A form to change the device's parameters and data communication protocol is also present.

![devices.png](D:\Uni\Magistrale\II%20Anno\II%20Semestre\IoT\Progetto\IoT-IAQMS.wiki\devices.png)



The map has been implemented by leveraging the [Leaflet](https://leafletjs.com/) js library: an open-source JavaScript library for interactive maps. The shown map is centered on the GPS position of the device and shows a marker on the actual position of the device.

```javascript
var map = L.map('deviceMap').setView([device.GPS.lat, device.GPS.long], 13);

L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '© <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
}).addTo(map);

L.marker([device.GPS.lat, device.GPS.long]).addTo(map)
    .bindPopup('Device ' + device_id)
    .openPopup();
```

#### Back End

The backend is completely managed by an express Node.js server, listening on port `tcp/3002`, which is in charge of accomodating the front end needs, so by providing all the ids of the added devices and queryng influx to get their gps positions. Moreover, once a device is added by the administrator, it automatically creates a new Dashboard on the grafana component, already filled with the needed graphs, utilizing a dashboard template already filled with the required information. Finally, it collects the configuration and protocol changes from the front-end and pushes them to the configuration-microservice using its REST APIs, already presented in the Data Proxy section.

## Complete overview of the system

![Project_Implementation.png](./Project_Implementation.png)