Chosen module: Hmc5883l Gy-273

![](Pasted%20image%2020261229122313.png)

Specifications:
* Communications Protocol: I2C
* Input Voltage: 3V to 5V


# How I2C works

There are two serial lines:
1. SDA (Serial Data): Line on which master and slave send or receive the information
2. SCL (Serial Clock): Clock-dedicated line for synchronization

There are the "speed modes". The chosen module can only support standard and fast mode, not high-speed mode.

Both lines need to be pulled up with resistors. The value of these resistors depend on the bus length, but common value is 4.7kΩ:

![](Pasted%20image%2020261229122625.png)

I'm pretty sure the Nucleo Board does this by itself.
CORRECTION - actually the module has these.

# Setting up I2C on Nucleo Board

![](Pasted%20image%2020261229122838.png)
![](Pasted%20image%2020261229122858.png)
![](Pasted%20image%2020261229122914.png)



# Using the module

