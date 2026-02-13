# Design Document
## AI-Based Landslide Early Warning System

---

## 1. System Architecture Overview

### 1.1 High-Level Architecture

The system follows a three-tier architecture:

1. **Edge Layer**: Sensor nodes with ESP32 microcontrollers
2. **Communication Layer**: MQTT over Wi-Fi to AWS IoT Core
3. **Cloud Layer**: AWS services for storage, processing, and visualization

### 1.2 Architecture Diagram (ASCII)

```
┌─────────────────────────────────────────────────────────────────┐
│                         EDGE LAYER (Mine Site)                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Rain Sensor  │  │Soil Moisture │  │ Tilt Sensor  │          │
│  │   (Analog)   │  │   (Analog)   │  │    (I2C)     │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
│         │                  │                  │                   │
│         └──────────────────┼──────────────────┘                  │
│                            │                                      │
│                    ┌───────▼────────┐                            │
│                    │     ESP32      │                            │
│                    │ Microcontroller│                            │
│                    │                │                            │
│                    │ Edge Logic:    │                            │
│                    │ - Read Sensors │                            │
│                    │ - Filter Noise │                            │
│                    │ - Evaluate Risk│                            │
│                    │ - Trigger Siren│                            │
│                    └───────┬────────┘                            │
│                            │                                      │
│              ┌─────────────┼─────────────┐                       │
│              │             │             │                        │
│      ┌───────▼──────┐     │     ┌───────▼──────┐                │
│      │    SIREN     │     │     │  BLE Beacon  │                │
│      │  (Instant)   │     │     │   (Offline)  │                │
│      └──────────────┘     │     └──────────────┘                │
│                            │                                      │
│                    ┌───────▼────────┐                            │
│                    │   Wi-Fi Module │                            │
│                    └───────┬────────┘                            │
└────────────────────────────┼─────────────────────────────────────┘
                             │
                             │ MQTT over TLS
                             │ (Port 8883)
                             │
┌────────────────────────────▼─────────────────────────────────────┐
│                    COMMUNICATION LAYER                            │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│                    ┌──────────────────┐                          │
│                    │  AWS IoT Core    │                          │
│                    │  (MQTT Broker)   │                          │
│                    │                  │                          │
│                    │ - Device Auth    │                          │
│                    │ - Message Route  │                          │
│                    │ - Rules Engine   │                          │
│                    └────────┬─────────┘                          │
└─────────────────────────────┼───────────────────────────────────┘

                              │
┌─────────────────────────────▼─────────────────────────────────────┐
│                         CLOUD LAYER (AWS)                          │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐        │
│  │ AWS Lambda   │    │  DynamoDB    │    │   AWS SNS    │        │
│  │              │    │              │    │              │        │
│  │ - Process    │───▶│ - Store Data │    │ - SMS Alerts │        │
│  │ - Transform  │    │ - Query      │    │ - Email      │        │
│  │ - Alert      │───▶│ - Analytics  │    │              │        │
│  └──────┬───────┘    └──────────────┘    └──────────────┘        │
│         │                                                          │
│         │                                                          │
│  ┌──────▼───────┐                                                 │
│  │ API Gateway  │                                                 │
│  │              │                                                 │
│  │ - REST API   │                                                 │
│  │ - WebSocket  │                                                 │
│  └──────┬───────┘                                                 │
└─────────┼──────────────────────────────────────────────────────────┘
          │
          │ HTTPS
          │
┌─────────▼──────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│                    ┌──────────────────┐                            │
│                    │  Web Dashboard   │                            │
│                    │                  │                            │
│                    │ - OpenLayers Map │                            │
│                    │ - Real-time Data │                            │
│                    │ - Alerts         │                            │
│                    │ - Analytics      │                            │
│                    └──────────────────┘                            │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.3 Design Principles

1. **Safety-First**: Local alerts independent of cloud
2. **Offline-Capable**: Core functionality works without internet
3. **Fail-Safe**: System defaults to safe state on failures
4. **Scalable**: Supports 100+ nodes with minimal changes
5. **Cost-Effective**: Uses commodity hardware and serverless cloud
6. **Maintainable**: Modular design with clear separation of concerns

---

## 2. Component Design

### 2.1 Edge Layer Design

#### 2.1.1 ESP32 Firmware Architecture

```
┌─────────────────────────────────────────┐
│         ESP32 Firmware (C++)            │
├─────────────────────────────────────────┤
│                                         │
│  ┌───────────────────────────────────┐ │
│  │      Main Loop (FreeRTOS)         │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │    Sensor Manager Module          │ │
│  │  - Read analog/digital sensors    │ │
│  │  - Apply calibration              │ │
│  │  - Handle I2C communication       │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │    Data Processing Module         │ │
│  │  - Moving average filter          │ │
│  │  - Outlier rejection              │ │
│  │  - Normalization                  │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │    Risk Evaluation Engine         │ │
│  │  - Rule-based logic               │ │
│  │  - Threshold comparison           │ │
│  │  - Risk score calculation         │ │
│  │  - State machine                  │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │    Alert Manager Module           │ │
│  │  - Siren control (GPIO)           │ │
│  │  - BLE broadcasting               │ │
│  │  - LED indicators                 │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │    Communication Module           │ │
│  │  - Wi-Fi connection               │ │
│  │  - MQTT client                    │ │
│  │  - TLS/SSL                        │ │
│  │  - Local queue (SPIFFS)           │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │    Configuration Module           │ │
│  │  - Load settings from flash       │ │
│  │  - OTA update handler             │ │
│  │  - Device provisioning            │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │    Diagnostics Module             │ │
│  │  - Watchdog timer                 │ │
│  │  - Health monitoring              │ │
│  │  - Error logging                  │ │
│  └───────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

