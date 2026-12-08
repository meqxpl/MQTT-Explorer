# 📡 MQTT Explorer

**An all-round MQTT client with a structured topic overview**

Beautiful, powerful and easy-to-use MQTT client for exploring, monitoring and debugging MQTT brokers.

🌐 [Official Website](https://mqtt-explorer.com)  
📦 [GitHub Repository](https://github.com/thomasnordquist/MQTT-Explorer)  
⬇️ [Download](https://mqtt-explorer.com)

---

### ✨ Key Features

| Feature                      | Description                                      |
|-----------------------------|--------------------------------------------------|
| 🌳 Hierarchical Topic Tree  | Clear and structured overview of all topics      |
| ⚡ Real-time Updates         | Live message flow and instant visualization      |
| 🔍 Search & Filter          | Quickly find topics and messages                 |
| 📊 Topic History            | Keep history of received messages                |
| 📈 Plotting                 | Visualize numeric values over time               |
| 🗑️ Retained Messages        | Easily view, edit and delete retained topics     |
| 📤 Publish Messages         | Full control over QoS, retain and payload        |
| 🔐 Secure Connections       | Support for TLS/SSL, username/password & certs   |
| 📋 Diff View                | Compare current and previous messages            |

---

### 🚀 Why MQTT Explorer?

- Extremely clear and intuitive topic hierarchy
- Perfect for IoT, Home Automation and industrial MQTT systems
- Great for debugging and understanding complex topic structures
- Lightweight and fast
- Cross-platform (Windows, macOS, Linux)
- Open Source

---

### 📥 Download

You can download the latest version from the official website:

➡️ **[mqtt-explorer.com](https://mqtt-explorer.com)**

Available for:
- Windows
- macOS
- Linux

---

### 🐳 Docker (Browser Mode)

You can also run MQTT Explorer in the browser using Docker:

```bash
docker run -d \
  -p 3000:3000 \
  -e MQTT_EXPLORER_USERNAME=admin \
  -e MQTT_EXPLORER_PASSWORD=your_secure_password \
  -v mqtt-explorer-data:/app/data \
  ghcr.io/thomasnordquist/mqtt-explorer:latest
