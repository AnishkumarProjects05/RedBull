# Requirements Document
## AI-Based Landslide Early Warning System

---

## 1. Project Overview

### 1.1 Project Name
AI-Based Landslide Early Warning System for Mines and Hilly Regions

### 1.2 Project Goal
Develop a low-cost, offline-first IoT system that detects landslide-prone conditions and alerts workers instantly to prevent casualties and property damage in mining areas.

### 1.3 Target Users
- Mine workers (primary beneficiaries)
- Mine safety officers
- Site managers and supervisors
- Mining company management
- Regulatory compliance teams

### 1.4 Problem Statement
Landslides in Indian mining areas cause significant loss of life and property due to:
- Lack of affordable early warning systems
- Dependence on cloud connectivity (unreliable in remote areas)
- Reactive rather than preventive monitoring
- Manual inspection limitations

---

## 2. Functional Requirements

### 2.1 Sensor Data Collection
**FR-1.1**: System shall continuously monitor rainfall intensity every 5 seconds
**FR-1.2**: System shall measure soil moisture levels with ±5% accuracy
**FR-1.3**: System shall detect ground tilt/movement with ±1° precision
**FR-1.4**: System shall timestamp all sensor readings
**FR-1.5**: System shall support multiple sensor nodes per mining zone

### 2.2 Edge Intelligence & Risk Evaluation
**FR-2.1**: System shall evaluate risk level (SAFE/WARNING/DANGER) locally on ESP32
**FR-2.2**: Risk evaluation shall complete within 1 second of sensor reading
**FR-2.3**: System shall use rule-based thresholds for classification:
  - DANGER: Rainfall >80% AND Moisture >70% OR Tilt >15°
  - WARNING: Rainfall >60% OR Moisture >60% OR Tilt >10°
  - SAFE: Below WARNING thresholds
**FR-2.4**: System shall calculate weighted risk score (0-100)
**FR-2.5**: System shall support threshold adjustment via remote configuration

### 2.3 Local Alert System (Offline)
**FR-3.1**: System shall trigger siren immediately (<1 second) when DANGER detected
**FR-3.2**: Siren shall be audible up to 500 meters
**FR-3.3**: System shall activate visual indicators (flashing LED)
**FR-3.4**: System shall broadcast BLE danger signal for worker smartphones
**FR-3.5**: Alert system shall function without internet connectivity
**FR-3.6**: Siren shall continue until risk level drops or manual override

### 2.4 Cloud Communication
**FR-4.1**: System shall transmit sensor data to AWS IoT Core via MQTT
**FR-4.2**: Data transmission shall occur every 30 seconds (configurable)
**FR-4.3**: System shall queue data locally if internet unavailable
**FR-4.4**: System shall upload queued data when connectivity restored
**FR-4.5**: System shall use TLS 1.2 encryption for all cloud communication
**FR-4.6**: System shall authenticate using X.509 certificates

### 2.5 Manager Alert System
**FR-5.1**: System shall send SMS alerts to registered managers on DANGER detection
**FR-5.2**: System shall send email alerts with location and severity details
**FR-5.3**: System shall escalate if alert not acknowledged within 5 minutes
**FR-5.4**: System shall support multiple alert recipients per zone
**FR-5.5**: System shall log all alert deliveries

### 2.6 Dashboard & Visualization
**FR-6.1**: Dashboard shall display all sensor nodes on interactive map
**FR-6.2**: Dashboard shall color-code zones: Green (SAFE), Yellow (WARNING), Red (DANGER)
**FR-6.3**: DANGER zones shall blink/animate for visibility
**FR-6.4**: Dashboard shall update in real-time (<10 seconds latency)
**FR-6.5**: Dashboard shall show historical graphs (24h, 7d, 30d)
**FR-6.6**: Dashboard shall display "Last Seen" timestamp for each node
**FR-6.7**: Dashboard shall show battery level and connectivity status
**FR-6.8**: Dashboard shall support filtering by zone, risk level, time range

### 2.7 Data Storage & Analytics
**FR-7.1**: System shall store all sensor readings in DynamoDB
**FR-7.2**: System shall retain data for minimum 1 year
**FR-7.3**: System shall generate daily/weekly summary reports
**FR-7.4**: System shall support data export (CSV/JSON)
**FR-7.5**: System shall provide trend analysis and pattern detection

