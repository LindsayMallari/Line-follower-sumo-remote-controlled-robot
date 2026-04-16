# Hybrid Autonomous Line Follower & RC Robot

## 1. Introduction
The objective of this project is to design and implement a dual-mode robotic platform that integrates autonomous navigation with manual remote control. Built on the **Arduino Uno** architecture and powered by the **SparkFun TB6612FNG** motor driver, this robot demonstrates the practical application of infrared (IR) reflectance sensing and Bluetooth-based wireless communication. This project serves as a comprehensive study of embedded systems, real-time sensor integration, and logic-level protection.

## 2. Project Description
This robot features a differential drive system with two distinct operational modes:
* **Autonomous Mode:** Utilizes a **5-channel IR sensor array** to detect path contrast. The system processes these inputs using weighted logic to determine lateral displacement, allowing the robot to follow a dark line with precision.
* **RC Mode:** Allows for manual override via the **HC-05 Bluetooth module**. In this mode, the robot translates serial commands from a smartphone application into motor movements (Forward, Backward, Left, Right, Stop).

A critical technical feature of this build is the implementation of an **in-line voltage divider**, ensuring that the 5V signals from the Arduino do not damage the 3.3V sensitive logic of the Bluetooth module.

## 3. Hardware Components

| Category | Component | Quantity | Role |
| :--- | :--- | :--- | :--- |
| **Microcontroller** | Arduino Uno R3 | 1 | System Brain |
| **Motor Driver** | SparkFun TB6612FNG | 1 | MOSFET H-Bridge |
| **Sensors** | 5-Channel IR Array | 1 | Path Tracking |
| **Communication** | HC-05 Bluetooth (6-pin) | 1 | Wireless Link |
| **Actuators** | 6V DC Geared Motors | 2 | Locomotion |
| **Passive** | 1kΩ & 2kΩ Resistors | 1 Set | Voltage Protection |
| **Power** | 7.4V LiPo / 4x AA | 1 | Main Power Supply |

---

## 4. Communication System Overview
The communication architecture relies on **UART (Universal Asynchronous Receiver-Transmitter)** via the HC-05 module. To protect the hardware, a voltage divider is placed on the Arduino’s TX line to step down the 5V signal to the 3.3V required by the Bluetooth module.

### Voltage Divider Calculation
The following formula was used to design the signal step-down circuit:

$$V_{out} = V_{in} \cdot \frac{R_2}{R_1 + R_2}$$

With $R_1 = 1000\Omega$ and $R_2 = 2000\Omega$:
$$V_{out} = 5V \cdot \frac{2000}{1000 + 2000} \approx 3.33V$$

### Importance of the Communication System
* **Dynamic Interfacing:** Allows the user to toggle between autonomous and manual modes wirelessly.
* **Safety & Override:** Provides a remote "kill switch" and manual control in environments where the autonomous line-following logic might be compromised.
* **Signal Integrity:** The use of hardware-level protection (resistor divider) ensures the long-term reliability of the wireless module.

---

## 5. Conclusion
This project successfully integrates autonomous navigation with wireless remote control. The **SparkFun TB6612FNG** motor driver proved highly efficient, providing smooth acceleration and directional control without the heat issues associated with older drivers. The **5-channel IR array** allowed for stable path tracking, and the custom wireless communication setup demonstrated a safe way to interface different logic levels within a single robotic system. Future iterations could involve implementing PID control to further refine the autonomous steering response.
