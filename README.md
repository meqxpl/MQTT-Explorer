# MQTT Explorer

Download latest version from Releases:       
https://github.com/mqtre/MQTT-Explorer/releases/tag/v0.4.0

## Introduction

MQTT-Explorer is a graphical MQTT client designed for monitoring, inspecting, and managing MQTT messages in Internet of Things (IoT) environments. It provides a visual interface for connecting to MQTT brokers, browsing topic hierarchies, publishing messages, and analyzing incoming data in real time. The application is useful for IoT developers, system administrators, automation engineers, and network specialists who need to troubleshoot MQTT communication and inspect message traffic without relying exclusively on command-line tools.

The software supports MQTT broker connections using standard connection parameters, including hostname, port, client ID, username, and password. It also provides support for encrypted connections through TLS and secure broker communication. Once connected, users can subscribe to topics and explore the MQTT topic tree as messages arrive. Topic hierarchies are displayed in an expandable structure, making it easier to identify devices, services, and communication channels within complex IoT infrastructures.

One of its key capabilities is real-time MQTT message inspection. Incoming messages can be viewed alongside their topics, payloads, and other available message properties. The application supports structured payload visualization, including JSON formatting, which helps developers analyze telemetry and device status information.

MQTT-Explorer also allows users to publish custom messages, manage subscriptions, filter topics, and inspect broker activity. These features make it suitable for testing MQTT-based applications, validating sensor communication, debugging automation systems, and monitoring distributed IoT deployments. By combining connection management, topic browsing, and message publishing in one interface, it simplifies everyday MQTT diagnostics and development workflows.

## How to Connect to an MQTT Broker and Configure MQTT Explorer

To start using MQTT-Explorer, create a broker connection by specifying the server hostname or IP address and the appropriate MQTT port. Common configurations use port 1883 for unencrypted MQTT and port 8883 for MQTT over TLS, although actual ports depend on the broker configuration. Enter a connection name to distinguish multiple environments, such as development, staging, and production.

Configure the client ID, username, and password if authentication is required. The client ID identifies the MQTT client to the broker and should be unique when multiple instances connect simultaneously. For secure deployments, enable TLS and configure certificate options according to the broker's security requirements. Verify that the broker certificate is trusted and that the connection hostname matches the certificate identity.

After establishing a connection, MQTT-Explorer displays the available topic structure based on received messages and active subscriptions. MQTT topics use hierarchical names separated by forward slashes. For example, `factory/line1/temperature` can represent a temperature sensor on a production line. Expand topic branches to inspect individual devices and their published data

Subscription settings determine which messages the client receives. MQTT supports wildcard characters: `+` matches a single topic level, while `#` matches multiple levels. For example, `factory/+/temperature` subscribes to temperature topics across factory sections. Use broader subscriptions carefully because they may generate substantial message traffic.

For troubleshooting, check broker availability, network connectivity, authentication credentials, TLS settings, and subscription filters. If messages are missing, verify that the publisher uses the expected topic and that its Quality of Service (QoS) settings are compatible with the subscription.


### Key Features

| Feature                      | Description                                      |
|-----------------------------|--------------------------------------------------|
| Hierarchical Topic Tree  | Clear and structured overview of all topics      |
| Real-time Updates        | Live message flow and instant visualization      |
| Search & Filter          | Quickly find topics and messages                 |
| Topic History            | Keep history of received messages                |
| Plotting                 | Visualize numeric values over time               |
| Retained Messages        | Easily view, edit and delete retained topics     |
| Publish Messages         | Full control over QoS, retain and payload        |
| Secure Connections       | Support for TLS/SSL, username/password & certs   |
| Diff View                | Compare current and previous messages            |

---

### Why MQTT Explorer?

- Extremely clear and intuitive topic hierarchy
- Perfect for IoT, Home Automation and industrial MQTT systems
- Great for debugging and understanding complex topic structures
- Lightweight and fast
- Cross-platform (Windows, macOS, Linux)
- Open Source

---

### Docker (Browser Mode)

You can also run MQTT Explorer in the browser using Docker:

```bash
docker run -d \
  -p 3000:3000 \
  -e MQTT_EXPLORER_USERNAME=admin \
  -e MQTT_EXPLORER_PASSWORD=your_secure_password \
  -v mqtt-explorer-data:/app/data \
  ghcr.io/thomasnordquist/mqtt-explorer:latest
