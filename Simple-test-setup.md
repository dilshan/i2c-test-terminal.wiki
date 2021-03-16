The below diagram illustrates the simple layout to test the I2C terminal. In this layout I2C terminal is connected to the [_24LC01_](https://www.microchip.com/wwwproducts/en/24LC01B) Serial EEPROM IC. 

![Connection between 24LC01 and I2C Terminal](images/i2c-tester-sample-connection.jpg)

The sample result tested with the above setup is listed below:

<pre>
I2C Terminal - Copyright (c) 2021 Dilshan R Jayakody. (jayakody2000lk@gmail.com)
Type &quot;<font color="#D3D7CF"><b>help</b></font>&quot; to list down the available commands. Enter &quot;<font color="#D3D7CF"><b>help [COMMAND]</b></font>&quot; to get the information about the specific command.
Current I2C output voltage: <font color="#D3D7CF"><b>3.3V</b></font>
&gt; init 100
&gt; start
<font color="#C4A000">A START condition has been transmitted.</font>
&gt; write-address 0xA0
<font color="#C4A000">Slave address with WRITE flag has been transmitted, ACK has been received.</font>
&gt; write 0
<font color="#C4A000">Data byte has been transmitted, ACK has been received.</font>
&gt; write 0xAB
<font color="#C4A000">Data byte has been transmitted, ACK has been received.</font>
&gt; write 0xCD
<font color="#C4A000">Data byte has been transmitted, ACK has been received.</font>
&gt; write 0xEF
<font color="#C4A000">Data byte has been transmitted, ACK has been received.</font>
&gt; stop
&gt; start
<font color="#C4A000">A START condition has been transmitted.</font>
&gt; write-address 0xA0
<font color="#C4A000">Slave address with WRITE flag has been transmitted, ACK has been received.</font>
&gt; write 0
<font color="#C4A000">Data byte has been transmitted, ACK has been received.</font>
&gt; start
<font color="#C4A000">A repeated START condition has been transmitted.</font>
&gt; write-address 0xA1
<font color="#C4A000">Slave address with READ flag has been transmitted, ACK has been received.</font>
&gt; read ack
<font color="#C4A000">Data byte has been received, ACK has been returned.</font>
Data: 0xab
&gt; read ack
<font color="#C4A000">Data byte has been received, ACK has been returned.</font>
Data: 0xcd
&gt; read ack
<font color="#C4A000">Data byte has been received, ACK has been returned.</font>
Data: 0xef
&gt; read nack
<font color="#C4A000">Data byte has been received, NOT ACK has been returned.</font>
Data: 0xa1
&gt; stop
&gt; exit
</pre>