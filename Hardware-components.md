## **ADC**  
The ADC (Analog-to-Digital Converter) is a peripheral of the STM32 microcontroller. It features 12-bit resolution, allowing it to discriminate up to 4,096 signal levels (from 0 to 4,095). Its main characteristics are:  

- **12-bit Resolution:** Converts analog signals into digital values with high precision, distributed across 4,096 possible levels.  
- **Conversion Speed:** Operates at up to 1 Msps (one million samples per second) in fast conversion mode.  
- **Input Multiplexer:** Supports up to 16 input channels, enabling the measurement of multiple analog signals. These include external inputs and internal channels for monitoring the microcontroller's temperature or reference voltage.  
- **Operating Modes:**  
  - **Scan Mode:** Sequentially converts multiple input channels.  
  - **Continuous Mode:** Continuously converts the same channel, useful for constant monitoring applications.  
  - **Single Conversion Mode:** Performs a single conversion and stops.  
  - **Injected Mode:** Prioritizes specific channels for conversion, interrupting regular conversions.  
- **DMA Support (Direct Memory Access):** Automatically transfers converted data from the ADC to memory without CPU intervention, useful for processing or storing large datasets.  
- **Input Voltage Range:** Accepts a range of 0 V to the reference voltage (typically 3.3 V in the STM32F103C8T6).  
- **Configurable Sampling Time:** Adjustable to balance speed and precision, accommodating signals of varying frequencies.  
- **Trigger Configuration:** The ADC can start conversions triggered by hardware or software events, allowing data acquisition to be synchronized with system events, such as timers or external interrupts.  

#### **ADC Implementation in Our System**  
In our system, ADC channels 0, 1, 2, and 3 are used to connect various sensors:  
- **Temperature Sensor:** An analog temperature sensor is connected to one channel.  
- **Battery Level Potentiometer:** Another channel connects to a potentiometer simulating different battery levels for the door.  
- **Infrared Radiation Sensor:** Used to detect potential fires, connected to another channel.  
- **Motion Sensor:** The last ADC channel is connected to a motion sensor.  

The ADC's role is to obtain the analog values provided by the sensors and convert them into digital values, which are then scaled. Each element has a corresponding conversion factor to transform the ADC-obtained values into a 0–100 scale, based on the sensor's datasheet and its operating range.  

## **TIMER**  
Timers are versatile peripherals used for time-related tasks such as generating periodic signals, capturing events, and pulse-width modulation (PWM). Below is a detailed description of their structure and functionality, along with a specific section on PWM signal generation.  

#### **Types of Timers**  
- **General-Purpose Timers:** STM32F103C8T6 includes TIM2 and TIM3, configurable for basic timing and counting functions.  
- **Advanced Timers:** TIM1 offers additional features like advanced PWM output and event synchronization.  
- **Basic Timers:** TIM6 and TIM7 are suitable for generating constant interval interrupts.  

#### **Operating Modes**  
- **Up/Down Counting Mode:** Enables the timer to increment or decrement the counter value, useful for precise timing applications.  
- **Time Base Mode:** Functions as a simple timer to generate interrupts at specific intervals.  
- **Input Capture Mode:** Captures the time of external events, useful for measuring frequency or signal duration.  
- **Output Compare Mode:** Generates comparison events at specific times, controlling output pin states.  
- **PWM Mode:** Configures the timer to generate PWM signals (explained in detail below).  

#### **Clock Frequency**  
- Timers operate on the same peripheral clock (APB1 or APB2), divided by prescalers to configure counting frequency.  
- The maximum frequency depends on the system clock and prescaler settings.  

#### **Prescaler and Auto-Reload (ARR):**  
- The prescaler divides the input clock to adjust the timer's counting frequency.  
- The auto-reload register (ARR) defines the maximum count value before the counter resets, controlling cycle periods.  

#### **Interrupts and Events:**  
Timers can generate interrupts for specific events, such as counter overflows or capture/compare conditions.  

### **Pulse-Width Modulation (PWM)**  
PWM is a technique for controlling the duty cycle of a periodic signal, used for power, speed, or intensity control in applications like motor control and LED regulation. The STM32F103C8T6 timers support PWM generation with flexible configurations.  

#### **PWM Channels:**  
- Each timer can have multiple output channels (up to 4 for TIM1 and TIM2), each generating an independent PWM signal.  
- PWM channels allow adjusting the duty cycle for each output, providing multiple simultaneous PWM signals.  

#### **Duty Cycle Configuration:**  
- The PWM signal's duty cycle is defined by the compare register (CCR), specifying when the output changes state during each cycle.  
- The CCR value, combined with ARR, determines the duty cycle. For example, if ARR is 1000 and CCR is 500, the duty cycle is 50%.  