#### 2.1.2 Sensor Interface Design

**Rain Sensor**:
- Pin: GPIO 34 (ADC1_CH6)
- Type: Analog input
- Range: 0-4095 (12-bit ADC)
- Sampling: 5 seconds
- Calibration: Map to 0-100% scale

**Soil Moisture Sensor**:
- Pin: GPIO 35 (ADC1_CH7)
- Type: Analog input
- Range: 0-4095
- Sampling: 5 seconds
- Calibration: Dry soil = 0%, Saturated = 100%

**Tilt Sensor (MPU6050)**:
- Interface: I2C (SDA=GPIO21, SCL=GPIO22)
- Address: 0x68
- Sampling: 10 Hz
- Data: 3-axis accelerometer + gyroscope
- Processing: Calculate tilt angle from accelerometer

**Siren**:
- Pin: GPIO 25 (output)
- Control: Digital HIGH/LOW
- Driver: NPN transistor (2N2222) + 12V relay
- Protection: Flyback diode

#### 2.1.3 Risk Evaluation Algorithm

**Pseudocode**:
```
function evaluateRisk(rainfall, moisture, tilt):
    riskScore = 0
    
    // Rainfall contribution (40% weight)
    if rainfall > 80:
        riskScore += 40
    else if rainfall > 60:
        riskScore += 20
    else if rainfall > 40:
        riskScore += 10
    
    // Soil moisture contribution (35% weight)
    if moisture > 70:
        riskScore += 35
    else if moisture > 50:
        riskScore += 15
    
    // Tilt contribution (25% weight)
    if tilt > 15:
        riskScore += 25
    else if tilt > 10:
        riskScore += 10
    
    // Rapid change detection (bonus)
    if (rainfall - prevRainfall) > 20 in 5 minutes:
        riskScore += 15
    
    // Classification
    if riskScore >= 70:
        return DANGER
    else if riskScore >= 40:
        return WARNING
    else:
        return SAFE
```

**State Machine**:
```
SAFE ──────────> WARNING ──────────> DANGER
  ^                 │                   │
  │                 v                   │
  └─────────────────┴───────────────────┘
```

Transitions:
- SAFE → WARNING: Risk score crosses 40
- WARNING → DANGER: Risk score crosses 70
- DANGER → WARNING: Risk score drops below 65 (hysteresis)
- WARNING → SAFE: Risk score drops below 35

---

## 3. Communication Layer Design

### 3.1 MQTT Topic Structure

