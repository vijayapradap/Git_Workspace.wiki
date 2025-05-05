## MQTT Protocol Overview

**MQTT (Message Queuing Telemetry Transport)** is a lightweight, publish-subscribe network protocol that transports messages between devices. It is designed for connections with remote locations where a small code footprint is required or network bandwidth is limited. MQTT is widely used in IoT (Internet of Things) applications due to its efficiency and simplicity.

### Key Features
1. **Lightweight**: Minimal overhead, making it suitable for low-bandwidth and high-latency networks.
2. **Publish/Subscribe Model**: Decouples the sender (publisher) and receiver (subscriber), allowing for flexible and scalable communication.
3. **Quality of Service (QoS) Levels**: Provides three levels of message delivery assurance (0, 1, and 2).
4. **Retained Messages**: Allows the broker to store the last message on a topic and deliver it to new subscribers.
5. **Last Will and Testament (LWT)**: Notifies subscribers if a client unexpectedly disconnects.

### Basic MQTT Workflow
1. **Client**: A device that connects to the MQTT broker. It can be a publisher, subscriber, or both.
2. **Broker**: A server that routes messages from publishers to subscribers based on the topic.

### MQTT Message Flow

**MQTT (Message Queuing Telemetry Transport)** is a lightweight, publish-subscribe network protocol designed for efficient communication between devices, especially in IoT applications. Here's a breakdown of the message flow in MQTT:

1. **Connect**:
   - **Client to Broker**: The client sends a `CONNECT` message to the broker to establish a connection.
   - **Broker to Client**: The broker responds with a `CONNACK` (Connection Acknowledgment) message.

2. **Publish**:
   - **Client to Broker**: The client sends a `PUBLISH` message to the broker with a topic and payload (the message content).
   - **Broker to Client**: Depending on the Quality of Service (QoS) level, the broker may send back a `PUBACK` (Publish Acknowledgment), `PUBREC` (Publish Received), `PUBREL` (Publish Release), and `PUBCOMP` (Publish Complete) messages to ensure message delivery.

3. **Subscribe**:
   - **Client to Broker**: The client sends a `SUBSCRIBE` message to the broker to subscribe to a specific topic.
   - **Broker to Client**: The broker responds with a `SUBACK` (Subscribe Acknowledgment) message.

4. **Message Delivery**:
   - **Broker to Client**: When a message is published to a topic, the broker sends the `PUBLISH` message to all clients subscribed to that topic.

5. **Unsubscribe**:
   - **Client to Broker**: The client sends an `UNSUBSCRIBE` message to the broker to stop receiving messages from a specific topic.
   - **Broker to Client**: The broker responds with an `UNSUBACK` (Unsubscribe Acknowledgment) message.

6. **Ping**:
   - **Client to Broker**: The client sends a `PINGREQ` (Ping Request) message to keep the connection alive.
   - **Broker to Client**: The broker responds with a `PINGRESP` (Ping Response) message.

7. **Disconnect**:
   - **Client to Broker**: The client sends a `DISCONNECT` message to the broker to terminate the connection.

### MQTT C library
Here's a simple example of an MQTT client in C using the Paho MQTT C library:

1. **Install the Paho MQTT C library**:
   ```sh
   sudo apt-get install libpaho-mqtt-dev
   ```
   OR
   ```sh
   git clone https://github.com/eclipse/paho.mqtt.c.git
   cd paho.mqtt.c
   make
   sudo make install
   ```
### Setting Up the MQTT Broker
For the MQTT broker, you can use Mosquitto, which is a popular open-source MQTT broker. Here's how you can install and run Mosquitto:

1. **Install Mosquitto**:
   ```sh
   sudo apt-get update
   sudo apt-get install mosquitto mosquitto-clients
   ```

2. **Start the Mosquitto Broker**:
   ```sh
   sudo systemctl start mosquitto
   sudo systemctl enable mosquitto
   ```

3. **Example Code for MQTT Client**:
   Here's a simple example of an MQTT client in C that both publishes and subscribes to a topic.

   ```c
   #include <stdio.h>
   #include <stdlib.h>
   #include <string.h>
   #include <unistd.h>
   #include "MQTTClient.h"

   #define ADDRESS     "tcp://localhost:1883"
   #define CLIENTID    "ExampleClient"
   #define TOPIC       "MQTT/Example"
   #define PAYLOAD     "Hello World!"
   #define QOS         1
   #define TIMEOUT     10000L

   void onMessageDelivered(void *context, MQTTClient_deliveryToken dt) {
       printf("Message with token value %d delivery confirmed\n", dt);
   }

   int onMessageArrived(void *context, char *topicName, int topicLen, MQTTClient_message *message) {
       printf("Message arrived\n");
       printf("     topic: %s\n", topicName);
       printf("   message: %.*s\n", message->payloadlen, (char*)message->payload);
       MQTTClient_freeMessage(&message);
       MQTTClient_free(topicName);
       return 1;
   }

   void onConnectionLost(void *context, char *cause) {
       printf("Connection lost\n");
       printf("     cause: %s\n", cause);
   }

   int main(int argc, char* argv[]) {
       MQTTClient client;
       MQTTClient_connectOptions conn_opts = MQTTClient_connectOptions_initializer;
       int rc;

       MQTTClient_create(&client, ADDRESS, CLIENTID, MQTTCLIENT_PERSISTENCE_NONE, NULL);
       conn_opts.keepAliveInterval = 20;
       conn_opts.cleansession = 1;

       MQTTClient_setCallbacks(client, NULL, onConnectionLost, onMessageArrived, onMessageDelivered);

       if ((rc = MQTTClient_connect(client, &conn_opts)) != MQTTCLIENT_SUCCESS) {
           printf("Failed to connect, return code %d\n", rc);
           exit(EXIT_FAILURE);
       }

       MQTTClient_message pubmsg = MQTTClient_message_initializer;
       pubmsg.payload = PAYLOAD;
       pubmsg.payloadlen = strlen(PAYLOAD);
       pubmsg.qos = QOS;
       pubmsg.retained = 0;
       MQTTClient_deliveryToken token;

       MQTTClient_publishMessage(client, TOPIC, &pubmsg, &token);
       printf("Waiting for up to %d seconds for publication of %s\n" \
              "on topic %s for client with ClientID: %s\n, (int)(TIMEOUT/1000), PAYLOAD, TOPIC, CLIENTID);
       rc = MQTTClient_waitForCompletion(client, token, TIMEOUT);
       printf("Message with delivery token %d delivered\n", token);

       MQTTClient_subscribe(client, TOPIC, QOS);

       // Keep the client running to receive messages
       while(1) {
           sleep(1);
       }

       MQTTClient_disconnect(client, 10000);
       MQTTClient_destroy(&client);
       return rc;
   }
   ```

