```markdown
# Pertinent Information regarding Self Balancing Bot

A Self Balancing Bot is a two-wheeled robotic system that balances itself automatically using sensor feedback and control algorithms. The robot continuously measures its tilt angle and adjusts wheel motion to remain upright. This system works on the principle of an inverted pendulum where continuous correction is required to maintain stability.

| Reference Links |
|---|
| https://en.wikipedia.org/wiki/Inverted_pendulum |
| https://en.wikipedia.org/wiki/Self-balancing_unicycle |
| https://www.arduino.cc/ |

---

# Working Principle

| Step | Description |
|---|---|
| 1 | MPU6050 sensor measures tilt angle and angular velocity. |
| 2 | Microcontroller continuously reads sensor values. |
| 3 | Controller compares current tilt with desired upright position. |
| 4 | PID control algorithm calculates correction. |
| 5 | Motor driver sends control signals to motors. |
| 6 | Wheels rotate forward or backward to maintain balance. |

| References |
|---|
| https://en.wikipedia.org/wiki/PID_controller |
| https://www.instructables.com/Self-Balancing-Robot-PID-Control-Algorithm/ |

---

# Coordinate Systems Used in Self Balancing Robots

| Coordinate Type | Description | Application in Self Balancing Bot | Source |
|---|---|---|---|
| Cartesian Coordinates | Uses X, Y, and Z axes for motion and orientation measurement. | Tilt angle is measured using MPU6050 sensor axes. | https://en.wikipedia.org/wiki/Cartesian_coordinate_system |
| Angular Coordinate System | Uses angular displacement and rotational motion. | Robot balancing depends on correcting angular tilt. | https://en.wikipedia.org/wiki/Angular_displacement |
| Inverted Pendulum Model | Stability maintained using continuous correction. | Robot behaves like an inverted pendulum. | https://en.wikipedia.org/wiki/Inverted_pendulum |

---

# The Basic Components of a Self Balancing Robot

| Sl.No | Component | Description | Source |
|---|---|---|---|
| 1 | Chassis / Frame | Supports all robot components. | Custom Design |
| 2 | DC Gear Motors | Provides wheel motion and balancing movement. | https://en.wikipedia.org/wiki/DC_motor |
| 3 | Wheels | Helps in forward and backward balancing motion. | Standard Robotics Component |
| 4 | MPU6050 Sensor | Measures tilt angle and angular velocity. | https://www.invensense.com/products/motion-tracking/6-axis/mpu-6050/ |
| 5 | Motor Driver (L298N) | Controls motor speed and direction. | https://lastminuteengineers.com/l298n-dc-stepper-driver-arduino-tutorial/ |
| 6 | Arduino / ESP32 | Processes sensor data and controls balancing. | https://www.arduino.cc/ |
| 7 | Battery | Powers motors and electronics. | Standard Power Supply |
| 8 | Connecting Wires | Used for electrical connections. | Standard Electronics Component |
| 9 | Fasteners | Screws and nuts used for assembly. | Standard Hardware |

---

# Electric Actuators Used in Robotics

| Sl.No | Type | Description | Application in Our Project | Source |
|---|---|---|---|---|
| 1 | DC Gear Motors | High torque motors with gearbox. | Main balancing actuators. | https://en.wikipedia.org/wiki/DC_motor |
| 2 | Stepper Motors | Motors with discrete step rotation. | Not used because balancing requires smooth motion. | https://en.wikipedia.org/wiki/Stepper_motor |
| 3 | Servo Motors | Position controlled motors. | Not used due to limited wheel rotation. | https://en.wikipedia.org/wiki/Servomotor |
| 4 | BLDC Motors | Efficient brushless motors. | Not used because project requires simpler control. | https://en.wikipedia.org/wiki/Brushless_DC_electric_motor |
| 5 | Motor Drivers | Interface circuits for motors. | L298N used for motor control. | https://en.wikipedia.org/wiki/Motor_controller |

---

# Microcontrollers that can be Used in Our Project

| Sl.No | Microcontroller | Specifications | Why Used / Not Used | Source |
|---|---|---|---|---|
| 1 | Arduino Uno | Easy programming and simple control. | Used for implementing balancing algorithm. | https://www.arduino.cc/ |
| 2 | ESP32 | High speed with Wi-Fi and Bluetooth. | Can be used for wireless monitoring. | https://en.wikipedia.org/wiki/ESP32 |
| 3 | Teensy 4.1 | Very fast real-time processing. | Suitable for advanced balancing applications. | https://www.pjrc.com/store/teensy41.html |

---

# Control Algorithm Used in the Self Balancing Bot

| Term | Formula | Purpose |
|---|---|---|
| Proportional (P) | P = Kp × error | Corrects present tilt error. |
| Integral (I) | I = Ki × sum of error | Removes steady-state error. |
| Derivative (D) | D = Kd × rate of change of error | Reduces oscillation and overshoot. |
| Output | P + I + D | Final correction signal to motors. |

PID control helps the robot quickly respond to disturbances and maintain stable balancing.

| References |
|---|
| https://en.wikipedia.org/wiki/PID_controller |
| https://www.mathworks.com/discovery/pid-controller.html |

---

# Sensors Used in the Project

| Sensor | Function | Source |
|---|---|---|
| MPU6050 | Measures acceleration and angular velocity. | https://www.invensense.com/products/motion-tracking/6-axis/mpu-6050/ |

---

# General Information Sources

| Sl.No | Source |
|---|---|
| 1 | https://www.arduino.cc/ |
| 2 | https://en.wikipedia.org/wiki/PID_controller |
| 3 | https://en.wikipedia.org/wiki/Inverted_pendulum |
| 4 | https://en.wikipedia.org/wiki/MPU-6050 |
| 5 | https://lastminuteengineers.com/ |
| 6 | https://www.instructables.com/ |

---

# Our Project Components

| Sl.No | Component | Used In Our Project |
|---|---|---|
| 1 | Arduino Uno | Main controller |
| 2 | MPU6050 Sensor | Tilt sensing |
| 3 | L298N Motor Driver | Motor control |
| 4 | DC Gear Motors | Wheel actuation |
| 5 | Wheels | Robot movement |
| 6 | Acrylic Chassis | Structural support |
| 7 | Battery | Power supply |
| 8 | Connecting Wires | Electrical connections |
| 9 | Screws and Nuts | Mechanical assembly |

---

# Conclusion

The Self Balancing Bot demonstrates the application of control systems, embedded systems, sensors, and robotics. Using real-time sensor feedback and PID control, the robot automatically maintains stability. This project helps in understanding robotics, motion control, feedback systems, and embedded programming.
```