```
landslide/
├── data/
│   ├── mine-a/
│   │   ├── zone-1
│   │   ├── zone-2
│   │   └── zone-3
│   └── mine-b/
│       └── zone-1
├── alerts/
│   ├── danger
│   ├── warning
│   └── safe
├── commands/
│   ├── ESP32_MINE_A_ZONE_1
│   └── ESP32_MINE_A_ZONE_2
└── diagnostics/
    └── health
```

**Publishing**:
- Sensor data: `landslide/data/{mine}/{zone}`
- Alerts: `landslide/alerts/{level}`
- Health: `landslide/diagnostics/health`

**Subscribing**:
- Commands: `landslide/commands/{device_id}`

### 3.2 Message Format

**Sensor Data Message**:
```json
{
  "message_type": "sensor_data",
  "device_id": "ESP32_MINE_A_ZONE_1",
  "timestamp": 1708012345,
  "location": {
    "latitude": 23.4567,
    "longitude": 78.9012,
    "zone_name": "North Slope",
    "elevation": 450
  },
  "sensors": {
    "rainfall_percent": 85,
    "soil_moisture_percent": 72,
    "tilt_angle_degrees": 18.5,
    "temperature_celsius": 28
  },
  "risk": {
    "level": "DANGER",
    "score": 78
  },
  "system": {
    "siren_active": true,
    "battery_voltage": 3.7,
    "wifi_rssi": -65,
    "uptime_seconds": 86400
  }
}
```

**Command Message** (Cloud → Device):
```json
{
  "command": "update_thresholds",
  "parameters": {
    "danger_threshold": 75,
    "warning_threshold": 45
  }
}
```

### 3.3 Connection Management

**Wi-Fi Connection**:
- Auto-reconnect on disconnect
- Exponential backoff (1s, 2s, 4s, 8s, max 60s)
- Fallback to AP mode for configuration if no saved credentials

**MQTT Connection**:
- Keep-alive: 60 seconds
- Clean session: false (persistent session)
- QoS: 1 (at least once delivery)
- Retained messages: false
- Last Will Testament: Device offline notification

---

## 4. Cloud Layer Design

### 4.1 AWS IoT Core Configuration

**Thing Configuration**:

- Thing Name: `ESP32_MINE_A_ZONE_1`
- Thing Type: `LandslideSensor`
- Attributes: `{mine: "mine-a", zone: "zone-1", location: "23.4567,78.9012"}`

**Certificate & Policy**:
- X.509 certificate for device authentication
- Policy allows: `iot:Connect`, `iot:Publish`, `iot:Subscribe`, `iot:Receive`
- Resource: `arn:aws:iot:region:account:topic/landslide/*`

**IoT Rules**:

1. **Store All Data**:
```sql
SELECT * FROM 'landslide/data/#'
```
Action: Invoke Lambda `ProcessSensorData`

2. **Danger Alerts**:
```sql
SELECT * FROM 'landslide/data/#' WHERE risk.level = 'DANGER'
```
Action: Invoke Lambda `SendDangerAlert`

3. **Device Health**:
```sql
SELECT * FROM 'landslide/diagnostics/health'
```
Action: Store in DynamoDB `DeviceHealth` table

### 4.2 Lambda Functions Design

#### 4.2.1 ProcessSensorData Function

**Trigger**: IoT Core rule (all sensor data)

**Logic**:
```python
import boto3
import json
from datetime import datetime

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('LandslideData')

def lambda_handler(event, context):
    # Parse incoming data
    data = event
    
    # Add server timestamp
    data['server_timestamp'] = int(datetime.now().timestamp())
    
    # Store in DynamoDB
    table.put_item(Item=data)
    
    # Return success
    return {
        'statusCode': 200,
        'body': json.dumps('Data stored successfully')
    }
```

**Environment Variables**:
- `TABLE_NAME`: LandslideData
- `REGION`: ap-south-1

**Timeout**: 10 seconds  
**Memory**: 256 MB

#### 4.2.2 SendDangerAlert Function

**Trigger**: IoT Core rule (DANGER messages only)

