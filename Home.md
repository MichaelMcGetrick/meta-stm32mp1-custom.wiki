# DEVELOPING EMBEDDED LINUX APPLICATIONS WITH THE STM32MP157F-DK2 DISCOVERY BOARD 

## **1. Overview**
The object of this project is to assess the efficiency of a custom written Linux Kernel Module (device driver) running on a Raspberry Pi Linux system, and compare its data sampling capability with that of a common Microcontroller unit (MCU) - the Atmega328p - found on the Arduino Uno platform. The performance of the device driver is also compared with the use of the Broadcom library module BCM2835 for accessing the Raspberry Pi SPI controller from Linux user-space.

Although, in recent years, Linux has become increasingly used as a viable operating system for embedded devices, many still regard it as an inferior platform compared to real-time operating systems (RTOS) such as QNX and VxWorks (or, indeed, bare-metal solutions on MCUs) for mission-critical applications. However, this situation is changing rapidly; the continual trend towards faster electronic components makes Linux increasingly attractive as an alternative operating system in an expanding embedded commercial space where many day-to-day applications do not require strict 'mission-critical' responsiveness. Also, the fact that the Linux platform can be customised by developers to the needs of the application by selecting the OS components they wish to build into the platform with tools such as Yocto provides addtional impetus for its deployment. Addtionally, Linux provides a plethora of interface solutions for standard peripheral hardware, making it a highly attractive alternative. 

There is also the increasing popularity of the Android platform, underpinned by Linux, as an alternative embedded platform. Later projects will investigate the same hardware on the Android platform. According to some circles, there are challenging issues in this regard. One issue is that of the failure of device drivers to operate correctly under Android even though the underlying Linux space is fundamentally identical. However, the object of this study is to see how well a relatively inexpensive hardware platform such as the Raspberry Pi running on Linux can process a fast flow of data from standard peripheral hardware components - in this case the MCP3008 Analog to Digital Converter (ADC).   

        
## **2. WiFi Connectivity**
Before building the Linux image for the STM32157f-dk2 target, the access credentials for the WiFi access point needs to be set.
From the meta-stm32mp1-custom folder on the development machine, run the command:
wpa_passphrase SSIDK PASSWORD >> recipes-connectivity/wpa-supplicant/files/wpa_supplicant-wlan0.conf
providing the relevant values for SSID and PASSWORD. The placeholder entries for the network {} block may now be removed.

<br>

## **3. I2C APPLICATION**
TBD


## **4. SPI APPLICATION**
TBD

## **5. HYBRID APPLICATION USING CORTEX A7 and CORTEX M4**
TBD

## **6. Conclusions**
The MCP3008_LKM software running on the RPI Linux platform at a SPI clock frequency of 1.37MHz provides a maximum sampling rate of around 35kHz. Respectable speech recognition can be performed on audio data sampled at 11kHz with 16-bit resolution although, of course, the MCP3008 operates at 10-bit resolution. This is certainly more than adequate for effective sampling of biological data signals in the range 1-200Hz. Since a Linux platform provides a file system and the RPI hardware provides good graphics processing ability, it is a good option for relatively high speed sampling and good graphics display. The signal trace in Video 2.1.1 represents a signal of frequency 500Hz sampled at around 35KHz. It provides a good consistent display. The software code for the MCP3008 functionality has been provided with conditional compiler directives to enable the building of shared libraries for either a  Linux-based system or an Android-based system. The Android compiler directives allow for Java Native Interface (JNI) compilation, so as C native code can interface with an Android App running within a JVM environment. We will investigate how well an Android configuration (built with AOSP) can run on the Raspberry Pi, and how the sampling and graphics capabilities compare with the Raspbian Linux distribution.      

