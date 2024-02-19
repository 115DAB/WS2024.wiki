**Group 11: Felipe Andrade (604878173), Elona Khoshaba (805585709), Andrew Polonsky (405568919)**

# Introduction
As US energy demands increase alongside extreme weather conditions, it is paramount to have robust, reliable, and efficient electrical power distribution systems across the nation. Traditional power grids rely primarily on one source of centralized electricity generation – fossil fuels – which limits their flexibility and increases their vulnerability to outages [1]. Moreover, lack of real-time monitoring and control capabilities hinders optimization of these traditional grids. In recent years, “smart grid” systems have been implemented via use of the Internet of Things (IoT), which refers to a network of interconnected devices that exchange data with each other over the internet. Smart grids utilize IoT devices to detect, analyze, and monitor the electrical grid at various points. Data collected at power plants, transmission lines, and homes can help monitor power consumption and distribute energy more efficiently from decentralized and renewable sources of energy [2]. As illustrated in Figure 1, smart grids facilitate small-scale transmission, enabling localized power generation. This reduces transmission losses while increasing the flexibility and scalability that traditional grids lack.

A key technology adopted by smart grids is advanced metering infrastructure (AMI). AMI facilitates two-way communication between utilities and consumers through smart meters [2]. Unlike traditional meters which take monthly measurements, smart meters report detailed data on energy usage in near real-time. This granular understanding of power consumption allows better integration of variable renewable energy sources to the grid and maximizes their usage. In addition, efficient communication links help consumers track their energy consumption patterns, empowering them to make informed decisions about their usage habits. By modernizing metering infrastructure and providing synchronous data, smart meters play a crucial role in the transition to smart grids. It is imperative to understand their technical underpinnings to gain insight into next generation electrical smart grids.

<img src="https://github.com/115DAB/WS2024/assets/68304412/4db8356e-abbb-47a4-ac1a-db17663397d7" width="500" height="500">

_Fig 1. Pictorial representation of traditional electrical grids versus next generation smart grids. Decentralized and local sources of energy, as well as two-way communication links, are key pillars of the smart grid [3]._

# Smart Metering
Smart metering is integral to AMI. It provides the ability for daily collection of voltage and current data on the consumer end through two-way communication systems. There are several advantages to collecting data more frequently as opposed to the previous once a month collection system. Some of these advantages include: 
* Allowing consumers to adjust their consumption behaviors, saving energy and cost.
* Faster detection times of power outages, enabling quicker response time from utility companies and decreasing downtime for consumers.
* Improving the accuracy of energy consumption data, permitting utility companies to identify areas of improvement in the current system.

# Realization of a Smart Meter system
To realize smart metering, an installation is required on the consumer end. A block diagram of a smart metering device is shown below in Figure 2.

![SM Block Diagram](https://github.com/115DAB/WS2024/assets/68304412/c97a2216-34af-4d33-a4c5-45523f57444d)

_Fig 2. Smart Meter Block Diagram [5]._

The microcontroller is responsible for maintaining cohesion of the entire smart metering unit as well as performing the majority of the data processing, including the execution of machine learning algorithms to interpret the meaning of the collected data. Additionally, the microcontroller manages data storage, determines which energy source powers the system, and controls the data sent to the communications unit for the two-way communication aspect of the AMI. 

The power supply for smart meter units consists of two sources. The first is AC power from the grid which is converted to DC power by voltage regulators and supplied to the remaining components. The second source is from battery power, which is charged up by the main AC line, or in the case of grid failure, by solar panels. When necessary, the microcontroller sends out a control signal to a switching circuit to select which source the system draws power from. 

The energy measurement unit is an integrated sensing circuit that collects voltage and current data from the power line, conditions those signals, and computes apparent, active, and reactive power values from them. It then sends this data to the microcontroller for more in-depth processing [5]. An example of a common Energy Metering IC is Analog Devices’ ADE9153A. This IC is especially suitable for smart meters due to its capabilities in high accuracy multi-phase measurements and low power consumption. 

![Typical applications circuit](https://github.com/115DAB/WS2024/assets/68304412/32354402-1ad4-4a74-b0be-29934e7b470b)

_Fig 3. Typical circuit diagram for an energy measurement unit in a smart meter device [6]._

# Current and Voltage Measurement Methods in Energy Metering ICs:
Although different ICs have different approaches to conditioning and processing voltage and current signals, the fundamental measurement methodology for these signals remains similar across most energy measurement units in this application, and so the ADE9153A can be studied to understand the workings of a typical EMU. 

This unit measures voltage through analog to digital conversion. It is equipped with three ADCs (two for current measurement and one for voltage measurement) that have an 88dB signal to noise ratio to ensure a clean transduction from analog to digital domain for data processing. There are three channels of measurement in this EMU:
* Channel A: Current data is obtained by measuring the voltage drop across a known shunt resistor with an ADC, converting that voltage to the digital domain, and dividing it by the resistor value.
* Channel B: A second current measurement is taken through Channel B, but in this channel, instead of obtaining the current through the voltage drop across a shunt resistor, a current transformer  is used to measure the current. To be able to interface with a di/dt current sensor for the current transformer, a digital integrator is implemented in the output of this signal.
* Channel C: The last channel is used to measure the voltage of the system through the ADC. 

The three channels’ outputs are sent through a low pass filter to remove high frequency noise, and when a measurement for rms and energy is obtained, a high pass filter is used to remove the dc offsets [6].

# Conclusion
The evolution of IoT systems and renewable energy sources pave the way for creating reliable and flexible next-generation smart grid systems. Meeting the ever-growing energy demands of the modern world, while using clean and efficient energy, is integral to a sustainable future. Monitoring electricity usage on both the utility and consumer end of the grid is a key piece of the puzzle in grid modernization. Smart meters and AMI enable real-time monitoring, two-way communication, and precise data collection that can optimize energy usage from utility companies and users. 

On the consumer end, these systems consist of power delivery and storage circuits, an energy measurement unit to obtain voltage and current data, a non-volatile memory module, a communication unit to send out the data to other points in the grid, and a microcontroller to facilitate all of these functionalities in an organized manner. Together, these components form an integrated system that empowers consumers to monitor, control, and optimize their energy usage, while also directing communication with other entities within the energy grid. This enables more efficient energy distribution, improved grid reliability, and better integration of renewable energy sources and energy storage technologies. 

Final word count: 1085