**Logic**:
```python
import boto3
import json

sns = boto3.client('sns')
dynamodb = boto3.resource('dynamodb')

def lambda_handler(event, context):
    data = event
    
    # Get alert recipients for this zone
    recipients_table = dynamodb.Table('AlertRecipients')
    response = recipients_table.get_item(
        Key={'zone_id': data['location']['zone_name']}
    )
    
    recipients = response.get('Item', {}).get('phone_numbers', [])
    
    # Compose alert message
    message = f"""
    🚨 LANDSLIDE DANGER ALERT 🚨
    
    Location: {data['location']['zone_name']}
    Risk Score: {data['risk']['score']}
    
    Rainfall: {data['sensors']['rainfall_percent']}%
    Soil Moisture: {data['sensors']['soil_moisture_percent']}%
    Tilt: {data['sensors']['tilt_angle_degrees']}°
    
    EVACUATE IMMEDIATELY!
    
    Time: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}
    """
    
    # Send SMS to all recipients
    for phone in recipients:
        sns.publish(
            PhoneNumber=phone,
            Message=message
        )
    
    # Send to SNS topic (for email subscribers)
    sns.publish(
        TopicArn='arn:aws:sns:region:account:LandslideAlerts',
        Subject='URGENT: Landslide Danger Detected',
        Message=message
    )
    
    return {'statusCode': 200}
```

**Environment Variables**:
- `SNS_TOPIC_ARN`: arn:aws:sns:region:account:LandslideAlerts

**Timeout**: 15 seconds  
**Memory**: 256 MB

#### 4.2.3 GetZoneStatus Function

**Trigger**: API Gateway GET /api/zones

**Logic**:
```python
import boto3
import json
from boto3.dynamodb.conditions import Key

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('LandslideData')

def lambda_handler(event, context):
    # Get all unique devices
    response = table.scan(
        ProjectionExpression='device_id, #ts, risk, #loc, sensors',
        ExpressionAttributeNames={
            '#ts': 'timestamp',
            '#loc': 'location'
        }
    )
    
    # Group by device and get latest reading
    devices = {}
    for item in response['Items']:
        device_id = item['device_id']
        if device_id not in devices or item['timestamp'] > devices[device_id]['timestamp']:
            devices[device_id] = item
    
    # Format response
    zones = []
    for device_id, data in devices.items():
        zones.append({
            'device_id': device_id,
            'location': data['location'],
            'risk_level': data['risk']['level'],
            'risk_score': data['risk']['score'],
            'last_update': data['timestamp'],
            'sensors': data['sensors']
        })
    
    return {
        'statusCode': 200,
        'headers': {
            'Content-Type': 'application/json',
            'Access-Control-Allow-Origin': '*'
        },
        'body': json.dumps(zones)
    }
```

**Timeout**: 10 seconds  
**Memory**: 512 MB

### 4.3 DynamoDB Table Design

#### 4.3.1 LandslideData Table

**Primary Key**:
- Partition Key: `device_id` (String)
- Sort Key: `timestamp` (Number)

**Attributes**:
- `location` (Map): {latitude, longitude, zone_name, elevation}
- `sensors` (Map): {rainfall_percent, soil_moisture_percent, tilt_angle_degrees}
- `risk` (Map): {level, score}
- `system` (Map): {siren_active, battery_voltage, wifi_rssi}
- `server_timestamp` (Number)

**Global Secondary Index**:
- Index Name: `RiskLevelIndex`
- Partition Key: `risk.level` (String)
- Sort Key: `timestamp` (Number)
- Purpose: Query all DANGER/WARNING zones quickly

**TTL**:
- Attribute: `expiration_time`
- Value: `timestamp + 31536000` (1 year)
- Purpose: Auto-delete old data

**Capacity**:
- On-Demand pricing (auto-scaling)
- Estimated: 1 write/sec per device, 10 reads/sec

#### 4.3.2 AlertRecipients Table

**Primary Key**:
- Partition Key: `zone_id` (String)

**Attributes**:
- `zone_name` (String)
- `phone_numbers` (List of Strings)
- `email_addresses` (List of Strings)
- `escalation_contacts` (List of Maps)

