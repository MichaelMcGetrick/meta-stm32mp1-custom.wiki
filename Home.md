#  Developing Embedded Linux Applications with the STM32MP157F-DK2 Discovery Board

## **1. Overview**

        
## **2. WiFi Connectivity**
An important consideration for modern Internet of Things (IOT) embedded systems is to have reliable WiFi connectivity ability.
The STM32MP157f-dk2 board has an on board Wifi chip. The associated device tree node is indicated below: <br>
<br>
/* Wifi */
&sdmmc2 {
	
	...

	status = "okay";

	brcmf: bcrmf@1 {
		reg = <1>;
		compatible = "brcm,bcm4329-fmac";
		interrupt-parent = <&gpiod>;
		interrupts = <0 IRQ_TYPE_LEVEL_HIGH>; /* WL_HOST_WAKE */
		interrupt-names = "host-wake";
	};
};

It is seen that the bcrmf device interfaces with the host via SDIO and the SDMMC2 controller. 
The Murata Wifi chip runs in FullMAC mode, so the Broadcom device driver must also offload firmware to the WiFI chip.
We can configure the Wifi device driver in the Linux MenuConfig utility by running 

<b>bitbake -c menuconfig virtual/kernel</b>
<br>

<!--- [[https://github.com/MichaelMcGetrick/wiki_images/blob/master/menuconfig1.png]] --->
<br>
<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/menuconfig1.png" width=75% height=75%>

**Figure 2.1: Setting up the Broadcom FullMAC WLAN driver in Menuconfig**

<br>
Figure 2.1 shows the Menuconfig utility. One must navigate to Device Drivers -> Network device support -> Wireless LAN -> Broadcom devices and configure the Broadcom FullMAC WLAN driver with [M] to ensure that it will be initialised as a loadable kernel module. 

A complete description of the WLAN setup for STM32MP15x lines may be found at 

https://wiki.st.com/stm32mpu/wiki/WLAN_overview.
<br>
<br>
To ensure that Wifi is enabled on the target, and that the correct Wifi firmware is installed, we need to add the following to the custom_image.bb file located at meta-stm32-custom/recipes-core/images: <br>
<br>
DISTRO_FEATURES:append = " wifi" <br>
IMAGE_INSTALL:append = " linux-firmware-bluetooth-bcm4343" <br>
IMAGE_INSTALL:append = " linux-firmware-bcm43430" <br>
KERNEL_MODULE_AUTOLOAD +=  "brcmfmac" <br>

In the target, the firmware files are placed in /lib/firmware/brcm. <br>

 
Finally, before building the Linux image for the STM32157f-dk2 target, the access credentials for the WiFi access point need to be set. From the meta-stm32mp1-custom folder on the development machine, run the command: <br>
<br>
<b>wpa_passphrase SSID PASSWORD >> recipes-connectivity/wpa-supplicant/files/wpa_supplicant-wlan0.conf</b> <br>
<br>
providing the relevant values for SSID and PASSWORD. The placeholder network placeholder code in wpa_supplicant-wlan0.conf may now be removed.
<br>

## **3. Setting up an I2C Application**
TBD

<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/i2cdetect_tool.png" width=75% height=75%>

<b>Figure 3.1: Output of i2cdetect Tool showing the i2c addesses for the DS3231 Module</b>


## **4. Setting up an SPI Application**
TBD

## **5. HYBRID APPLICATION USING CORTEX A7 and CORTEX M4**
TBD

## **6. Conclusions**
The MCP3008_LKM software running on the RPI Linux platform at a SPI clock frequency of 1.37MHz provides a maximum sampling rate of around 35kHz. Respectable speech recognition can be performed on audio data sampled at 11kHz with 16-bit resolution although, of course, the MCP3008 operates at 10-bit resolution. This is certainly more than adequate for effective sampling of biological data signals in the range 1-200Hz. Since a Linux platform provides a file system and the RPI hardware provides good graphics processing ability, it is a good option for relatively high speed sampling and good graphics display. The signal trace in Video 2.1.1 represents a signal of frequency 500Hz sampled at around 35KHz. It provides a good consistent display. The software code for the MCP3008 functionality has been provided with conditional compiler directives to enable the building of shared libraries for either a  Linux-based system or an Android-based system. The Android compiler directives allow for Java Native Interface (JNI) compilation, so as C native code can interface with an Android App running within a JVM environment. We will investigate how well an Android configuration (built with AOSP) can run on the Raspberry Pi, and how the sampling and graphics capabilities compare with the Raspbian Linux distribution.      