### 2.8 System Configuration
**FR-8.1**: System shall support remote firmware updates (OTA)
**FR-8.2**: System shall allow threshold adjustment without hardware access
**FR-8.3**: System shall support adding/removing sensor nodes dynamically
**FR-8.4**: System shall maintain configuration backup in cloud

---

## 3. Non-Functional Requirements

### 3.1 Performance
**NFR-1.1**: Risk evaluation shall execute in <1 second
**NFR-1.2**: Siren activation latency shall be <1 second from DANGER detection
**NFR-1.3**: Dashboard shall load within 3 seconds
**NFR-1.4**: API response time shall be <500ms (95th percentile)
**NFR-1.5**: System shall support 100+ sensor nodes per deployment

### 3.2 Reliability & Availability
**NFR-2.1**: Local alert system shall have 99.9% uptime
**NFR-2.2**: System shall operate continuously for 8-12 hours on battery backup
**NFR-2.3**: ESP32 watchdog timer shall reset device if frozen
**NFR-2.4**: System shall support redundant sensor nodes per zone
**NFR-2.5**: Cloud downtime shall NOT affect local safety alerts

### 3.3 Safety & Fail-Safe
**NFR-3.1**: System shall default to DANGER state if all sensors fail
**NFR-3.2**: Local siren shall function independently of cloud connectivity
**NFR-3.3**: System shall log all failures and anomalies
**NFR-3.4**: System shall send diagnostic alerts for sensor/device failures
**NFR-3.5**: False negative rate shall be <1% (missed dangerous conditions)

### 3.4 Security
**NFR-4.1**: All cloud communication shall use TLS 1.2 or higher
**NFR-4.2**: Device authentication shall use X.509 certificates
**NFR-4.3**: Dashboard shall require username/password authentication
**NFR-4.4**: API endpoints shall use API key authorization
**NFR-4.5**: Sensitive data shall be encrypted at rest

### 3.5 Scalability
**NFR-5.1**: System shall scale to 1000+ sensor nodes
**NFR-5.2**: DynamoDB shall auto-scale based on load
**NFR-5.3**: Lambda functions shall handle concurrent executions
**NFR-5.4**: MQTT broker shall support 10,000+ concurrent connections

### 3.6 Usability
**NFR-6.1**: Dashboard shall be accessible on desktop and mobile browsers
**NFR-6.2**: System setup shall require <30 minutes per node
**NFR-6.3**: Configuration interface shall be intuitive (no coding required)
**NFR-6.4**: System shall provide clear error messages and diagnostics

### 3.7 Maintainability
**NFR-7.1**: Code shall follow industry best practices and be well-documented
**NFR-7.2**: System shall support remote diagnostics
**NFR-7.3**: Firmware updates shall be deployable without site visit
**NFR-7.4**: System shall log all operations for troubleshooting

### 3.8 Cost Efficiency
**NFR-8.1**: Hardware cost per node shall be <₹5,000
**NFR-8.2**: Cloud costs shall be <₹2,000/month for 50 nodes
**NFR-8.3**: System shall utilize AWS Free Tier where possible
**NFR-8.4**: Power consumption shall be <500mA average per node

---

## 4. Hardware Requirements

### 4.1 Sensor Node Components
- ESP32 microcontroller (dual-core, Wi-Fi, BLE)
- Rain sensor (analog output)
- Soil moisture sensor (capacitive, corrosion-resistant)
- MPU6050 tilt/motion sensor (I2C)
- Siren/buzzer (100+ dB)
- 18650 Li-ion battery (3.7V, 3000mAh)
- TP4056 charging module
- Weatherproof enclosure (IP65 rated)

### 4.2 Power Requirements
- Primary: 5V/2A USB adapter or solar panel
- Backup: Battery (8-12 hours runtime)
- Low power mode: <10mA in sleep

### 4.3 Environmental Specifications
- Operating temperature: -10°C to 60°C
- Humidity: 0-95% (non-condensing)
- Waterproof rating: IP65 minimum
- Shock resistance: Suitable for mining environment

---

## 5. Software Requirements

