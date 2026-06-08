```markdown id="h2wq8n"
# Pertinent Information regarding Self Balancing Bot

A Self Balancing Bot is a two-wheeled robotic system that can automatically balance itself in an upright position using sensor feedback and control algorithms. The bot continuously detects its tilt angle and corrects its position by rotating the wheels in the required direction. This project is based on the concept of an inverted pendulum system, where continuous correction is required to maintain stability.

Reference Links:
- https://en.wikipedia.org/wiki/Inverted_pendulum
- https://en.wikipedia.org/wiki/Self-balancing_unicycle

---

# Working Principle

- The MPU6050 sensor measures the tilt angle and angular velocity of the robot.
- The microcontroller continuously reads the sensor data.
- The controller compares the current tilt angle with the desired upright position.
- PID control algorithm calculates the correction required.
- Motor driver sends signals to the DC motors.
- The wheels rotate forward or backward to balance the robot automatically.

Reference Links:
- https://www.arduino.cc/
- https://en.wikipedia.org/wiki/PID_controller
- https://www.instructables.com/Self-Balancing-Robot-PID-Control-Algorithm/

---

# Coordinate Systems Used in Self Balancing Robots

| Coordinate Type | Description | Application in Self Balancing Bot | Source |
|---|---|---|---|
| Cartesian Coordinates | Uses X, Y, and Z axes for motion and orientation measurement. | The tilt angle of the robot is measured along the X and Y axes using MPU6050. | https://en.wikipedia.org/wiki/Cartesian_coordinate_system |
| Angular Coordinate System | Uses angular displacement and rotational motion. | Robot balancing depends on correcting angular tilt from the vertical axis. | https://en.wikipedia.org/wiki/Angular_displacement |
| Inverted Pendulum Model | A control system where stability is maintained by continuous correction. | The robot behaves like an inverted pendulum and balances itself using wheel motion. | https://en.wikipedia.org/wiki/Inverted_pendulum |

---

# The Basic Components of a Self Balancing Robot

| Sl.No | Component | Description | Source |
|---|---|---|---|
| 1 | Chassis / Frame | Acrylic frame that supports all robot components. | Custom Design |
| 2 | DC Gear Motors | Provide wheel motion for balancing and movement. | https://en.wikipedia.org/wiki/DC_motor |
| 3 | Wheels | Help the robot move forward and backward during balancing. | Standard Robotics Component |
| 4 | MPU6050 Sensor | Measures tilt angle and angular velocity. | https://www.invensense.com/products/motion-tracking/6-axis/mpu-6050/ |
| 5 | Motor Driver (L298N) | Controls motor direction and speed. | https://lastminuteengineers.com/l298n-dc-stepper-driver-arduino-tutorial/ |
| 6 | Microcontroller | Arduino / ESP32 processes sensor data and controls balancing. | https://www.arduino.cc/ |
| 7 | Battery / Power Supply | Supplies power to motors and electronics. | Standard Power Supply |
| 8 | Connecting Wires | Used for electrical connections. | Standard Electronics Component |
| 9 | Fasteners | Screws, nuts, and spacers used for assembly. | Standard Hardware |

---

# Electric Actuators Used in Robotics

| Sl.No | Type | Description | Application in Our Project | Source |
|---|---|---|---|---|
| 1 | DC Gear Motors | Motors with gearbox for higher torque and controlled speed. | Used as the main actuators for balancing motion. | https://en.wikipedia.org/wiki/DC_motor |
| 2 | Stepper Motors | Rotate in precise angular steps. | Not used because DC motors provide smoother balancing response. | https://en.wikipedia.org/wiki/Stepper_motor |
| 3 | Servo Motors | Motors with built-in position control. | Not used due to limited wheel rotation. | https://en.wikipedia.org/wiki/Servomotor |
| 4 | BLDC Motors | Efficient brushless motors with electronic commutation. | Not used because the project requires simpler control. | https://en.wikipedia.org/wiki/Brushless_DC_electric_motor |
| 5 | Motor Drivers | Interface circuits for controlling motors safely. | L298N motor driver is used in the project. | https://en.wikipedia.org/wiki/Motor_controller |

---

# Microcontrollers that can be Used in Our Project

| Sl.No | Microcontroller | Specifications | Why Used / Not Used | Source |
|---|---|---|---|---|
| 1 | Arduino Uno | Easy to program and suitable for beginner robotics projects. | Used for implementing the balancing algorithm. | https://www.arduino.cc/ |
| 2 | ESP32 | Fast processor with Wi-Fi and Bluetooth support. | Can be used for wireless monitoring and advanced control. | https://en.wikipedia.org/wiki/ESP32 |
| 3 | Teensy 4.1 | Very high processing speed and efficient real-time control. | Suitable for high-speed balancing applications. | https://www.pjrc.com/store/teensy41.html |

---

# Control Algorithm Used in the Self Balancing Bot

| Term | Formula | Purpose |
|---|---|---|
| Proportional (P) | P = Kp × error | Corrects the current tilt error. |
| Integral (I) | I = Ki × sum of error | Removes steady-state balancing error. |
| Derivative (D) | D = Kd × rate of change of error | Reduces oscillation and improves stability. |
| Output | P + I + D | Final motor correction signal. |

PID control is used because it allows the robot to quickly respond to disturbances and maintain stable balancing.

Reference Links:
- https://en.wikipedia.org/wiki/PID_controller
- https://www.mathworks.com/discovery/pid-controller.html

---

# Sensors Used in the Project

| Sensor | Function | Source |
|---|---|---|
| MPU6050 | Measures acceleration and angular velocity for balancing control. | https://www.invensense.com/products/motion-tracking/6-axis/mpu-6050/ |

---

# General Information Sources

- https://www.arduino.cc/
- https://en.wikipedia.org/wiki/PID_controller
- https://en.wikipedia.org/wiki/Inverted_pendulum
- https://en.wikipedia.org/wiki/MPU-6050
- https://lastminuteengineers.com/
- https://www.instructables.com/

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

The Self Balancing Bot demonstrates the application of control systems, sensors, embedded systems, and robotics. The project uses real-time sensor feedback and PID control to maintain stability automatically. This project helps in understanding concepts such as feedback control systems, motion control, robotics, and embedded programming.
```
