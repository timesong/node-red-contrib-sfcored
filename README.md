# Node-RED SFCoRED Integration

Node-RED integration for [SFCoRED](https://sfcored.com).

## Features
- ⚡ **Event Triggers**: Subscribe to SFC step events
- 📊 **Variable Updates**: Publish variable updates to SFC diagrams
- 🔐 **Secure Authentication**: Support for user and project-based authentication

## Installation

```bash
cd ~/.node-red
npm install node-red-contrib-sfcored
```

Or install directly from Node-RED:
1. Menu → Manage palette → Install
2. Search for `node-red-contrib-sfcored`

## Nodes

### 1. SFC Controller Config
Configuration node for connecting to SFCoRED via MQTT.

**Configuration:**
- **Name**: Optional descriptive name
- **Host**: Server hostname (default: `sfcored.com`)
- **Protocol**: HTTP/HTTPS (default: `https`)
- **MQTT Port**: MQTT broker port (default: `9883`)
- **Username**: Authentication username (user email or `sfc::{projectId}`)
- **Password**: Authentication password
- **Timeout**: API request timeout in milliseconds (default: `2000`)

**Authentication Methods:**
1. **User Login**: 
   - Username: user email (e.g., `user@example.com`)
   - Password: user password
   
2. **Project Login**: 
   - Username: `sfc::{projectId}` (e.g., `sfc::gki5m22tn68ph8w`)
   - Password: calculated value (project ID digits + 880210)

**Connection Details:**
- HTTP API: `{protocol}://{host}`
- MQTT Broker: `mqtts://{host}:{mqttPort}` (or `mqtt://` for HTTP)

### 2. SFC Event Trigger
Receives SFC events via MQTT subscriptions.

**Features:**
- Subscribe to specific event types
- Filter by Chart (POU) and Step
- Real-time event notifications

**Output:**
```json
{
  "payload": {
    "type": "step_enter",
    "engine": "POU_Main",
    "step": "Step1",
    "timestamp": "2026-01-25T10:30:00Z",
    "variables": { "counter": 10 }
  },
  "topic": "sfc/user@example.com/events/step_enter",
  "_event": {
    "type": "step_enter",
    "engine": "POU_Main",
    "step": "Step1"
  }
}
```

### 3. SFC Variable Update
Updates SFC variables by publishing to MQTT topics.

**Features:**
- Batch variable updates
- Multiple value sources (msg, flow, global, static)
- QoS 1 delivery guarantee

**Example:**
```javascript
// Input msg
msg.payload = { temperature: 25.5, enabled: true };

// Variables configured:
// - name: "setpoint", type: "msg", value: "payload.temperature"
// - name: "enable", type: "msg", value: "payload.enabled"

// Publishes to: sfc/{username}/variables/set
```

## MQTT Topics

Topics use the authenticated username as the identifier:

### Event Topics (Subscribe)
```
sfc/{username}/events/step_enter    - Step activation
sfc/{username}/events/step_exit     - Step deactivation
sfc/{username}/events/transition    - Transition fired
sfc/{username}/events/variable      - Variable changed
sfc/{username}/events/error         - Error occurred
```

### Control Topics (Publish)
```
sfc/{username}/variables/set        - Update variables
sfc/{username}/control/start        - Start execution
sfc/{username}/control/stop         - Stop execution
sfc/{username}/control/reset        - Reset state
```

## Example Flow

```json
[
  {
    "id": "mqtt-config",
    "type": "sfc-controller-config",
    "name": "My SFC Server",
    "host": "sfcored.com",
    "protocol": "https",
    "mqttPort": 9883,
    "username": "user@example.com"
  },
  {
    "id": "event-listener",
    "type": "sfc-event-trigger",
    "name": "Listen to Step1",
    "server": "mqtt-config",
    "pou": "POU_Main",
    "step": "Step1",
    "events": ["step_enter", "step_exit"]
  },
  {
    "id": "variable-update",
    "type": "sfc-variable-update",
    "name": "Update Setpoint",
    "server": "mqtt-config",
    "variables": [
      { "name": "setpoint", "type": "msg", "value": "payload" }
    ]
  }
]
```

## Advantages over HTTP Webhook

✅ **No port forwarding required** - Only outbound MQTT connection needed  
✅ **Firewall friendly** - Works behind NAT  
✅ **Auto-reconnect** - Built-in MQTT reconnection logic  
✅ **QoS support** - Guaranteed message delivery  
✅ **Multi-client** - Multiple Node-RED instances can connect  
✅ **Real-time** - Push-based event delivery  

## Requirements

- Node.js >= 14
- Node-RED >= 2.0

## Internationalization

This module supports multiple languages:
- **English (en-US)** - Default
- **Chinese (zh-CN)** - 中文支持

The language is automatically detected from your browser settings. 

## License

MIT