### Explanation:
- **Broker Address**: `tcp://localhost:1883` (assuming Mosquitto is running locally).
- **Client ID**: A unique identifier for the client.
- **Topic**: The topic to publish and subscribe to.
- **Payload**: The message content.
- **QoS**: Quality of Service level.
- **Callbacks**: Functions to handle message delivery, arrival, and connection loss.

### Compilation Command:
```sh
gcc mqtt_client.c -o mqtt_client -lpaho-mqtt3c
```

This example demonstrates a basic MQTT client that connects to a broker, publishes a message, and subscribes to the same topic to receive messages. The client will keep running to listen for incoming messages.

### Receive and Sent Message

**Mosquitto Command-Line Tools**:
   - **Subscribe to a Topic**:
     ```sh
     mosquitto_sub -h localhost -t "MQTT/Example"
     ```
     This command subscribes to the `MQTT/Example` topic on the local broker and prints any messages received on this topic.

   - **Publish a Message** (in another terminal):
     ```sh
      mosquitto_pub -h localhost -t "MQTT/Example" -m "Hello World!"
      ```
      When you publish the message, you should see "Hello World!" appear in the terminal where you are running the `mosquitto_sub` command.

### Key `MQTTClient` Function Calls

1. **`MQTTClient_create`**
   ```c
   MQTTClient_create(&client, ADDRESS, CLIENTID, MQTTCLIENT_PERSISTENCE_NONE, NULL);
   ```
   - **Purpose**: Initializes the MQTT client.
   - **Parameters**:
     - `&client`: Pointer to the client object.
     - `ADDRESS`: Broker address.
     - `CLIENTID`: Unique client identifier.
     - `MQTTCLIENT_PERSISTENCE_NONE`: No persistence.
     - `NULL`: No persistence context.

2. **`MQTTClient_setCallbacks`**
   ```c
   MQTTClient_setCallbacks(client, NULL, onConnectionLost, onMessageArrived, onMessageDelivered);
   ```
   - **Purpose**: Sets callback functions for various events.
   - **Parameters**:
     - `client`: The MQTT client.
     - `NULL`: Context (not used here).
     - `onConnectionLost`: Callback for connection loss.
     - `onMessageArrived`: Callback for message arrival.
     - `onMessageDelivered`: Callback for message delivery confirmation.

3. **`MQTTClient_connect`**
   ```c
   if ((rc = MQTTClient_connect(client, &conn_opts)) != MQTTCLIENT_SUCCESS) {
       printf("Failed to connect, return code %d\n", rc);
       exit(EXIT_FAILURE);
   }
   ```
   - **Purpose**: Connects the client to the MQTT broker.
   - **Parameters**:
     - `client`: The MQTT client.
     - `&conn_opts`: Connection options.
   - **Return Value**: Connection status (success or failure).

4. **`MQTTClient_publishMessage`**
   ```c
   MQTTClient_publishMessage(client, TOPIC, &pubmsg, &token);
   ```
   - **Purpose**: Publishes a message to a topic.
   - **Parameters**:
     - `client`: The MQTT client.
     - `TOPIC`: Topic to publish to.
     - `&pubmsg`: Message to publish.
     - `&token`: Delivery token.

5. **`MQTTClient_waitForCompletion`**
   ```c
   rc = MQTTClient_waitForCompletion(client, token, TIMEOUT);
   ```
   - **Purpose**: Waits for the message delivery to complete.
   - **Parameters**:
     - `client`: The MQTT client.
     - `token`: Delivery token.
     - `TIMEOUT`: Maximum wait time.

6. **`MQTTClient_subscribe`**
   ```c
   MQTTClient_subscribe(client, TOPIC, QOS);
   ```
   - **Purpose**: Subscribes to a topic.
   - **Parameters**:
     - `client`: The MQTT client.
     - `TOPIC`: Topic to subscribe to.
     - `QOS`: Quality of Service level.

7. **`MQTTClient_disconnect`**
   ```c
   MQTTClient_disconnect(client, 10000);
   ```
   - **Purpose**: Disconnects the client from the broker.
   - **Parameters**:
     - `client`: The MQTT client.
     - `10000`: Timeout for disconnection.

8. **`MQTTClient_destroy`**
   ```c
   MQTTClient_destroy(&client);
   ```
   - **Purpose**: Cleans up and frees the MQTT client resources.
   - **Parameters**:
     - `&client`: Pointer to the client object.

These functions collectively manage the lifecycle of an MQTT client, from creation and connection to message publishing, subscription, and eventual disconnection.

