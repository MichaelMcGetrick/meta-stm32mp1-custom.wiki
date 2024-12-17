#  Developing a Custom Embedded Linux Image with Yocto for the STM32MP157F-DK2 Board

## **1. Overview**
<br>


<div align = "center">
   <img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/stm32mp157.png" width=50% height=50%>
   <h6>STM32MP157F-DK2 Board with TFT/MIPI DSI Display</h6>
</div>
<br>
<br>
The STM32MP157F-DK2 discovery board (as part of the STMicroelectronics STM32MP157 series) offers Arm Dual Cortex-A7 800 MHz, Arm Cortex-M4 real-time coprocessor, 3D GPU, TFT/MIPI DSI display, Secure boot and Cryptography. In addition, this board offers a Murata 1DX chipset providing Wifi and Bluetooth functionality. Complete details may be found at <a href="#1">[1]</a>.   
As such, the board offers the ability to run Linux embedded applications on the A7, or bare metal and RTOS on the M4. A hybrid configuration allows for strict real time application on the M4 core combined with powerful signal process analysis and rich graphing ability on the A7 core, with interprocess communication possible between the A7 and M4 applications.  

The ideal modern embedded system will be able to provide both strict real-time constraints and a plethora of functionality such as internet connectivity, high value signal processing and artificial intelligence, rich graphing features and touch screen capability.
  
This article describes the features of the meta-stm32mp1-custom layer for the STM32157F-DK2: Yocto recipes, device tree and Wifi configurations for successful deployment of Wifi and simple I2C and SPI applications. In Section 5, the article will describe how well the board can handle a SPI-based signal processing application running on the Linux-based A7 using graphics to trace simulated EEG biological signals. Further articles in this Wiki series will analyse sampling integrity (latency issues) of running the application on Linux and possible alternatives (such as reconfiguring for Linux RT, or utilising the M4 MCU for data collection), analysing waveforms with Fourier transforms, touch screen control and the uploading of processed data to the cloud.   

The development environment, recommended by ST Microelectronics, employs Ubuntu 22.04 LTS running on a VMWare virtual machine.
    

<br>
<br>
<br>



## **2. Flashing the SD Card**

After the Linux image for the STM32157F-DK2 has been successfully built, it must be flashed to the SD card. ST offers a comprehensive set of development tools for MCUs and MPUs one of which is the STM32CubeProgrammer <a href="#2">[2]</a>. Although flashing to the SD card can be performed using the Linux facility <b>dd</b>, it is recommended that the Programmer be used for this purpose. Figure 2.1 illustrates the use of STM32CubeProgrammer. A USB-C OTG cable between the host development machine and the target board is used for this purpose.
<br>
<br>   
<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/stm32cubeprogrammer2.png" width=75% height=75%>

<b>Figure 2.1: Flashing the STM32MP157F-DK2 Board with STM32CubeProgrammer</b>



<br>
The correct FlashLayout file must be selected - in this case "FlashLayout_sdcard_stm32mp157f-dk2-optee.tsv". It must also be ensured that the on-board boot switches are set to the OFF position. The Programmer flashes sequentially each of the partitions required such as first stage and second stage bootloader, root file system and user file system. More details of the flash mapping may be found at <a href="#9">[9]</a>. 

<br>
<br>
<br>

## **3. Wifi Connectivity**
An important consideration for modern Internet of Things (IOT) embedded systems is to provide support for WiFi connectivity.
The STM32MP157f-dk2 board has an on board Wifi chip. The associated device tree node is indicated below: 
```dts
&sdmmc2 {
	...
	status = "okay";
        ... 
	brcmf: bcrmf@1 {
		reg = <1>;
		compatible = "brcm,bcm4329-fmac";
		interrupt-parent = <&gpiod>;
		interrupts = <0 IRQ_TYPE_LEVEL_HIGH>; /* WL_HOST_WAKE */
		interrupt-names = "host-wake";
	};
};
```