**Example Item**:
```json
{
  "zone_id": "zone-1",
  "zone_name": "North Slope",
  "phone_numbers": ["+919876543210", "+919876543211"],
  "email_addresses": ["manager@mine.com", "safety@mine.com"],
  "escalation_contacts": [
    {"name": "Safety Officer", "phone": "+919876543212", "delay_minutes": 5}
  ]
}
```

#### 4.3.3 DeviceHealth Table

**Primary Key**:
- Partition Key: `device_id` (String)
- Sort Key: `timestamp` (Number)

**Attributes**:
- `battery_voltage` (Number)
- `wifi_rssi` (Number)
- `uptime_seconds` (Number)
- `free_memory` (Number)
- `sensor_status` (Map)

**TTL**: 7 days

### 4.4 API Gateway Design

**REST API Endpoints**:

```
GET  /api/zones
     → Lambda: GetZoneStatus
     → Returns: List of all zones with current status

GET  /api/zones/{device_id}
     → Lambda: GetDeviceDetails
     → Returns: Detailed data for specific device

GET  /api/zones/{device_id}/history?start={ts}&end={ts}
     → Lambda: GetHistoricalData
     → Returns: Time-series data for graphs

POST /api/alerts/acknowledge
     → Lambda: AcknowledgeAlert
     → Body: {device_id, timestamp, user}
     → Returns: Confirmation

GET  /api/health
     → Lambda: GetSystemHealth
     → Returns: Overall system status
```

**WebSocket API**:
- Connection URL: `wss://api-id.execute-api.region.amazonaws.com/prod`
- Route: `$default` → Lambda: HandleWebSocket
- Purpose: Real-time dashboard updates

**Authentication**:
- API Key for REST endpoints
- Cognito User Pool for dashboard users (future)

**CORS Configuration**:
```json
{
  "allowOrigins": ["*"],
  "allowMethods": ["GET", "POST", "OPTIONS"],
  "allowHeaders": ["Content-Type", "X-Api-Key"]
}
```

---

## 5. Dashboard Design

### 5.1 Frontend Architecture

```
┌─────────────────────────────────────────┐
│         Dashboard (SPA)                 │
├─────────────────────────────────────────┤
│                                         │
│  ┌───────────────────────────────────┐ │
│  │      Map Component                │ │
│  │  - OpenLayers                     │ │
│  │  - Zone markers                   │ │
│  │  - Color coding                   │ │
│  │  - Click for details              │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │      Alert Panel                  │ │
│  │  - Active alerts list             │ │
│  │  - Acknowledge button             │ │
│  │  - Alert history                  │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │      Analytics Dashboard          │ │
│  │  - Chart.js graphs                │ │
│  │  - Trend analysis                 │ │
│  │  - Risk heatmap                   │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │      Device Status Panel          │ │
│  │  - Online/offline status          │ │
│  │  - Battery levels                 │ │
│  │  - Last seen timestamps           │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │      Data Service Layer           │ │
│  │  - API client                     │ │
│  │  - WebSocket handler              │ │
│  │  - State management               │ │
│  └───────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

### 5.2 Map Visualization

**OpenLayers Configuration**:
```javascript
const map = new ol.Map({
  target: 'map',
  layers: [
    new ol.layer.Tile({
      source: new ol.source.OSM()
    }),
    vectorLayer  // Sensor markers
  ],
  view: new ol.View({
    center: ol.proj.fromLonLat([78.9012, 23.4567]),
    zoom: 14
  })
});
```

**Marker Styling**:
- SAFE: Green circle
- WARNING: Yellow triangle (pulsing)
- DANGER: Red exclamation (blinking fast)

**Popup on Click**:
```
┌─────────────────────────────┐
│ Zone: North Slope           │
│ Status: DANGER              │
│ Risk Score: 78              │
├─────────────────────────────┤
│ Rainfall: 85%               │
│ Soil Moisture: 72%          │
│ Tilt: 18.5°                 │
├─────────────────────────────┤
│ Last Update: 2 min ago      │
│ Battery: 3.7V               │
│                             │
│ [View Details] [Acknowledge]│
└─────────────────────────────┘
```

### 5.3 Real-Time Updates

**WebSocket Connection**:
```javascript
const ws = new WebSocket('wss://api-id.execute-api.region.amazonaws.com/prod');

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  updateMarker(data.device_id, data);
  
  if (data.risk.level === 'DANGER') {
    showAlert(data);
    playAlertSound();
  }
};
```

**Polling Fallback**:
```javascript
setInterval(() => {
  if (ws.readyState !== WebSocket.OPEN) {
    fetch('/api/zones')
      .then(res => res.json())
      .then(zones => updateMap(zones));
  }
}, 10000);  // Every 10 seconds
```

### 5.4 Responsive Design

**Breakpoints**:
- Desktop: >1024px (full layout)
- Tablet: 768-1024px (stacked panels)
- Mobile: <768px (single column, collapsible sections)

---

## 6. Data Flow Diagrams

### 6.1 Normal Operation Flow

```
1. Sensors measure → 2. ESP32 reads → 3. Filter noise → 4. Evaluate risk
                                                              │
                                                              ├─ SAFE: Do nothing
                                                              ├─ WARNING: Log locally
                                                              └─ DANGER: Trigger siren
                                                                         │
