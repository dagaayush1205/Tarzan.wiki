# Tarzan
As mentioned previously this is a **Zephyr Project** designed for **Rudra's R25 rover** using **stm32 Nucleo h7a3zi-q microcontroller**. The name Tarzan (previously R2D2) was inspired from the movie *Tarzan: The Wonder Car*. Inspired by flight controllers used in drones, we designed Tarzan to function as the central controller for the entire rover, replacing a distributed system. This approach proved to be highly effective in various scenarios, offering better coordination, simplified communication, and streamlined control.

This documentation provides an in-depth overview of Tarzan’s development, covering its software and hardware architecture, the design and implementation process, as well as the challenges faced and solutions devised throughout the project.

## Key Features :heavy_check_mark: 
- **Sole Controller** for the rover 
- Modular **workqueue based architecture** 
- **Current protection** in control PCB for the microcontroller 
- **Inverse** Capabilities 
