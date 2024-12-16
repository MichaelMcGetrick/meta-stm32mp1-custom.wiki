#  Developing a Custom Embedded Linux Image with Yocto for the STM32MP157F-DK2 Board
## **1. Overview**
<br>
<div align = "center">
   <img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/stm32mp157.png" width=50% height=50%>
   <h6>STM32MP157F-DK2 Board with TFT/MIPI DSI Display</h6>
</div>
<br>
<br>

**1. Sampling with a Standard Linux, non Real Time System  **
<br>
According to its datasheet, the MCP3008 analog to digital converter can sample at a maximum rate of 200ksps. This is for the idealised case of a transfer of 18 bytes necessary for conveying a data sample and with a top clock speed of 3.6MHz for a device running on 5V power supply. According to the datasheet, the relation between clock frequency (fc) and sampling frequency (fs) is given by
<br>
<br>
 <b>fc = 18 * fs</b> 
<br>
<br>
The datasheet implies that a device  running at 3.3 volts would deliver a maximum clock freqeuncy of 1.94MHz. For the purposes of this anaylis, we will consider a clock rate of 1MHz on the spi bus which is a safe rate preventing possible overclocking. Using the above formula, this would deliver a sample rate of around 55ksps In reality, due to the transfer requirements of three 8-bit words with the Linux Spi driver this will be reduced to around 41ksps (just under the standard audio sampling rate). The object of this analysis is to see whether our standard Linux, non real time, operating system is up to providing this degree of sampling delivery.  
