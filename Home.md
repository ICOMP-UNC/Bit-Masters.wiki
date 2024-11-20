**Welcome to the "Apocalyptic Door Control System" Wiki**  

This project implements an intelligent and robust control system for a door designed for apocalyptic scenarios. Using an STM32 microcontroller, the OpenLibCM3 library, and the FreeRTOS real-time operating system, this system prioritizes safety, real-time performance, and efficiency in critical situations.  


### **What is this project about?**  
The system controls a reinforced door in a hostile environment. It features sensors to monitor environmental conditions, manual controls for users, and a motor to open and close the door. Additionally, it includes a fan with speed proportional to the temperature and an LED indicator to display the battery level. All of this operates within a real-time framework ensured by FreeRTOS, guaranteeing fast and reliable responses to critical events.  


### **Main Components**  

1. **STM32 Microcontroller**  
   - The core of the system, managing sensors, actuators, and control logic.  

2. **FreeRTOS**  
   - A real-time operating system that ensures efficient and prioritized execution of critical tasks.  

3. **OpenLibCM3 Library**  
   - A library for flexible and modular handling of STM32 peripherals.  

4. **Sensors**  
   - **Temperature:** Controls the proportional fan speed.  
   - **Motion:** Detects presence and potential intruders.  
   - **Fire:** Activates safety mechanisms in case of fire.  

5. **Actuators**  
   - **Door Motor:** Enables precise opening and closing.  
   - **Fan:** Adjusts its speed based on temperature.  
   - **Battery Level LED Indicator:** Represents battery charge level through proportional brightness.  

6. **Manual Controls**  
   - Allow users to open or close the door as needed.  


### **System Features**  

- **Real-Time Control:**  
  FreeRTOS ensures that critical tasks, such as fire detection or door closure, are given top priority.  

- **Modular Design:**  
  Clear separation between sensor functions, actuators, and control logic, making it easy to understand and maintain.  

- **Resilience:**  
  Designed to operate under extreme conditions and ensure user safety.  


### **What’s in this Wiki?**  

1. **System Architecture:**  
   - Block diagrams explaining component interactions.  

2. **Source Code:**  
   - Implementation in C using FreeRTOS and OpenLibCM3.  
   - Commented code for easy understanding and reuse.  

3. **Schematics and Diagrams:**  
   - Hardware connections (sensors, motor, LED, fan).  
   - Task flow and interrupt handling.  

4. **Installation Instructions:**  
   - Setting up FreeRTOS and OpenLibCM3 in your STM32 development environment.  
   - Steps to compile and upload the code to the microcontroller.  