5. Construct JSON ← ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘
        │
6. Publish MQTT (if Wi-Fi available)
        │
7. AWS IoT Core receives
        │
8. Lambda processes → 9. Store DynamoDB → 10. Send SNS alert (if DANGER)
        │
11. Dashboard updates via WebSocket
```

### 6.2 Offline Operation Flow

```
1. Sensors measure → 2. ESP32 reads → 3. Evaluate risk → 4. DANGER detected
                                                              │
                                                              ├─ Trigger siren (instant)
                                                              ├─ Broadcast BLE
                                                              └─ Queue data locally
                                                                         │
5. Wi-Fi unavailable ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘
        │
6. Data stored in SPIFFS (flash memory)
        │
7. Continue monitoring (siren still active)
        │
8. Wi-Fi restored → 9. Upload queued data → 10. Cloud sync
```

### 6.3 Failure Handling Flow

```
Sensor Failure:
  ESP32 detects no change → Mark sensor faulty → Use other sensors
  → Send diagnostic alert → Continue operation

ESP32 Failure:
  Watchdog timer expires → Auto-reset → Resume operation
  OR Backup ESP32 takes over (if primary offline >2 min)

Cloud Failure:
  MQTT connection lost → Queue data locally → Siren still works
  → Retry connection → Upload when restored

Power Failure:
  Switch to battery → Continue operation (8-12 hours)
  → Send low battery alert → Graceful shutdown if critical
```

---

## 7. Security Design

### 7.1 Device Security

**Certificate-Based Authentication**:
- Each ESP32 has unique X.509 certificate
- Private key stored in secure flash
- Mutual TLS authentication with AWS IoT Core

**Secure Boot** (optional):
- ESP32 secure boot feature enabled
- Prevents unauthorized firmware

**OTA Security**:
- Firmware signed with private key
- ESP32 verifies signature before flashing

### 7.2 Communication Security

**MQTT over TLS**:
- TLS 1.2 minimum
- Strong cipher suites only
- Certificate pinning

**Data Encryption**:
- Payload encryption (optional, for sensitive data)
- AES-256 encryption

### 7.3 Cloud Security

**IAM Policies**:
- Least privilege principle
- Separate roles for Lambda, IoT, DynamoDB
- No hardcoded credentials

**API Security**:
- API keys for REST endpoints
- Rate limiting (1000 req/min per key)
- Input validation

**Data Security**:
- DynamoDB encryption at rest
- S3 encryption (if used for logs)
- VPC for Lambda (optional)

---

## 8. Deployment Design

### 8.1 Hardware Deployment

**Site Survey**:
1. Identify high-risk slopes
2. Mark sensor node locations (50-100m spacing)
3. Plan Wi-Fi coverage
4. Identify power sources

**Installation Steps**:
1. Mount weatherproof enclosure
2. Install sensors (rain, moisture, tilt)
3. Connect to ESP32
4. Power on and test
5. Configure Wi-Fi and AWS credentials
6. Verify siren audibility
7. Test end-to-end flow

**Calibration**:
- Soil moisture: Measure dry and saturated values
- Tilt sensor: Zero calibration on flat surface
- Rain sensor: Test with water spray

### 8.2 Cloud Deployment

**AWS Setup**:
1. Create IoT Things and certificates
2. Deploy Lambda functions (SAM/CloudFormation)
3. Create DynamoDB tables
4. Configure IoT Rules
5. Set up SNS topics and subscriptions
6. Deploy API Gateway
7. Host dashboard (S3 + CloudFront)

**Infrastructure as Code**:
```yaml
# CloudFormation template
Resources:
  LandslideDataTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: LandslideData
      AttributeDefinitions:
        - AttributeName: device_id
          AttributeType: S
        - AttributeName: timestamp
          AttributeType: N
      KeySchema:
        - AttributeName: device_id
          KeyType: HASH
        - AttributeName: timestamp
          KeyType: RANGE
      BillingMode: PAY_PER_REQUEST
