# 🖥️ Microprogrammed vs Hardwired Control Unit

An interactive educational web project comparing the two primary types of CPU control unit designs: Microprogrammed and Hardwired Control Units.

## 🎯 Project Overview

This project provides a comprehensive comparison of control unit architectures in computer organization. It includes detailed explanations, comparison tables, and an interactive quiz to test understanding.

## 📚 What is a Control Unit?

The Control Unit (CU) is a fundamental component of the CPU that directs all operations within a computer system. It generates control signals to coordinate the execution of instructions.

## 🔄 Two Types of Control Units

### Hardwired Control Unit
- Uses fixed logic circuits (gates, flip-flops)
- Faster execution speed
- Difficult to modify or update
- Suitable for RISC processors
- Lower cost for high-volume production

### Microprogrammed Control Unit
- Uses microinstructions stored in control memory
- Flexible and easy to modify
- Slower due to memory access time
- Suitable for CISC processors
- Easier to design and debug

## 📊 Comparison Table

| Feature | Hardwired | Microprogrammed |
|---------|-----------|-----------------|
| Speed | Fast | Slow |
| Flexibility | Low | High |
| Design Complexity | Complex | Simple |
| Modification | Difficult | Easy |
| Cost | High for design | Moderate |
| Applications | RISC, Gaming CPUs | CISC, Embedded |

## 🎮 Interactive Features

- **Navigation Bar** - Easy access to all sections
- **Comparison Table** - Visual comparison of features
- **Quick Quiz** - Test your knowledge
- **Responsive Design** - Works on all devices

## 🌐 Live Demo

Open `index.html` in any modern web browser to view the project.

## 🛠️ Technologies Used

- HTML5
- CSS3 (Flexbox, Grid, Animations)
- JavaScript (ES6)
- FontAwesome Icons

## 📁 File Structure

┌─────────────────────────────────────────────────────────────┐
│ USER INTERFACE LAYER │
│ (Web Dashboard / Mobile App) │
└─────────────────────────┬───────────────────────────────────┘
│ HTTPS/WebSocket
┌─────────────────────────▼───────────────────────────────────┐
│ CLOUD PLATFORM │
│ (Data Storage & Processing) │
└─────────────────────────┬───────────────────────────────────┘
│ WiFi
┌─────────────────────────▼───────────────────────────────────┐
│ SEMANTIC LAYER │
│ (JSON Format Conversion & Mapping) │
└─────────────────────────┬───────────────────────────────────┘
│
┌─────────────────────────▼───────────────────────────────────┐
│ EDGE LAYER │
│ (Arduino UNO R4 WiFi) │
└─────────────┬──────────────┬──────────────┬─────────────────┘
│ │ │
┌─────────▼───┐ ┌───────▼────┐ ┌─────▼──────┐
│ Ultra Sonic │ │ IR Sensor │ │ LED │
│ Sensor │ │ │ │ / Servo │
└─────────────┘ └────────────┘ └────────────┘



## 📝 Semantic Data Format (JSON)

```json
{
  "device_id": "sensor_01",
  "device_type": "ultrasonic",
  "timestamp": "2026-04-11T10:30:00Z",
  "data": {
    "distance_cm": 25.4,
    "status": "active"
  },
  "unit": "metric"
}
