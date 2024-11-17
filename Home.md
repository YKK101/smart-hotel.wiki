# Smart Hotel System

## Architecture

### Central Architecture
![image](https://github.com/user-attachments/assets/2034c771-b46a-4d42-ad33-828a32ab0720)

- __Backend__: Core API responsible for managing and coordinating the system's primary functionalities.
- __Guess Application__: Web application that allows hotel guests to scan a QR code and chat with a personal assistant to manage their room.
- __Hotel Management Application__: Web application for hotel administrators to monitor and control devices for their customers.
- __EMQX__: Messaging system for relaying device control messages through a bridge to room-specific EMQX brokers.
- __PostgreSQL__: Centralized database for aggregating data from all room databases, utilizing Kafka and Debezium for data sinking.

### Room Architecture
![image](https://github.com/user-attachments/assets/d343ae0d-1ed5-4923-957c-d7137e0e9288)
- __Sensor Simulator__: IoT sensor simulator (Life Being Sensor, IAQ Sensor)
- __Sensor Agent__: Agent responsible for scheduling and fetching data from IoT sensors every 5 seconds. (Life Being Agent, IAQ Agent)
- __Device Simulator__: Module to simulate device control operations for testing and development purposes.
- __Control Agent__: Module that consumes device control messages from the local EMQX broker and executes commands on specific devices.
- __Occupency Detector Module__: Module that subscribes to occupancy changes in a room and publishes device control messages when necessary.
- __Data Logger__: Module that listens to all sensor events, stores the current device status, logs events.
- __PostgreSQL__: Local database that produces data to Kafka via the Debezium connector.
- __EMQX__: Local event bus that handles local event messages and bridges incoming device control messages from the central EMQX broker.