```

### 8.3 Testing Strategy

**Unit Testing**:
- ESP32 firmware modules
- Lambda functions
- Frontend components

**Integration Testing**:
- Sensor → ESP32 → Cloud flow
- Alert delivery (SMS, email)
- Dashboard updates

**System Testing**:
- End-to-end scenarios
- Failure scenarios (offline, sensor failure)
- Load testing (100+ devices)

**Field Testing**:
- Deploy at test site
- Monitor for 1 week
- Adjust thresholds based on data
- Verify siren audibility

---

## 9. Monitoring & Maintenance

### 9.1 System Monitoring

**CloudWatch Metrics**:
- Lambda invocations, errors, duration
- DynamoDB read/write capacity
- IoT Core message count
- API Gateway requests

**Custom Metrics**:
- Device online/offline count
- Alert frequency by zone
- Battery levels
- Sensor health

**Alarms**:
- Device offline >5 minutes
- Lambda error rate >1%
- DynamoDB throttling
- Low battery (<3.3V)

### 9.2 Maintenance Procedures

**Regular Maintenance**:
- Monthly: Check battery levels, clean sensors
- Quarterly: Recalibrate sensors, test siren
- Annually: Replace batteries, firmware updates

**Troubleshooting**:
- Device offline: Check power, Wi-Fi, reset
- False alarms: Adjust thresholds, check sensor placement
- No alerts: Verify SNS subscriptions, phone numbers

---

## 10. Scalability Considerations

**Horizontal Scaling**:
- Add more sensor nodes (no code changes)
- DynamoDB auto-scales
- Lambda auto-scales

**Geographic Scaling**:
- Deploy in multiple AWS regions
- Use Route 53 for geo-routing
- Regional DynamoDB tables

**Feature Scaling**:
- Add new sensor types (modular design)
- Integrate ML models (Lambda layers)
- Mobile app (future)

---

## 11. Cost Optimization

**AWS Free Tier**:
- IoT Core: 250,000 messages/month free
- Lambda: 1M requests/month free
- DynamoDB: 25 GB storage free

**Cost Reduction**:
- Use on-demand pricing (no upfront)
- Set DynamoDB TTL (auto-delete old data)
- Optimize Lambda memory allocation
- Use S3 for long-term storage (cheaper than DynamoDB)

**Estimated Monthly Cost** (50 devices):
- IoT Core: ₹200
- Lambda: ₹100
- DynamoDB: ₹300
- SNS: ₹200
- API Gateway: ₹100
- Total: ~₹900-1500/month

---

## 12. Future Enhancements

1. **Machine Learning**:
   - Train LSTM model on historical data
   - Predict landslides 30-60 minutes in advance
   - Deploy model on AWS SageMaker

2. **LoRaWAN Integration**:
   - Replace Wi-Fi with LoRa for 10km+ range
   - Gateway at mine office
   - Lower power consumption

3. **Solar Power**:
   - 10W solar panel + charge controller
   - Eliminate battery replacement

4. **Mobile App**:
   - React Native app for workers
   - Offline maps with evacuation routes
   - Push notifications

5. **Advanced Analytics**:
   - Correlation with weather forecasts
   - Geological data integration
   - Risk prediction models

---

## Document Control

**Version**: 1.0  
**Date**: February 13, 2026  
**Author**: Development Team  
**Status**: Approved for Implementation
