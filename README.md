# Smart-Pedestrian-Traffic-Control-System-using-Arduino-UNO:

Project Description:

   Traffic Light with Button System is a smart traffic control project that uses a push button to manage vehicle and pedestrian traffic safely.
Normally, the traffic signal remains green for vehicles. When a pedestrian presses the button, the system detects the request and changes the 
traffic lights in sequence (Green → Yellow → Red). During the red signal, pedestrians can safely cross the road. After a predefined time, 
the signal returns to green and normal traffic flow resumes.This project demonstrates the use of microcontrollers, LEDs, and push buttons to
create an interactive traffic management system. It helps in understanding digital input/output control, timing operations, and real-world automation applications.

Components Used:

-Arduino Uno
-Red LED
-Yellow LED
-Green LED
-Push Button
-Resistors
-Breadboard
-Jumper Wires

Working Principle 🚦:

-The system starts with the Green LED ON, allowing vehicles to move normally.
-The controller continuously monitors the push button status.
-When a pedestrian presses the button, the system registers the crossing request.
-The Green LED turns OFF and the Yellow LED turns ON for a few seconds to warn vehicles.
-After the warning period, the Red LED turns ON, indicating vehicles must stop.
-Pedestrians can safely cross the road while the red signalearning Outcomes
-Understand the basics of traffic signal automation.
-Learn how to use push buttons as input devices.
-Gain experience in controlling LEDs using ESP32/Arduino.
-Understand digital input and output operations.
-Develop basic embedded programming skills.
-Learn the concept of real-time control systems.
-Improve circuit design and troubleshooting skills.
-Understand practical applications of automation in daily life. is active.
-After the crossing time expires, the Red LED turns OFF.
-The signal returns to Green LED ON, and normal traffic flow resumes.
-The system then waits for the next button press and repeats the process.

Technology Used 🚦:

-Embedded Systems – For controlling and automating the traffic signal operation.
-Arduino Microcontroller – Acts as the main processing unit.
-Digital Input Technology – Used to read the pedestrian push button status.
-Digital Output Control – Used to control Red, Yellow, and Green LEDs.
-IoT (Optional) – ESP32 can be connected to the internet for remote monitoring and control.
-C/C++ Programming – Used to develop the control logic in the Arduino IDE.
-Real-Time Control System – Ensures timely and sequential traffic signal operation.

Learning Outcomes🚦:

-Understand the basics of traffic signal automation.
-Learn how to use push buttons as input devices.
-Gain experience in controlling LEDs using ESP32/Arduino.
-Understand digital input and output operations.
-Develop basic embedded programming skills.
-Learn the concept of real-time control systems.
-Improve circuit design and troubleshooting skills.
-Understand practical applications of automation in daily life.

Real-World Applications 🚦:

-Pedestrian Crosswalks -School Zones
-Hospitals and Public Areas
-Smart City Traffic Systems
-Shopping Malls and Commercial Areas 
-Railway Crossings 
-Industrial Campuses 
-Residential Communities 

Project Files 📁:
-Source Code (.ino) – Arduino program for traffic light control.
-Circuit Diagram – Shows the connection between Arduino, LEDs, and push button.
-Simulation File – Wokwi project link or simulation setup.
-Project Report – Documentation of project overview, components, working principle, and results.
-Output Screenshots – Images of the simulation or hardware output.
-README.md – Project description and usage instructions for GitHub.

Future Improvements 🚦:
-Add a countdown timer for pedestrians.
-Implement IoT-based remote monitoring.
-Use sensors for automatic pedestrian detection.
-Add emergency vehicle priority control.
-Use solar power for energy-efficient operation.
