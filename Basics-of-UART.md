# Backgrounds
Universal Asynchronous Receiver-Transmitter (UART) is a device-to-device serial data transmission protocol. As one of the serial communication protocols, UART transmits data bit-by-bit sequentially, which means one bit is transmitted at a time. It is also an asynchronous protocol, meaning that UART is not dependent on a clock signal shared among devices. Instead, each packet sent using UART would be framed by a start bit and a stop bit. UART can support up to full-duplex communications, which allows data transmission in both directions simultaneously. 
UART is one of the earliest serial communication protocols. It was proposed by Gordon Bell in order to free up the main processor from handling data transmission tasks. The first individual UART transceiver IC WD1402A was developed by Western Digital in 1971 [2]. A UART communication system only requires a maximum of two wires. Even though some other more sophisticated serial protocols such as USB are more commonly used nowadays, UART still has a place in modern communications due to its simplicity.

![WD1402A UART chip](https://github.com/JerryIchido/115DA_PicDump/blob/951abda32477b75ce5489df1ff47caadfe739136/Block_Diagram_WD1402A.jpg)

_Figure 1: Block diagram of WD1402A [2]._


# Hardware Setup (Circuitry) of UART
UART only requires two wires to communicate in both directions: TX, the transmitter, and RX, the receiver. To send data from device A to device B, we connect TX pin of A to the RX pin of B to achieve a one-way data communication. 
To communicate legitimately, UART needs the three blocks: timekeeping, transmitting, and receiving.

![Block Diagram of a UART IC](https://github.com/JerryIchido/115DA_PicDump/blob/951abda32477b75ce5489df1ff47caadfe739136/Block_Diagram_UARTIC.png)

_Figure 2: Block diagram of a UART IC [5]._


## Clocks
Timekeeping is an important part of UART communication as the data line switches between logic 1 and logic 0’s to indicate the 1 and 0 bit. To read the input and write to output correctly, we need clocks to decide the time to read and write data. From the fastest system clock given by the processor, UART’s clock generator generates a sample clock and a transmit (baud rate) clock. The sample clock is usually 3,8, or 16 times faster than the transmit clock [5].


## Data Transmit
To write data to the TX pin, the processor loads the bytes into a FIFO (first in, first out) transmit buffer register. The transmit register performs a parallel to serial conversion and loads serial data into a shift register. In every transmit clock cycle received, the shift register shifts out one bit stored, creating a serial data stream. The buffer register refills the shift register automatically, and the transmit logic sends a TX empty flag to the processor when the buffer is empty, indicating the data writing is complete [5].


## Data Receive
To read data from the RX pin, the shift register on the receiver will start to shift in incoming bits after the “start of data” pattern has been detected. When the shift register is full, it sends an RX flag to the processor, indicating data has been received, and writes the data to a FIFO receive buffer, performing a serial to parallel conversion. The processor will then decide when or whether to read the data stored in the receive buffer. 
To decide whether an incoming bit is 0 or 1, we sample the bit at around its mid-point.  For example, if the sample clock is 16x faster (16x oversampling) than the transmit clock, the receiver samples the incoming bit at the 7th, 8th, and 9th of the sample clock cycle, and the majority rule applies to decide if the incoming bit is 0 or 1. After 16 cycles of the sample clock, the next input bit will begin. Higher oversampling rate and the majority rule protect the signal integrity at the cost of more power consumption [5].


# UART Packets
A UART packet consists of four parts: start bit, data frame, parity bit, and stop bit(s). The most used setting of a packet is 8-bit (1-byte) data frame, no parity bit, and 1 stop bit (aka 8N1). 

![UART Packet Format](https://github.com/JerryIchido/115DA_PicDump/blob/951abda32477b75ce5489df1ff47caadfe739136/UART%20Packet%20Format.svg)

_Figure 3: UART packet format [1]._


## Baud Rate
No clock signal is shared between two devices. To allow communication between two devices, the baud rate, which tells the clock frequency of the UART packets, must be configured to be the same on both devices. Only one bit would be read and/or sent by a device within one clock cycle specified by the baud rate. If the baud rates are mismatched, two devices would not understand each other, as the data samples taken may be spread between multiple bits, and some bits may not be sampled at all. 


## Start Bit
The transmission line keeps in high (1) when no packet is being transmitted. To start transferring data, the first bit of a packet would be pulled down to low (0) for one clock cycle. This provides a way of synchronizing the clocks between two devices – the falling edge of the start bit should match the start of a sampling clock cycle. 


## Data Frame
The data frame contains the actual message the packet is carrying. The minimum length of the data frame is 5 bits. The maximum length of the data frame and the parity bit together is 9 bits, which means when a parity bit is included in a packet, the maximum length of the data frame is 8 bits. Usually, the data frame is least-significant bit first.


## Parity Bit
To improve transmission accuracy, a parity bit can be included in a packet to verify the data frame. The parity bit tells the oddness of the total number of 1’s in the data frame. For example, if the data frame is 01101101, the total number of 1’s is 5 (odd number), thus the parity bit is 1. The parity bit can tell if one bit in the data frame is changed during transmission.


## Stop Bit(s)
To end a packet, the data line is pulled up to high (1) for one or two clock cycles, depending on the settings.


# Modern Applications
UART’s popularity has been decreasing in recent years, with protocols such as SPI and I2C replacing it. Instead of communicating over a serial port, modern computers and peripherals now use USB and Ethernet. However, UART is still used in communication that requires lower-speed applications, because it is simple, low-cost, and easy to implement. 
Communication in UART can be simplex (data sent in one direction), half-duplex (each side sends different data but one at a time), or full-duplex (both sides send data and receive data simultaneously). 


## Common applications of UART
- Serial Communication between Microcontrollers and Peripherals: UART is commonly used in embedded systems for communication between microcontrollers and peripheral devices such as sensors, displays, motors, and so on. It allows those devices to exchange data reliably over a simple connection.
- Sensors: UART is also often used in sensors, such as GPS, temperature sensors, speed sensors, and so on. Microcontrollers can interface with those sensors using UART to read the output data and control their operations. 
  - Simplex: If the microcontroller only reads data from the sensor and doesn’t send any commands back, it would be a simplex communication.
  - Half-duplex: Some sensors require commands from the microcontroller, and it would be a Half-duplex communication
  - Full-duplex: If the microcontroller and a peripheral device can transmit data simultaneously, it would be a Full-duplex communication.
- Wireless Communications: UART can also be used in wireless communications, such as Bluetooth and Wi-Fi connections. Microcontrollers can communicate wirelessly with other devices by sending UART data and receiving data to transfer to other wireless devices. Wireless communication can be either Half-duplex or Full-duplex. For example, Bluetooth is typically Full-duplex, and radio frequency (RF) protocols are usually operating in Half-duplex. 
![Examples of UART applications](https://github.com/JerryIchido/115DA_PicDump/blob/951abda32477b75ce5489df1ff47caadfe739136/UART_Applications.png)

_Figure 4: UART application [7]._


# Comparison Between Protocols
Some other protocols such as SPI and I2C are also widely used in communications. Each of them has some similarities and differences between each other. 


## Communication Method
- UART uses a point-to-point communication method, allowing bidirectional serial communication between two devices.

![UART Communication diagram](https://github.com/JerryIchido/115DA_PicDump/blob/951abda32477b75ce5489df1ff47caadfe739136/UART_Communication.png)

_Figure 5: UART Communication [6]._

- SPI is also a synchronous serial communication protocol, SPI is also a synchronous serial communication protocol, typically involving a master-slave configuration with one master device controlling multiple slave devices.

![SPI Communication Diagram](https://github.com/JerryIchido/115DA_PicDump/blob/951abda32477b75ce5489df1ff47caadfe739136/SPI_Communication.png)

_Figure 6: SPI Communication [6]._

- I2C: I2C is also a synchronous serial communication protocol with multiple master devices controlling multiple slave devices.

![I2C Communication Diagram](https://github.com/JerryIchido/115DA_PicDump/blob/951abda32477b75ce5489df1ff47caadfe739136/i2C_Communication.png)

_Figure 7: I2C Communication [6]._


## Number of Pins
- UART: Typically requires two pins for communication. One for transmitting (TX) and one for receiving (RX).
- SPI: Typically requires four pins for communication. One for data input (MISO), one for data output (MOSI), one for a serial clock (SCLK), and one for chip select (NSS/CS).
- I2C: Typically requires two pins for communication. One for data (SDA) and one for clock signal (SCL).


## Data Speed
- UART: operates in the range of about 230 Kbps to 460 Kbps.
- SPI: operates in the range of about 10 Mbps to 20 Mbps.
- I2C: supports 100 Kbps, 400 Kbps, and 3.4 Mbps. 
The difference in speed between UART, SPI, and I2C comes from variations in their underlying communication methods, hardware requirements, and signaling protocols. While UART prioritized simplicity, SPI emphasizes high-speed full-duplex communication, and I2C focuses on multi-device flexibility, resulting in distinct speed characteristics for each protocol.  


## Hardware Complexity
- UART: Requires minimal hardware, making it straightforward to implement in both hardware and software.
- SPI: Requires more hardware, such as additional pins and potentially more complex circuitry, especially when there are multiple slave devices.
- I2C: Requires less hardware compared to SPI, because it only uses two pins for communication and supports multi-master operation.


## Applications
- UART: Typically used in applications where simplicity and low-cost communication are prioritized, such as serial communication between microcontrollers and peripheral devices.
- SPI: Typically used high-speed communication between multiple devices on the same master device. Such as sensors, data converters, and memory chips.
- I2C: Typically used in consumer electronics, computer peripherals, and external storage devices because it supports various device classes. 


# Conclusion
As one of the oldest but simplest communication protocols, UART is still an important piece in modern communications. The advantages and disadvantages of using UART are very straightforward: it is slow, and it can only connect between two devices, but it is simple enough and cheap enough. These features will help UART maintain a unique position in modern applications.


# References
[1]	Eric Peňa and Mary Grace Legaspi, “UART: A Hardware Communication Protocol Understanding Universal Asynchronous Receiver/Transmitter”. https://www.analog.com/en/resources/analog-dialogue/articles/uart-a-hardware-communication-protocol.html 

[2]	IEEE Spectrum, “Chip Hall of Fame: Western Digital WD1402A UART. Freeing processors from doing the grunt work of communications accelerated the connected world”. https://spectrum.ieee.org/chip-hall-of-fame-western-digital-wd1402a-uart

[3]	Arduino Documentation, “Universal Asynchronous Receiver-Transmitter (UART)”. https://docs.arduino.cc/learn/communication/uart/

[4]	R&S® Essentials, “Understanding UART”. https://www.rohde-schwarz.com/us/products/test-and-measurement/essentials-test-equipment/digital-oscilloscopes/understanding-uart_254524.html 

[5]	Texas Instruments, “UART: Microcontroller Overview”. https://www.ti.com/video/6288225615001

[6]	NextPCB, “SPI vs. I2C vs. UART: Differences Between These Communication Interfaces”. https://www.nextpcb.com/blog/spi-i2c-uart 

[7]	Anusha, “Basics of UART communication”. https://www.electronicshub.org/basics-uart-communication/