### 5.1 Embedded Software (ESP32)
- Language: C++ (Arduino framework)
- IDE: Arduino IDE or PlatformIO
- Libraries: WiFi, PubSubClient (MQTT), Wire (I2C), BLE
- RTOS: FreeRTOS (built into ESP32)

### 5.2 Cloud Infrastructure
- AWS IoT Core (MQTT broker)
- AWS Lambda (Python 3.11)
- AWS DynamoDB (NoSQL database)
- AWS API Gateway (REST API)
- AWS SNS (notifications)
- AWS CloudWatch (monitoring)

### 5.3 Dashboard Frontend
- HTML5, CSS3, JavaScript (ES6+)
- OpenLayers (map visualization)
- Chart.js (graphs)
- WebSocket (real-time updates)
- Responsive design (mobile-friendly)

### 5.4 Development Tools
- Git (version control)
- VS Code (code editor)
- Postman (API testing)
- AWS CLI (cloud management)

---

## 6. Communication Requirements

### 6.1 Local Communication
- Wi-Fi: 802.11 b/g/n (2.4GHz)
- Range: 100-300 meters
- BLE: Bluetooth 4.2 for offline alerts

### 6.2 Cloud Communication
- Protocol: MQTT over TLS
- Port: 8883 (secure MQTT)
- QoS: Level 1 (at least once delivery)
- Payload: JSON format

### 6.3 Network Requirements
- Minimum bandwidth: 10 kbps per node
- Latency tolerance: <5 seconds acceptable
- Intermittent connectivity: Supported (local queuing)

---

## 7. Deployment Requirements

### 7.1 Installation
- Sensor nodes installed at strategic locations (slopes, high-risk zones)
- Spacing: 50-100 meters between nodes
- Mounting: Secure to ground or structures
- Calibration: Initial sensor calibration required

### 7.2 Configuration
- Wi-Fi credentials provisioning
- AWS IoT endpoint configuration
- Zone name and GPS coordinates
- Alert recipient contact details

### 7.3 Testing
- Sensor accuracy verification
- Siren audibility test
- Connectivity test (Wi-Fi, MQTT)
- End-to-end alert flow test
- Battery backup test

---

## 8. Compliance & Standards

### 8.1 Safety Standards
- Comply with Indian mining safety regulations
- Follow DGMS (Directorate General of Mine Safety) guidelines
- Adhere to ISO 45001 (Occupational Health & Safety)

### 8.2 Data Privacy
- Comply with IT Act 2000 (India)
- Secure storage of personnel contact information
- Data retention policies

### 8.3 Environmental
- RoHS compliant components
- Proper disposal of batteries and electronics

---

## 9. Constraints & Assumptions

### 9.1 Constraints
- Limited internet connectivity in remote mining areas
- Power availability may be intermittent
- Harsh environmental conditions (dust, moisture, vibration)
- Budget constraints for small-scale mines
- Limited technical expertise at deployment sites

### 9.2 Assumptions
- Wi-Fi infrastructure available at mine site (or can be installed)
- Workers have smartphones for BLE alerts (optional)
- AWS account available for cloud services
- Basic electrical infrastructure for sensor node power
- Site has cellular coverage for SMS alerts

---

## 10. Success Criteria

### 10.1 Technical Success
- System detects 95%+ of dangerous conditions
- False alarm rate <10%
- Local alerts trigger within 1 second
- System operates 24/7 with <1% downtime

### 10.2 Business Success
- Cost per node <₹5,000
- Deployment time <1 day per zone
- Positive feedback from mine workers and management
- Reduction in landslide-related incidents

### 10.3 User Acceptance
- Workers trust and respond to alerts
- Dashboard provides actionable insights
- System requires minimal maintenance
- Easy to expand to additional zones

---

## 11. Future Enhancements (Out of Scope for MVP)

- Machine learning prediction models
- Solar panel integration
- LoRaWAN for extended range
- Mobile app for workers
- Integration with existing mine management systems
- Predictive maintenance for sensors
- Multi-language support
- Voice alerts in local languages

---

## 12. Approval & Sign-off

**Document Version**: 1.0  
**Date**: February 13, 2026  
**Prepared By**: Development Team  

**Stakeholder Approval**:
- [ ] Mine Safety Officer
- [ ] Technical Lead
- [ ] Project Manager
- [ ] Mining Company Management
