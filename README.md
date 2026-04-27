# Automatic Fan Controller Based on Temperature

## Introduction
* Industrial motors operate continuously under heavy loads, leading to temperature rise.
* Overheating can damage motors, reduce efficiency, and create safety risks.
* This project presents an automatic cooling system using analog components.
* A thermistor senses temperature and activates a fan when required.
* The system is simple, reliable, and does not require microcontrollers.

---

## Overview
* The system monitors motor temperature in real-time.
* It uses a UA741 operational amplifier as a comparator.
* When temperature exceeds a preset value, a fan is automatically switched ON.
* When temperature decreases, the fan turns OFF automatically.

### Key Features
* Real-time temperature monitoring
* Automatic cooling control
* Low-cost analog design
* Energy efficient operation
* Easy to implement and maintain

---

## History / Background
* Traditional cooling systems required manual operation.
* With the development of operational amplifiers like UA741, automatic control became possible.
* Analog comparator circuits are widely used in industrial protection systems.
* This project uses basic analog electronics to achieve automation without digital complexity.

---

## Objectives
* To monitor motor temperature using an NTC thermistor
* To detect overheating conditions
* To automatically activate a cooling fan
* To protect industrial motors from thermal damage
* To design a simple and cost-effective system

---
## Stimulation

<p align="center">
  <img src="media/simulation.png" width="600">
</p>
## Methodology / Steps of Project

### Step 1: Temperature Sensing
* NTC thermistor is placed near the motor
* Resistance decreases as temperature increases

### Step 2: Voltage Divider
* Thermistor and resistor form a voltage divider
* Output voltage varies with temperature

### Step 3: Comparator Operation
* UA741 compares thermistor voltage with reference voltage
* Reference voltage is set using a potentiometer

### Step 4: Switching Action
* If temperature exceeds threshold:
  * Comparator output becomes HIGH
  * Transistor is activated

### Step 5: Fan Activation
* Transistor switches ON the fan
* Fan cools the motor

### Step 6: Automatic Reset
* When temperature drops:
  * Comparator output becomes LOW
  * Fan turns OFF

---

## Block Diagram

<p align="center">
  <img src="media/block_diagram.png" width="700">
</p>

### Description
* Temperature Sensor → Thermistor detects heat
* Comparator → UA741 compares voltages
* Switching Circuit → Transistor acts as switch
* Output → Fan for cooling

---





---

## Results

### Observations
* Automatic temperature detection achieved  
* Fan turns ON when temperature exceeds threshold  
* Fan turns OFF when temperature decreases  
* System operates reliably without manual control  

### Performance
* Accurate temperature sensing  
* Fast response time  
* Low power consumption  
* Stable operation  

---

## Working Principle
* Thermistor senses temperature changes
* Resistance decreases with increase in temperature
* Voltage at comparator input decreases
* When it crosses reference voltage:
  * UA741 output becomes HIGH
  * Transistor turns ON
  * Fan starts running
* When temperature reduces:
  * Output becomes LOW
  * Fan stops

---

## Applications
* Industrial motor protection
* Generator cooling systems
* Transformer temperature control
* Pumps and compressors
* Control panels and automation systems

---

## Advantages
* Low cost
* Simple design
* No programming required
* Reliable operation
* Energy efficient

---

## Future Scope
* Integration with digital sensors
* Use of microcontrollers for smart control
* IoT-based remote monitoring
* Automatic speed control of fan
* PCB design for compact implementation

---

## Conclusion
* The project successfully demonstrates an automatic temperature-based fan control system.
* It protects motors from overheating and improves safety.
* The system is simple, cost-effective, and efficient.
* It is suitable for real-world industrial applications.

---