#### **3.1  Configuring the Linux Kernel**
It is seen that the bcrmf device interfaces with the host via SDIO and the SDMMC2 controller. 
The Murata Wifi chip runs in FullMAC mode, so the Broadcom device driver must also offload firmware to the WiFI chip.
We can configure the Wifi device driver in the Linux Menuconfig utility by running 
```bitbake
bitbake -c menuconfig virtual/kernel
```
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
To ensure that a Wifi interface is enabled on the target, the correct Wifi firmware needs to be installed. The OpenSTLinux Layer takes care of this. The Murata module also incorporates Bluetooth in the chipset, so the appropriate firmware must also be installed for this. In the target, the firmware files are placed in /lib/firmware/brcm. <br>

<a id="wpa_pw"><h4>3.3  Configuring WLAN Network Access Credentials</h4></a>
Before building the Linux image for the STM32157f-dk2 target, the access credentials for the WiFi access point need to be set. From the meta-stm32mp1-custom folder on the development machine, run the command:
```bitbake
wpa_passphrase SSID PASSWORD >> recipes-connectivity/wpa-supplicant/files/wpa_supplicant-wlan0.conf
```
providing the relevant values for SSID and PASSWORD. The placeholder network code in wpa_supplicant-wlan0.conf may now be removed.
<br>
<br>
<a id="systemd"><h4>3.4 Automatic configuration for Wifi at startup</h4></a>
The preferred system initialisation process for the STM32mp13x and STM32mp15x board lines is systemd <a href="#4">[4]</a>. Systemd incorporates networkd which has an inbuilt DHCP client. <br>
A recipe to install the required Wifi configuration files and allow Wifi to start automatically on bootup may be found at <a href="https://github.com/MichaelMcGetrick/meta-stm32mp1-custom/blob/master/recipes-connectivity/wpa-supplicant/wpa-supplicant_%25.bbappend">wpa-supplicant_%.bbappend</a>. The recipe sets up a symbolic link to systemd/system/multi-user.target.wants/ directory to ensure that the service will be started.
<br>
<br>


## **4. Setting up an I2C Application**

 The DS3231 Real Time Clock (RTC) module is an I2C peripheral that provides Date/Time and temperature data <a href="#7">[7]</a>. Additionally, there is an onboard EEPROM that can also be accessed via an I2C bus. The sections below describe how an I2C application may be set up to communicate  with this peripheral.
<br>
<br>
#### **4.1 Pin configuration and modifying the Device Tree**
The general features of the STM32MP157F-DK2 discovery board may be inspected in the STM32MP157 user manual for this line of devices <a href="#5">[5]</a>. Section 6 of this manual provides an overview of the hardware layout. There are some expansion connection options - a 40 PIN GPIO Raspberry Pi compatible connector (CN2) and Arduino-compatible expansion connectors (CN13, CN14, CN16, CN17). As can be gleaned from the STM32MP157 datasheet, there are six available I2C buses <a href="#6">[6]</a>. Both the GPIO expansion connector and the Arduino connectors provide connection to I2C5. Since the Arduino connectors are more easily accessible than the GPIO connector on this board, the Arduino connectors have been chosen for connection purposes. 
<br>
Using the configuration information found in Table 24 (Section 6.16.3) of the user manual, the following pin connections have been implemented:
<br>
| Connector| Arduino Pin  | STM32 Pin  | DS3231 Pin  |
|:--------:|:------------:|:----------:|:-----------:|
| CN16     | 4            |-           |VCC          | 
| CN16     | 6            |-           |GND          |
| CN13     | 9            |PA12        |SDA          |
| CN13     | 10           |PA11        |SCL          |

Figure 4.1 shows the connections from the STM32MP157F-DK2 board to the breadboard-based DS3231 module.
<br>
<br>
<br>
 

<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/ds3231_on.jpg" width=73% height=73%>

