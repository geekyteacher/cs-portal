---
title: "Lesson 3: Sensors and automated control"
description: Learn how sensors measure physical properties and how monitoring and control systems use analogue data and feedback.
type: lesson
order: 3
draft: false
---

## Learning goals

- Describe the function of a sensor.
- Explain why analogue sensor readings require an ADC.
- Distinguish monitoring systems from control systems.
- Describe feedback loops.
- Select suitable sensors for common applications.

## 1. Sensors and analogue signals

A **sensor** is a device that measures a continuous physical property, such
as temperature, light, pressure, or gas concentration.

Real-world measurements vary smoothly over a range, so their electrical
values are **analogue**. A computer stores and processes binary digital
values, so an **Analogue-to-Digital Converter (ADC)** converts the sensor
voltage or current into digital values.

The main stages are:

1. A physical property affects the sensor.
2. The sensor produces an analogue electrical signal.
3. The ADC converts the signal to binary values.
4. The system stores or processes the digital values.

## 2. Monitoring systems

A **monitoring system** observes and records conditions. It may display
readings or sound an alarm if a value crosses a safe limit. It does not
normally change the environment itself.

Examples include:

- A hospital patient heart-rate monitor
- A weather station
- A burglar alarm
- An environment monitor that logs temperature and humidity

## 3. Control systems

A **control system** compares sensor readings with target values stored in
memory. It sends signals to an actuator to change the environment.

The changed environment affects the next sensor reading. This cycle is
called a **feedback loop**.

### Heating control example

1. A temperature sensor sends a reading to the computer.
2. The computer converts the analogue reading to digital data.
3. The computer compares it with the required temperature.
4. If the room is too cold, the system switches on a heater.
5. The temperature sensor detects the new temperature.
6. The system switches the heater off when the target is reached.

| Term | Role |
| --- | --- |
| Sensor | Measures the physical environment |
| ADC | Converts analogue readings to digital values |
| Processor | Compares readings with target values |
| Actuator | Changes the physical environment |
| Feedback | Uses the changed reading in the next control decision |

### Interactive control loop simulator

Explore the sensor-to-actuator process in greenhouse, irrigation, streetlight,
and chemical-vat examples. Change the readings and target values, switch
between control and monitoring, and step through the feedback loop.

<p><a href="/simulations/igcse-control-loop-simulator.html" target="_blank" rel="noopener">Open the interactive control loop simulator</a></p>

## 4. Essential sensors

| Sensor | What it measures | Example uses |
| --- | --- | --- |
| Temperature | Thermal energy in air, liquid, or material | Heating, refrigerators, reactors, greenhouses |
| Moisture | Water in soil or material | Irrigation |
| Humidity | Water vapour in air | Greenhouse misting, server rooms |
| Light | Ambient brightness, often using an LDR or photodiode | Street lights, car headlights, screen brightness |
| Infrared | Active: broken beams; passive: body heat radiation | Doors, motion alarms, industrial safety |
| Pressure | Force or gas/fluid pressure on a surface | Floor mats, weighbridges, tyre pressure, vessels |
| Acoustic/sound | Sound vibrations or noise level | Breaking-glass detection, water leaks |
| Gas | Concentration of a gas such as CO, CH4, or O2 | Air quality, exhaust testing, CO2 enrichment |
| pH | Acidity or alkalinity on a 0-14 scale | River pollution, pools, hydroponics |
| Magnetic field | Strength or change in a magnetic field | ABS wheel speed, compasses, door contacts |
| Accelerometer | Acceleration, tilt, vibration, or deceleration | Airbags, screen rotation, step counters |
| Proximity | Presence of an object without physical contact | Phone ear detection, parking sensors |
| Flow | Speed or volume moving through a pipe | Engines, water treatment |
| Level | Height of liquid or solid in a container | Tank overflow prevention |

## 5. Choosing a sensor

When answering a scenario, name the property being measured and a sensor
that detects it.

| Application | Suitable sensor | Reason |
| --- | --- | --- |
| Automatically switch on a street lamp at dusk | Light sensor | Detects falling ambient brightness |
| Detect a person entering a doorway | Passive infrared sensor or active infrared beam | Detects body heat or a broken beam |
| Stop a water tank from overflowing | Level sensor | Detects when water reaches a maximum height |
| Detect a wheel losing grip | Wheel-speed magnetic sensor | Measures changes in wheel rotation |
| Add water to dry soil | Moisture sensor | Measures water content in the soil |
| Detect dangerous carbon monoxide | Gas sensor | Measures gas concentration |
| Detect a liquid that is too acidic | pH sensor | Measures acidity |

## Practice

1. Explain why a microphone or temperature sensor needs an ADC in a computer
   system.
2. A nurse monitors a patient's heart rate but does not adjust the patient's
   treatment automatically. Explain whether this is monitoring or control.
3. Describe a feedback loop for an automatic greenhouse ventilation system.
4. A burglar wants to enter through a window. Suggest two sensors that might
   detect this and explain their operation.
5. Complete the table:

| Application | Sensor | Actuator |
| --- | --- | --- |
| Irrigate dry soil | | |
| Open a shop door as someone approaches | | |
| Stop a chemical tank from overflowing | | |
| Switch on road lighting at dusk | | |

6. Explain one way in which active infrared differs from passive infrared.

## Exit check

1. Why is analogue-to-digital conversion needed?
2. What is a target value?
3. What is the difference between a monitoring system and a control system?
4. Why is feedback important in a control system?
5. Which sensor could detect a sudden change in acceleration?
6. What output device might close a valve in a control system?

## Answers

<details>
<summary>Show answer guidance</summary>

1. The physical measurement is analogue and varies continuously. An ADC
   converts it into binary values the processor can store and compare.
2. This is monitoring, because it observes and displays or records the reading
   without automatically changing the environment or treatment.
3. A temperature sensor measures heat; the processor compares it with the
   target; an actuator opens the vents if too warm; the cooler air changes
   the next temperature reading; the vents close when the target is reached.
4. Pressure sensor in the frame or window, plus a magnetic door/window
   contact or vibration/acoustic sensor. Each measures a physical change when
   the window is disturbed.
5. Irrigation: moisture sensor and valve solenoid/pump. Door: proximity or
   active infrared sensor and motor. Tank: level sensor and valve actuator.
   Road lighting: light sensor and relay/controlling power to the lamps.
6. Active infrared emits a beam and detects interruption. Passive infrared
   detects infrared radiation produced by warm objects such as people.

</details>
