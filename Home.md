#  Developing a Custom Embedded Linux Image with Yocto for the STM32MP157F-DK2 Board

## **1. Overview**
<br>


<p align="center">
   <img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/stm32mp157.png" width=70% height=70%>
</p>
<!--- **Figure 3.1: Setting up the Broadcom FullMAC WLAN driver in Linux Menuconfig** --->



## **2. Flashing the SD Card**
        
## **3. Wifi Connectivity**
An important consideration for modern Internet of Things (IOT) embedded systems is to provide support for WiFi connectivity.
The STM32MP157f-dk2 board has an on board Wifi chip. The associated device tree node is indicated below: <br>
<br>
/* Wifi *<br>
/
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

#### **3.1  Configuring the Linux Kernel**
It is seen that the bcrmf device interfaces with the host via SDIO and the SDMMC2 controller. 
The Murata Wifi chip runs in FullMAC mode, so the Broadcom device driver must also offload firmware to the WiFI chip.
We can configure the Wifi device driver in the Linux Menuconfig utility by running 

<b>bitbake -c menuconfig virtual/kernel</b>
<br>

<!--- [[https://github.com/MichaelMcGetrick/wiki_images/blob/master/menuconfig1.png]] --->
<br>
<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/menuconfig1.png" width=75% height=75%>

**Figure 3.1: Setting up the Broadcom FullMAC WLAN driver in Linux Menuconfig**

<br>
Figure 3.1 shows the Menuconfig utility. One must navigate to Device Drivers -> Network device support -> Wireless LAN -> Broadcom devices and configure the Broadcom FullMAC WLAN driver with [M] to ensure that it will be initialised as a loadable kernel module. 

A complete description of WLAN kernel configuration for STM32MP13x and STM32MP15x lines may be found at <a href="#3">[3]</a>.

<br>
<br>

#### **3.2  Enabling Wifi and building Wifi Firmware**
To ensure that Wifi is enabled on the target, and that the correct Wifi firmware is installed, the following entries may be found in the custom_image.bb file located at meta-stm32-custom/recipes-core/images: <br>
<br>
DISTRO_FEATURES:append = " wifi" <br>
IMAGE_INSTALL:append = " linux-firmware-bluetooth-bcm4343" <br>
IMAGE_INSTALL:append = " linux-firmware-bcm43430" <br>
KERNEL_MODULE_AUTOLOAD +=  "brcmfmac" <br>

The Murata module also incorporates Bluetooth in the chipset, so the appropriate firmware must also be installed for this. In the target, the firmware files are placed in /lib/firmware/brcm. <br>

<a id="wpa_pw"><h4>3.3  Configuring WLAN Network Access Credentials</h4></a>
Before building the Linux image for the STM32157f-dk2 target, the access credentials for the WiFi access point need to be set. From the meta-stm32mp1-custom folder on the development machine, run the command: <br>
<br>
<b>wpa_passphrase SSID PASSWORD >> recipes-connectivity/wpa-supplicant/files/wpa_supplicant-wlan0.conf</b> <br>
<br>
providing the relevant values for SSID and PASSWORD. The placeholder network placeholder code in wpa_supplicant-wlan0.conf may now be removed.
<br>
<br>
<a id="systemd"><h4>3.4 Systemd and automatic configuration for Wifi at startup</h4></a>
The preferred system initialisation process for the STM32mp13x and STM32mp15x board lines is systemd <a href="#4">[4]</a>. Systemd incorporates networkd which has an inbuilt DHCP client. <br>
Accordingly, the entry <br>
INIT_MANAGER = "systemd" <br>
may be found in directory build-mp1/conf/local.conf. <br>
A recipe to install the network configuration file 51-wireless.network may be found in <a href="https://github.com/MichaelMcGetrick/meta-stm32mp1-custom/blob/master/recipes-core/systemd-conf/systemd-conf_%25.bbappend">systemd_conf_%.bbappend</a>. <br>
Similarly, a recipe to install wpa_supplicant and configure the Wifi to start automatically on bootup may be found at <a href="https://github.com/MichaelMcGetrick/meta-stm32mp1-custom/blob/master/recipes-connectivity/wpa-supplicant/wpa-supplicant_%25.bbappend">wpa-supplicant_%.bbappend</a>. The recipe sets up a symbolic link to systemd/system/multi-user.target.wants/ directory to ensure that the service will be started.
<br>
<br>


## **4. Setting up an I2C Application**
The STM32MP1 offers 6 I2C controller buses. On the discovery board, some of the alternate function pins can be configured for I2C which can be routed to either a breaker Raspberry Pi pin header or an Arduino pin header [3]. 
<br>
<br>
**4.1: PIN Configuration and adding to the Device Tree**
<br>

<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/ds3231_on.jpg" width=73% height=73%>

<b>Figure 4.1: STM32MP157F-DK2 connected to DS3231 Module via I2C bus</b>
<br>
<br>


**4.2: Running the I2C Tool i2cdetect**
<br>
During development activity it is useful to check that the I2C bus is functioning properly. The Linux I2C tools are useful for this.
The local.conf file in build-mp1/conf provides <br>
<br>
IMAGE_INSTALL:append = " i2c-tools" <br>
<br>
in order to bake these tools into the Linux image. Figure 4.2 shows the output of running the <b>i2cdetect</b> facility on the target.
<br>

<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/i2cdetect_tool.png" width=75% height=75%>

<b>Figure 4.2: Output of i2cdetect Tool showing the i2c addesses for the DS3231 Module</b>
<br>
<br>
The relevant I2C bus can be found by running <b>i2cdetect -l</b>, which will list all of the I2c buses available. It is seen that i2c-1 is related to the host I2C controller at memory location 0x40015000 (as indicated by the STM32MP157x datasheet [ref]. <br>
Running <b>i2cdetect -y 1</b> for this bus shows the i2c addresses of peripherals on this bus. The addresses given are 0x57 and 0x68 which are the addresses for the EEPROM and RTC locations respectively on the DS3231 module [datasheet ref here].  
<br>
<br>

**4.3: Running an I2C Application**
<br>
Figure 4.3. shows the output of running the simple application <b>gettime</b>. The program reads registers at the RTC I2C address (0x68) every five seconds. The RTC facility also has a temperature sensor. The register associated with this sensor is read in addition to the date/time information. The recipe to install this application may be found in <a href="https://github.com/MichaelMcGetrick/meta-stm32mp1-custom/blob/master/recipes-apps/mytime/gettime_0.1.bb">gettime_0.1.bb</a>. 
<br>
The instruction to bake the aplication into the Linux image is found at meta-strm32mp1/recipes-core/images/custom-image.bb
<br>
<br>
IMAGE_INSTALL += "gettime spiapp"
<br>
<br>
The application spiapp is currently a simple placeholder for a spi-based real time data retrieval and display on the STM32MP157F-DK2 display unit. 
 <br>
 
<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/i2c_app.png" width=75% height=75%>

<b>Figure 4.3: Minicom Session showing output for the i2c app</b>


<br>
<br>



## **5. Implement Qt5 for Display of Real Time Data on an SPI Bus**
TBD

### **References**
<a id="1" href="https://www.st.com/en/microcontrollers-microprocessors/stm32mp157f.html">1. https://www.st.com/en/microcontrollers-microprocessors/stm32mp157f.html</a> <br>
<a id="2" href="https://www.st.com/en/development-tools/stm32cubeprog.html">2. https://www.st.com/en/development-tools/stm32cubeprog.html</a> <br>
<a id="3" href="https://wiki.st.com/stm32mpu/wiki/WLAN_overview">3. https://wiki.st.com/stm32mpu/wiki/WLAN_overview</a> <br>
<a id="4" href="https://wiki.st.com/stm32mpu/wiki/How_to_setup_a_WLAN_connection">4. https://wiki.st.com/stm32mpu/wiki/How_to_setup_a_WLAN_connection</a>

<a id="5" href="https://www.st.com/resource/en/user_manual/um2637-discovery-kits-with-increasedfrequency-800-mhz-stm32mp157-mpus-stmicroelectronics.pdf
">5. https://www.st.com/resource/en/user_manual/um2637-discovery-kits-with-increasedfrequency-800-mhz-stm32mp157-mpus-stmicroelectronics.pdf
</a> <br>
<a id="6" href="https://www.st.com/resource/en/datasheet/stm32mp157c.pdf">6. https://www.st.com/resource/en/datasheet/stm32mp157c.pdf</a> <br>
<a id="7" href="https://www.alldatasheet.com/datasheet-pdf/pdf/112132/DALLAS/DS3231.html">7. https://www.alldatasheet.com/datasheet-pdf/pdf/112132/DALLAS/DS3231.html</a> <br>