<b>Figure 4.1: STM32MP157F-DK2 connected to DS3231 Module via I2C bus</b>
<br>
<br>
The I2C5 bus is not enabled by default and it needs to be ensured that the required pins are configured as I2C5 pins. The device tree is modified by adding the following to the board-specific stm32mp157f-dk2.dts file :
```dts
&i2c5 { 
	pinctrl-names = "default", "sleep"; 
	pinctrl-0 = <&i2c5_pins_a>; 
	pinctrl-1 = <&i2c5_sleep_pins_a>;
	i2c-scl-rising-time-ns = <185>;
	i2c-scl-falling-time-ns = <20>;
	clock-frequency = <100000>;
	status = "okay";
};
```
<br>
The bus is enabled by setting the status attribute to "okay". Applying the correct pin muxing is performed by applying the correct pinctrl properties for default and sleep modes. For example, we see from stm32mp15-pinctrl.dtsi that <&i2c5_pins_a> is defined by: 

```dts
i2c5_pins_a: i2c5-0 {
		pins {
			pinmux = <STM32_PINMUX('A', 11, AF4)>, /* I2C5_SCL */
				 <STM32_PINMUX('A', 12, AF4)>; /* I2C5_SDA */
			bias-disable;
			drive-open-drain;
			slew-rate = <0>;
		};
	};
```

We see that pin PA11 is muxed for alternate function 4 (I2C5 SCL line) and PA12 is muxed for alternate function 4 (I2C5 SDA line). The memory address location for I2C5 is 0x40015000 which can found in the board datasheet, Section 2.5.2, Table 9 <a href="#6">[6]</a>.
<br>
<br>
To apply the modifcation to the device tree code, a suitable patch is applied in accordance with the Yocto project guidelines <a href="#8">[8]</a>. In order to do this, a copy of the current build device tree is made and the original saved under a different name. From the build directory:
```com
cp tmp/work-shared/stm32mp1/kernel-source/arch/arm/boot/dts/stm32mp157f-dk2.dts ~/Documents
cd ~/Documents
cp stm32mp157f-dk2.dts ctm32mp157f-dk2.dts.orig
```
The &i2c5 device tree node shown above is then added to the copy, and a comparison made using the <b>git diff</b> facility:
```com
git diff --no-index stm32mp157f-dk2.dts.orig stm32mp157f-dk2.dts > 0001-add-i2c5-userspace-dts.patch
```
Since the patch file has been generated out of the normal git version control the following additions need to be made:
```com
--- a/arch/arm/boot/dts/stm32mp157f-dk2.dts
+++ b/arch/arm/boot/dts/stm32mp157f-dk2.dts
```
A custom kernel recipe append file to apply the patch is created under the custom layer and can be seen at <br>https://github.com/MichaelMcGetrick/meta-stm32mp1-custom/blob/master/recipes-kernel/linux/linux-stm32mp_%25.bbappend . 
<br>
The contents of the patch file may be seen here: <br>
https://github.com/MichaelMcGetrick/meta-stm32mp1-custom/blob/master/recipes-kernel/linux/stm32mp1/0001-add-i2c5-userspace-dts.patch

  

<br>

#### **4.2 Running the I2C Tool i2cdetect**
During development activity it is useful to check that the I2C bus is functioning properly. The Linux I2C tools are useful for this. Figure 4.2 shows the output of running the <b>i2cdetect</b> facility on the target using the Linux Minicom facility.
<br>
<br>
<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/i2cdetect_tool1.png" width=75% height=75%>
<br>
<b>Figure 4.2: Minicom Session with i2cdetect Tool showing i2c addresses for DS3231 Module</b>
<br>
<br>
The relevant I2C bus can be found by running <b>i2cdetect -l</b>, which will list all of the I2c buses available. It is seen that i2c-1 is related to the host I2C controller at memory location 0x40015000 which is our required I2C5 bus. <br>
Running <b>i2cdetect -y 1</b> for this bus shows the i2c addresses of peripherals on this bus. Since this RTC module has an onboard 24C32 EEPROM module, the addresses given are 0x57 and 0x68 which are the addresses for the EEPROM (default) and RTC.   
<br>
<br>