#### **PWM Frequency:**  
- The PWM signal frequency is determined by ARR and the prescaler. ARR adjusts the frequency independently of the duty cycle.  
- This allows for both high- and low-frequency applications.  

#### **PWM Modes:**  
- **PWM Mode 1:** Output is high when the counter is less than CCR and low otherwise.  
- **PWM Mode 2:** Output is low when the counter is less than CCR and high otherwise.  
Both modes support inverted polarity PWM signals.  

### **PWM Implementation in Our System**  
In our system, two PWM channels from Timer 1 are used, as the STM32F103C8T6 lacks an integrated digital-to-analog converter (DAC). PWM signals efficiently control two actuators:  
1. **Fan Speed:** One PWM output regulates the fan speed, dynamically adjusting power based on temperature.  
2. **Battery Level LED Brightness:** The second PWM output controls an LED, modulating its brightness to indicate battery charge levels.  

This PWM implementation simulates analog output without requiring a physical DAC, optimizing the board's resources for actuator control.

## **GPIO**

The GPIO (General Purpose Input/Output) in the STM32F103C8T6 microcontroller is a versatile peripheral that allows direct interaction with external components through configurable pins as digital inputs or outputs. The main features are detailed below:

**GPIO Ports:**
The STM32F103C8T6 has 35 GPIO pins distributed across several ports, primarily Port A, B, and C. Each port has independent control registers to manage the configuration of each pin.

**Operating Modes:**
- **Digital Input (Input):** Pins can be configured as general-purpose inputs, with the option to enable an internal pull-up or pull-down resistor.
- **Digital Output (Output):** Pins configured as outputs can be push-pull or open-drain. In push-pull mode, the pin can drive the signal both high and low; in open-drain mode, the pin can only drive low, ideal for data buses like I2C.
- **Alternate Function (Alternate Function):** Pins can be configured for special functions (USART, SPI, I2C, PWM, etc.), allowing the peripheral to directly manage the pin's state.
- **Analog Input (Analog Input):** Allows the pin to act as an input for the ADC, useful for reading analog signals.

**Output Speed:**
The GPIOs on the STM32F103C8T6 support output speed configurations at 10 MHz, 2 MHz, or 50 MHz, allowing the pins to adapt to the signal speed needs of the application.

**Configuration Registers:**
Each GPIO port has specific registers to configure the mode and speed of each pin individually. There are configuration registers for low and high pins (CRL and CRH), allowing detailed configuration of each pin group.

**External Interrupts:**
GPIOs can generate external interrupts, which allow detecting changes in the state of a pin (such as a rising or falling edge), ideal for applications that require an immediate response to external events.

**Bit-set/reset Operations:**
GPIOs include specific registers to set or clear individual pins without affecting the state of other pins on the port. This allows precise signal manipulation and is useful for reducing access time to the pins.

**Security and Locking:**
GPIO pins can be locked to prevent accidental changes to the configuration, which is useful in critical systems that require maintaining a fixed state for certain pins.

### **GPIO Implementation in Our System:**
In our system, the STM32F103C8T6 GPIO peripheral was used to configure various pins as input and output modes based on the needs of different modules. The input and output pins were used to connect several essential components: specific pins were configured as analog inputs for the ADC, and others as PWM outputs to control the system's actuators. Additionally, one pin was dedicated to motor control, two for switches present in the system, and another pin was assigned to activate an alarm, allowing a signal to be emitted in case of alert conditions. This GPIO configuration allows efficient management of multiple input and output devices, maximizing the system's functionality.

## **UART**

The UART (Universal Asynchronous Receiver-Transmitter) in the STM32F103C8T6 microcontroller is a serial communication peripheral that enables asynchronous data transmission and reception, without requiring a shared clock signal between devices. This interface is particularly useful for connecting the microcontroller with other systems or modules, such as PCs, sensors, wireless communication modules, and other microcontrollers. The main features are:

**Data Transmission and Reception:**
UART allows sending and receiving data in the form of bytes. Transmission and reception are independent and performed through specific registers, enabling full-duplex communication (simultaneous transmission and reception).

**Transmission Speed (Baud Rate):**
UART supports a wide range of transmission speeds, which can be configured by adjusting the clock prescaler value. This allows adapting the communication speed to the application's needs, from low speeds for communications with low data loss to high speeds for fast transfers.

**Data Format:**
The UART of the STM32F103C8T6 supports parity configurations (even, odd, or no parity), adjustable word length (8 or 9 bits), and the number of stop bits (1 or 2). This provides flexibility to integrate with different devices requiring specific data formats.

**Flow Control:**
The microcontroller includes the option to use hardware flow control through the RTS (Request to Send) and CTS (Clear to Send) signals. This mechanism helps prevent data loss in communications where devices must coordinate the flow of information.

