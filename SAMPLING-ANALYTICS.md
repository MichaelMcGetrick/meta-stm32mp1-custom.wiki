<div align = "center">
   <img src="https://github.com/MichaelMcGetrick/wiki_images/blob/master/stm32mp157.png" width=50% height=50%>
   <h6>STM32MP157F-DK2 Board with TFT/MIPI DSI Display</h6>
</div>
<br>
<br>
According to its datasheet, the MCP3008 analog to digital converter can sample at a maximum rate of 200kS/s. This is for the idealised case of a transfer of 18 bytes necessary for conveying a data sample and with a top clock speed of 3.6MHz for a device running on 5V power supply. According to the datasheet, the relation between clock frequency (fclk)and sampling frequency (fsam) is given by
<br>
 <b>fclk = 18 * fsam</b> 
<br>
The datasheet implies that a device  running at 3.3 volts would deliver a 107ksps sample rate for a clock freqeuncy of 1.94MHz. In reality, due to the transfer requirements of three 8-bit words with the Linux Spi driver this will be reduced to 80ksps. 
