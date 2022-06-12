# Introduction

## Requirement Analysis

### Domain Analysis

- **IoT-Based Indoor Air Quality Monitoring System**: IoT application for smart home scenarios for monitoring of indoor environmental parameters such as temperature, humidity and gas concentration, data collection and data forecasting. It is composed by an IoT smart device, some environmental sensors, a Data Proxy, a Data Management System and an (optional) Web-based administration dashboard.

- **IoT smart device/IoT edge device**: ESP-32 board that is able to connect to the environmental sensors as well as to the Data Proxy (alias: IoT device)

- **Environmental sensors**:
  
  - Outdoor temperature sensor: DHT11 sensor that can communicate with the IoT device (alias: temperature sensor)
  
  - Outdoor humidity sensor: DHT11 sensor that can with the IoT device (alias: humidity sensor)
  
  - Gas leakage detection sensor: MQ-2 sensor that can communicate with the IoT device (alias Gas sensor)

- **Sensor values**:
  
  - Outdoor temperature: detected by the temperature sensor in Celcius degrees, error: ... (alias temperature)
  
  - Outdoor humidity: relative humidity detected by the humidity sensor in percentage error: ...(alias humidity)
  
  - Gas leakage: detected by the gas sensor in Parts Per Million (PPM)

- **SAMPLE_FREQUENCY**: the frequency of acquisition of sensor values (expressed in seconds)

- **MIN_GAS_VALUE**: minimum threshold value of the AQI formula (expressed in PPM)

- **MAX_GAS_VALUE**: maximum threshold value of the AQI formula (expressed in PPM)

- **Wifi RSSI**: WiFi Received Signal Strenght Indicator

- **AQI**: Air Quality Indicator computed as follows:
  
  $$
  AQI(t) = \begin{cases}
0\;\;\;\; if\ avg ≥ MAX\_GAS\_VALUE\;\\
1\;\;\;\; if\ MIN\_GAS\_VALUE ≤ avg < MAX\; GAS\; VALUE\;\\
2\;\;\;\; otherwise
\end{cases}
  $$

- **avg**: average of the gas sensor value, computed over the last 5 measurements (in PPM)

- **GPS data**: global position of the IoT device, hardcoded in its firmware

- **Device ID**: unique identifier of the IoT Device in the system, hardcoded in its firmware

- **Data Proxy**: software application running on a non-IOT device that can communicate with the IoT device and the Data Management System. Optionally it can communicate with a Web-based administration dashboard.

- **Data Management System**: represented by INFLUX and GRAFANA tools. They can be installed on the same device as the Data Proxy. They can communicate with the Data Proxy. (alias DMS).

- **Data Analytics Application**: application hosted on the same device as the DMS dedicated to data forecasting. It must be able to communicate with the DMS. (alias: DA application, DA app)

- ***(Optional)* Web-based administration dashboard**: can communicate with the Data Proxy and Data Management System to let an administrator performa actions on the IoT Device(s). (alias Administration dashboard or admin dashboard)

- **IoT Device data flow**: Sensor values + WiFi RSSi + AQI (alias: data flow)

### Functional requirements

When the letter F is preponed to the requirement number in this document, it will refer to these functional requirements (e.g. F1 -> Functional requirement 1).

1. The IoT Device must be able to collect sensor values from the enviromental sensors every `SAMPLE_FREQUENCY` seconds.

2. The IoT Device must be able to transmit the sensor values to the Data Proxy via a WiFi Connection using either the MQTT, HTTP or CoAP protocols.

3. The IoT Device must be able to compute the AQI according to the Domain specification.

4. The IoT Device must be able to transmit AQI data, the WiFi RSSI, the GPS position and the Device ID.

5. It has to be possible to configure the `SAMPLE_FREQUENCY`, `MIN_GAS_VALUE` and `MAX_GAS_VALUE` at runtime.

6. The Data Proxy must acquire all the data sent by the IoT Device.

7. The Data Proxy must save all data on the INFLUX DB in the DMS.

8. An alert must be triggered either by INFLUX or GRAFANA if AQI(t) ≥ 1.

9. The GRAFANA tool must be able to represent the data flows.

10. The DA application must be able to forecast the value of the temperature in the next X seconds.

11. The DA application must be able to forecast the value of humidity in the next X seconds.

12. The DA application must be able to forecast the value of the gas leakage in the next X seconds.

13. The DA application must be able to communicate the forecasted values to the DMS.

14. The INFLUX DB must store the forecasted values.

15. The GRAFANA tool must be able to represent the forecasted values.

16. An additional component, here named Outdoor Temperature Component (OTC) must be able to acquire the average outdoor temperature at the IoT Device location.

17. The OTC must be able to communicate the average outdoor temperature value to the DMS.

18. The INFLUX DB must store the average outdoor value.

19. The GRAFANA tool must be able to show the outdoor value in a separated graph.

20. An additional Telegram Bot must be able to receive alerts and periodic reports with average sensor values

21. The admin dashboard must let an administrator register new IoT Devices.

22. The admin dashboard must let an administrator configure IoT Devices parameters.

23. The admin dashboard must show the IoT Devices' position on a map.

24. The admin dashboard must let the administrator access the sensor data through the GRAFANA tool.

### Non functional requirements

When the letters NF are preponed to the requirement number in this document, it will refer to these functional requirements (e.g. NF1 -> Non Functional requirement 1).

1. The IoT Device must use at least two of the protocols mentioned in F2.

2. It has to be possible to switch the communication protocol for the data communication (sensor values, AQI, RSSI, GPS and ID) in use between the IoT Device and the Data Proxy.

3. One of the protocols mentioned in F2 must be used in order to fullfill the F5 requirement.

4. The Data Proxy must support all the same communication protocols of the IoT Device

5. The Device ID and GPS position values of the IoT Device must be set as tags in the INFLUX DB, while the rest of the data must be set as field values

6. A separate graph for each data flow must be configured in the GRAFANA tool of the DMS

7. (Optional) Different techinques for time-series forecasting can be developed and compared

8. The system must be able to compute the average delay for each of the protocols employed in the IoT Device-Data proxy data communication

9. The system must be able to compute the packet delivery ratio for each of the protocols employed in the IoT Device-Data proxy data communication

10. The system must be able to compute the Mean Square Error (MSE) of the used forecasting algorithm.

11. The experimental results presented as graphs or tables (showing average values and confidence intervals) must be included in the
    technical report.

### User stories

- As a *Data Proxy* I want to acquire from the IOT device:
  
  - sensor values (temperature, humidity, gas concentration),
  
  - Wifi RSSI
  
  - AQI data
  
  - GPS position
  
  - Device ID

so that I can save all these data on the INFLUX database.

- As a *Data Proxy* I want to be able to change at run time the protocol used to transmit the sensor values, WiFi RSSI and AQI data (among MQTT, COAP and HTTP).

- As a *Data Proxy* I want to tune at run time the parameters:
  
  - `SAMPLE_FREQUENCY`
  
  - `MIN_GAS_VALUE`
  
  - `MAX_GAS_VALUE`

- As a *User* I want to be notified by the DMS if the AQI ≥ 1.

- As a *User* I want to view a separate graph for each data flow in the GRAFANA dashboard.

- As a *User* I want to view the predicted values of temperature, humidity, gas in the next X seconds through the GRAFANA dashboard.

- As a *User* I want to view the outdoor temperature values of the OTC through the GRAFANA dashboard.

- As a *User* I want to view alerts and periodic reports by using the Telegram Bot.

- As an *Administrator* I want to register new IoT Devices and manage multiple IoT-Based Indoor Air Quality Monitoring Systems.