#### **4.3 Running an I2C Application**
Figure 4.3. shows the output of running the simple application <b>gettime</b>. The program reads registers at the RTC I2C address (0x68) every five seconds. The RTC facility also has a temperature sensor. The register associated with this sensor is read in addition to the date/time information. The recipe to install this application may be found in <a href="https://github.com/MichaelMcGetrick/meta-stm32mp1-custom/blob/master/recipes-apps/mytime/gettime_0.1.bb">gettime_0.1.bb</a>. The program is run with the test type configuration set to RTC_CLOCK in <a href="https://github.com/MichaelMcGetrick/meta-stm32mp1-custom/blob/master/recipes-apps/mytime/files/src/gettime.c">gettime.c</a>.
<br>

 
<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/i2c_app.png" width=75% height=75%>

<b>Figure 4.3: Minicom Session showing output for the i2c app</b>


<br>
<br>
To ensure that the application is baked into the image, we add:
<br>
<b>IMAGE_INSTALL:append = " gettime"</b> 
<br>
to the conf/local.conf file in the build directory.



## **5. Real Time Data Processing and Graphic Display via the SPI Bus**
This section describes how a EEG signal routed through the MCP3008 ADC can be processed and traced on the onboard TFT/DSI display. The aim will be to port existing graphics software (https://github.com/MichaelMcGetrick/Simple-Graphics) to the STM32MP1 environment for provision of real time display (GTK or Qt). Signal data processing, such as Fourier transform analysis and relevant pattern recognition techniques, will be used to ascertain certain properties of the signal for diagnostic purposes. Relevant data will be streamed to a cloud facility.  

#### **5.1 Pin configuration and modifying the Device Tree**
SPI functionality is provided to the Arduino-compatible connectors C13 of the STM32MP157F-DK2 board. The table below defines the required pin mappings:
<br>
| Connector| Arduino Pin  | STM32 Pin  | Function    |
|:--------:|:------------:|:----------:|:-----------:|
| CN13     | 3            |PE11        |SPI4_NSS     | 
| CN13     | 4            |PE14        |SPI4_MOSI    |
| CN13     | 5            |PE13        |SPI4_MISO    |
| CN13     | 6            |PE11        |SPI4_SCK     |

Like the I2C5 bus, the SPI4 bus is not enabled by default. The device tree is modified by adding the following to the board-specific stm32mp157f-dk2.dts file :
```dts
&spi4 {
	pinctrl-names = "default", "sleep";
	pinctrl-0 = <&spi4_pins_b>;
	pinctrl-1 = <&spi4_sleep_pins_b>;
	status = "okay";
	cs-gpios= <&gpioe 11 0>;
		
	spidev@0{
	        compatible = "mjmtek,mcp3008";	
	        reg = <0>;  /* CS #0 */
	        spi-max-frequency = <1000000>;
	    };
};
```
The mcp3008 peripheral device is driven by a custom kernel module identified by the compatible string. To apply the modification to the device tree code, another suitable patch is applied to the board device tree. Care must be taken to ensure that a chip select pin is configured correctly with the cs-gpios attribute; otherwise the spi device will not be activated. The custom kernel recipe append file to apply the patch is modified to add the SPI4 bus patch. The contents of the patch file may be seen here: <br>
https://github.com/MichaelMcGetrick/meta-stm32mp1-custom/blob/master/recipes-kernel/linux/stm32mp1/0003-add-spi4-custom_userspace-dts.patch
<br>
<br>
<br>
#### **5.2 Building a custom kernel module**
In order to collect data, a custom loadable kernel module has been written (as an alternative to using spidev) and may be found at:<br>
https://github.com/MichaelMcGetrick/meta-stm32mp1-custom/tree/master/recipes-mcp/mcp3008-mod/files. An accompanying Makefile is also provided that will be required by the Yocto recipe to build the kernel module.
To ensure that the kernel module is baked into the image, we add:
```bitbake
IMAGE_INSTALL:append = " mcp3008-mod" 
```
to the conf/local.conf file in the build directory.

The recipe file is located at:<br>
https://github.com/MichaelMcGetrick/meta-stm32mp1-custom/blob/master/recipes-mcp/mcp3008-mod/mcp3008-mod_0.1.bb. 
<br>
<br>
<br>
To ensure that the application is baked into the image, we add:

```bitbake
IMAGE_INSTALL:append = " spiapp" 
```
to the conf/local.conf file in the build directory.


#### **5.3 Testing data collection on the SPI bus**
On the target, the kernel module mcp3008.ko is located in /lib/modules/6.1.28/extra. The spi bus and mcp3008 data collection can be tested using the program located at https://github.com/MichaelMcGetrick/meta-stm32mp1-custom/tree/master/recipes-apps/spi_app/files/src. Since the kernel module is built as a loadable kernel module, it must be loaded into the kernel using either <i>modprode</i> or <i>insmod</i>. Then, on the target, the test program may be run:
```bitbake
cd /usr/bin
insmod /lib/modules/6.1.28/extra/mcp3008.ko
./spi_app
```
Figure 5.1 shows the use of a Digilent Analog Discovery 2 signal generator to provide an analog system to the input of the MCP3008. For this simple test, the MCP3008 is sampling at 100Hz. Figure 5.2 shows the ouput of the MCP3008 in a Minicom terminal. The layout and connections between the STM32MP157F, MCP3008 and Digilent signal generator are illustrated in Figure 5.3.  

<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/digilent.png" width=75% height=75%>
<br>
<b>Figure 5.1: Using the Digilent Analog Discovery 2 to generate a steady 2V output</b>
<br>
<br>
<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/mcp3008_out.png" width=60% height=60%>
<br>
<b>Figure 5.2: Minicom terminal showing output from the MCP3008 ADC</b>
<br>
<br>
<br>
<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/digilent_mcp3008.jpg" width=60% height=60%>
<br>
<b>Figure 5.3: Circuit connections for MCP3008 ADC </b>
<br>
<br>
It is useful to work with a loadable kernel module when regular changes are made to the module during the development stage. As a standalone module it can be built quickly and separately from the kernel image and easily transferred to the target. However, when the module has been developed, and is stable, it is far more useful to compile the module as a built-in module. Then, the module can be configured as a part of the kernel configuration and added to the menuconfig facility. 



A patch has been implemented to add the driver to the kernel configuration and is located at <br>
https://github.com/MichaelMcGetrick/meta-stm32mp1-custom/blob/master/recipes-kernel/linux/stm32mp1/0001-mcp-char-driver.patch .<br>
In order to create this patch, a git repo of the current kernel-source, found in the Yocto build directory, is first created.
A suitable sub-folder within the drivers directory of the kernel source is then created (in this case <i>mcpdriver</i> under the <i>char</i> folder).
The kernel souce code for the loadable kernel module is copied to this directory and then a Makefile and Kconfig file created. The Kconfig
file configures the entries for the Menuconfig:
```bitbake
config MCP3008_DRIVER
	tristate "Device Driver for Microchip MCP3008"
	help
		MJMTek MCP3008 Driver	
```
The parent Kconfig file (in <i>char</i> directory is modified by adding:
```bitbake
source "drivers/char/mcpdriver/Kconfig"	
```

The Makefile in the parent directory is modified by adding: 
```bitbake
obj-$(CONFIG_MCP3008_DRIVER)	+= mcpdriver/	
```
The patch file may be created by:
```bitbake
git format-patch HEAD~1	
```
The bbappend file https://github.com/MichaelMcGetrick/meta-stm32mp1-custom/blob/master/recipes-kernel/linux/linux-stm32mp_%25.bbappend is modified with: <br>
```bitbake
SRC_URI += "file://0001-mcp-char-driver.patch"
```

Figure 5.4 shows an entry for the MCP3008 driver within menuconfig allowing it to be enabled as a built-in module. 
<br> 
<br>
<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/menuconfig_mcpdriver1.png" width=60% height=60%>
<br>
<b>Figure 5.4: Menuconfig listing driver for Microchip MCP3008 device</b>
<br>
<br>
#### **5.4 Sample and Display using GTK Cairo**
Figure 5.5 shows the STM32MP157F-DK2 display receiving data from the MCP3008 ADC. The simulated data is fed into the MCP3008 from the Digilent signal generator at a requested sampling rate of 2000Hz. <br>
<br>
<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/STM32MP157F-DK2-Setup.jpg" width=60% height=60%>
<br>
<b>Figure 5.5: STM32MP157F-DK2 Display with Sampled Data</b>
<br>

The frequency components in the signal are at 50Hz, 100Hz and 200Hz as seen by the Rigol FFT trace in Figure 5.6.    
<br>
<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/rigol_fft_50_100_200Hz.png" width=60% height=60%>
<br>
<b>Figure 5.6: FFT Analysis of Sampled Signal</b>
<br>
<br>
The graphical display has been developed using the GTK Cairo graphics framework. A graphics test program has been developed and the appplication recipe may be seen at
<br> 
https://github.com/MichaelMcGetrick/meta-stm32mp1-custom/blob/master/recipes-apps/gtk-cairo/gtk-cairo_0.1.bb
<br>
and
```bitbake
IMAGE_INSTALL:append = " gtk-cairo" 
```
added to the conf/local.conf file in the build directory.
A PNG image of the display was programically produced whilst running the application and transferred from the embedded target to the development machine. The graphics display may be seen more clearly in Figure 5.7.
<br>
<br>
<img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/stm32mp157f-display_3.png" width=70% height=70%>
<br>
<b>Figure 5.7: Image taken by <i>gtk_cairo</i> application executing on target</b>

<br>
The signal looks reasonable. However, it can be seen that the signal is rather sharp in places where it should be smoother and more rounded. A requested sampling rate of 2000Hz should be fine for a signal whose maximum frequency content is 200Hz - it certainly should meet the requirements of the Nyquist theorem for accurate analysis. However, as we shall see in the next article (ref), the sampling integrity begins to deteriorate significantly as we attempt to sample at higher and higher sample rates. 
<br>



   



### **References**
1. <a id="1" href="https://www.st.com/en/microcontrollers-microprocessors/stm32mp157f.html">https://www.st.com/en/microcontrollers-microprocessors/stm32mp157f.html</a> <br>
2. <a id="2" href="https://www.st.com/en/development-tools/stm32cubeprog.html">https://www.st.com/en/development-tools/stm32cubeprog.html</a> <br>
3. <a id="3" href="https://wiki.st.com/stm32mpu/wiki/WLAN_overview">https://wiki.st.com/stm32mpu/wiki/WLAN_overview</a> <br>
4. <a id="4" href="https://wiki.st.com/stm32mpu/wiki/How_to_setup_a_WLAN_connection">https://wiki.st.com/stm32mpu/wiki/How_to_setup_a_WLAN_connection</a>
5. <a id="5" href="https://www.st.com/resource/en/user_manual/um2637-discovery-kits-with-increasedfrequency-800-mhz-stm32mp157-mpus-stmicroelectronics.pdf">Stm3mp157f-dk2 User Manual</a> <br> 
6. <a id="6" href="https://www.st.com/resource/en/reference_manual/dm00327659.pdf">https://www.st.com/resource/en/reference_manual/dm00327659.pdf</a> <br>
7. <a id="7" href="https://www.alldatasheet.com/datasheet-pdf/pdf/112132/DALLAS/DS3231.html">https://www.alldatasheet.com/datasheet-pdf/pdf/112132/DALLAS/DS3231.html</a> <br>
8. <a id="8" href="https://docs.yoctoproject.org/kernel-dev/common.html#applying-patches">https://docs.yoctoproject.org/kernel-dev/common.html#applying-patches</a> <br>
9. <a id="9" href="https://wiki.st.com/stm32mpu/index.php?title=STM32CubeProgrammer_flashlayout&stableid=53554">https://wiki.st.com/stm32mpu/index.php?title=STM32CubeProgrammer_flashlayout&stableid=53554</a> <br>


