# Overview
Tarzan is built on **Zephyr 4.0 API** (as of March 28, 2025) and features a unique **work-queue-based architecture** leveraging Zephyr’s APIs. This section covers all details of the code structure, Zephyr, the Nucleo board, along with other key architectural details.

## Why Zephyr?
Zephyr was previously used in R24 in building [kyvernitis](https://github.com/waseemR02/kyvernitis) which turned out to be very successful. This code base relies on kyvernitis for the drive libraries. The key reasons for using zephyr :- 

1. **Wide range of API's** for pwm, steppers, uart, workqueus, timers, etc. really help in developing a very modular and efficient code architecture to control different subsystems. 
2. Zephyr uses **overlay files** which are an abstraction of devicetree. Use of overlay files makes it really easy to configure hardware peripherals, and in rare case of changing the microcontrollers it will help the shift seamless and easy. 
3. **West**, Zephyr’s meta-tool, simplifies the development process by allowing the microcontroller to be **flashed** with a **single command** making frequent updates seamless. Additionally, it provides built-in support for debugging and building, streamlining workflow and improving efficiency.
4. Thorough, well-structured, and highly detailed [documentation](https://docs.zephyrproject.org/latest/index.html) along with samples code bases for it's APIs. 
5. It also supports a wide range of development boards.

While Zephyr is a highly versatile and robust RTOS, I would recommend using Arduino and its IDE for smaller projects. Setting up and debugging Zephyr project can be time-consuming for simple tasks that Arduino can handle quickly and efficiently. For larger, more complex applications, however, Zephyr’s flexibility and scalability makes it a powerful choice.

## Architecture 
In the early stages of Tarzan, we followed the traditional **"Arduino-based"** architecture, where **all core processes were placed within an indefinitely running `while` loop**, sequentially calling other functions as needed. Well there is nothing wrong with this code flow and is also used in a lot of different small and big scale hardware projects, there were two key reasons for moving away from this approach:

1. Since everything is dumped in a single loop adding new features to the code it very difficult and can easily lead to break down of the other functionalities which makes it harder and time consuming to debug. 
2. This approach follows a sort of linear flow, where functions are called sequentially, one after another. As a result, coordinating multiple subsystems and functions to operate simultaneously becomes challenging.

<img src="https://github.com/user-attachments/assets/9061b05f-b4e3-4791-870f-ba49d64854b9" height="400" width="300" align=right>

### What is Work-queue?
To tackle this problem described above we came up with a **queue based architecture** by utilizing zephyr's [workqueue](https://docs.zephyrproject.org/latest/kernel/services/threads/workqueue.html) API. Core Idea :-
1. This architecture divides core functionalities into different tasks.
2. These tasks are added to a dedicated queue and executed when a specific condition is met, such as receiving a command or triggering a timer. While this queue operates independently of Zephyr's system queue, tasks can also be pushed onto the system queue if needed.
3. A dedicated thread handles task execution, enabling faster and more efficient processing.
4. Once a task is completed, it is removed from the queue, allowing the next task to execute seamlessly. The process continues dynamically as new tasks are added.

### Stepper Library
In the R25 rover, the arm was entirely driven by stepper motors, which needed to operate at 60–90 RPM. Initially, we implemented a basic control logic that toggled a GPIO pin on and off continuously with a delay between pulses. While this approach did make the stepper motor move, it was extremely slow, achieving only 1–2 RPM.

After debugging, we discovered that the issue stemmed from Zephyr’s API sleep function, which introduced significant delays. A 50-microsecond sleep was actually taking 200 microseconds to execute, severely limiting the stepper’s speed.

To resolve this, we decided to rewrite the [Arduino ContinuousStepper](https://github.com/bblanchon/ArduinoContinuousStepper) library for our project. This optimization proved highly effective, allowing us to achieve speeds of 90–100 RPM.

(The recorded stepper pulse can be viewed using the files in repo at misc/sample_data using [pulseview](https://sigrok.org/wiki/PulseView))

### Inverse Kinematics 
To operate the arm with greater precision and control we decided to implement inverse kinematics. The src code was **generated using MATLAB** which can be viewed at https://github.com/dagaayush1205/Baahubali.

Initially, we used an **IMU to calculate the arm's angle** for kinematics. However, despite extensive testing, the IMU failed to initialize and function correctly. We suspected this was due to the long wiring between the arm and the control PCB, as I²C has a **practical limit of 5 meters**. We even attempted to mitigate this issue by adding a pull-up resistor, but it didn’t resolve the problem.

As a result, we abandoned the IMU approach and instead relied on the **step count** of the stepper motors, which was already being precisely tracked, along with **limit switches**. The idea was to move the arm links to their end positions, where they would trigger the limit switches, establishing a reference angle. From there, the step count of the stepper motors was used to accurately calculate the arm’s movement.

### Communication
To control the rover, we opted for an RC transmitter, **Taranis QX7**, instead of sending commands over Wi-Fi. This approach offered several advantages: it eliminated the need for Wi-Fi setup during testing and operation, provided a longer range, and allowed access to multiple configurable channels on the transmitter.

On the Nucleo side, we used a **SBUS** receiver. SBUS is a highly reliable protocol that transmits 16 channels as a single packet and includes parity checking, which helps detect and handle incorrect packets. For more details on SBUS decoding, you can explore our implementation in the lib directory of Tarzan or check out this [repository](https://github.com/bolderflight/sbus/tree/main).

The Nucleo further communicates with the base station using a telemetry module and a USB connection (using CDC-ACM uart) to the onboard LattePanda computer. To ensure efficient and secure communication, we structured the transmitted variables into a struct and used the **COBS** (Consistent Overhead Byte Stuffing) protocol and added **CRC checking** for error detection.