**Interrupt Handling:**
UART can generate interrupts on important events, such as the completion of transmission, data reception, or parity errors. These interrupts allow the microcontroller to respond quickly to communication events, improving efficiency and reducing CPU workload.

**DMA Mode (Direct Memory Access):**
UART is compatible with DMA, which allows transferring data directly between UART and memory without CPU intervention. This is useful for applications requiring high-volume or high-speed data transfers.

**Error Detection:**
UART includes mechanisms for detecting parity errors, framing errors (when the start and stop bits are not properly aligned), and overrun errors, which occur if a new byte is received before the previous one is processed.

**Support for Special Modes:**
In addition to its normal operation, UART can be configured in special communication modes, such as multiprocessor communication mode and half-duplex communication mode, providing more options for specific applications.

### **UART Implementation in Our Module:**
In our module, UART is integrated with the ADC of the STM32F103C8T6 to perform continuous monitoring and logging of the data measured by the sensors. The ADC captures analog signals from the sensors connected to the system, converting them to digital values. These digital values are then sent via UART, allowing the data to be transmitted to an external device, such as a PC or storage module, for detailed logging of sensor readings. This interaction between UART and the ADC allows centralizing and analyzing the information efficiently, facilitating real-time tracking of measurements.

## **DMA**

DMA (Direct Memory Access) in the STM32F103C8T6 microcontroller is a peripheral that enables data transfer between memory and the microcontroller's peripherals, or between different memory areas, without direct CPU intervention. This allows the CPU to be freed from data transfer tasks, optimizing system performance and reducing the CPU cycle usage for repetitive data transfer operations. Its features include:

**High-Speed Transfers:**
DMA allows fast and efficient data transfer, as it does not require constant CPU intervention. This is especially useful for large data volume transfers, such as those involving ADC, DAC, UART, SPI, or memory.

**Channels and Streams:**
The STM32F103C8T6 offers up to 7 DMA channels, each associated with a specific peripheral or memory area. Channels can operate independently, enabling concurrent transfers. The DMA has a controller that organizes and manages requests for each channel.

**Transfer Modes:**
DMA supports several transfer modes, such as:
- **Memory-to-Memory Transfer:** Data transfer between two memory areas (RAM or peripherals).
- **Memory-to-Peripheral Transfer:** Sending data from memory to a peripheral, like sending data from RAM to UART.
- **Peripheral-to-Memory Transfer:** Receiving data from a peripheral and storing it in memory, like reading data from ADC or SPI into RAM.

**Addressing Modes:**
DMA can be configured to operate in either incremental or circular addressing modes, depending on the application:
- **Incremental Addressing:** Used to transfer a continuous sequence of data (e.g., from a memory buffer to a peripheral).
- **Circular Mode:** Ideal for fixed-size buffers where data is overwritten in a continuous cycle, like in ADC data capture.

**Interrupts and Transfer Complete Flag:**
DMA generates interrupts when a transfer is completed or when an error occurs. This allows the microcontroller to respond automatically when data transfer is finished, without constantly checking the transfer status. It also has a transfer complete flag that indicates when data has been successfully transferred.

**Flexible Configuration:**
DMA in the STM32F103C8T6 allows configuring several parameters, such as the data size to transfer (8 bits, 16 bits, 32 bits), transfer priority (high or low), and activation mode (software or peripheral event).

**Performance Optimization:**
Thanks to DMA, the CPU can continue with other tasks while data transfers are performed in parallel, improving overall system performance. This is particularly useful in applications requiring the processing of large amounts of data, such as ADC signal acquisition, UART data transmission, or reading/writing external memory.

### **DMA Implementation in Our System:**
In our system, DMA (Direct Memory Access) is used to optimize data transfers and improve overall system efficiency. DMA enables automatic data transfers between peripherals and memory, freeing the CPU from these tasks and allowing it to focus on other system operations.

First, DMA is used to transfer sensor readings from the ADC (Analog-to-Digital Converter). These sensors include a temperature sensor, motion sensor, infrared sensor, and a potentiometer. The ADC converts the sensors' analog signals into digital data, which is then stored in memory for later processing. Thanks to DMA, these transfers are done efficiently without constant CPU intervention.

Additionally, DMA is used for transferring values to the PWM. These values are sent to control the fan speed and the brightness of an LED indicating the battery status. Using DMA for these transfers ensures that PWM control values are updated accurately and timely without overloading the CPU.

Once the sensor data has been processed and transformed, DMA also handles transferring this data via UART to be sent to other devices or logged in a monitoring system. This allows measured data to be transmitted efficiently and without delays, improving communication in the system.

In summary, DMA in our system facilitates data transfer between ADC sensors, PWM control, and UART data transmission, improving the overall system performance by allowing these operations to be done efficiently without constant CPU intervention. This optimizes both processing and communication, ensuring that all functions run smoothly without overloading the microcontroller's resources
