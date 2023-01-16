Welcome to the RelayFi wiki! Here you can find the documentation related to RelayFi esp32-based relay board.

##  Pinout

## How to use RelayFi With TASMOTA?

* The easiest way to install TASMOTA on RelayFi can be possible using the TASMOTA web tools, No need to set up any ide, no programming knowledge is required for this step.

* Visit the link below and follow the on-screen instruction from the TASMOTA web installer webpage.
      
https://tasmota.github.io/install/

* Now select the tasmota version according to your region and device as ESP32.

<p align="center">
<img src="https://github.com/coredataglobal/RelayFi/blob/main/Images/tasmota_select.png?raw=true" width="700" height="400" />
</p>

* Now click on connect button and select COM port. 
<p align="center">
<img src="https://github.com/coredataglobal/RelayFi/blob/main/Images/tasmota_install.png?raw=true" width="700" height="400" />
</p>
* If the COM port is not appearing after connecting the board, You have to install CH340 Driver. you can download and install it from the below link.

https://github.com/coredataglobal/RelayFi/blob/main/Drivers/CH34x_Install_Windows_v3_4.EXE

* Now Configure the WiFi using WiFi Manager. It supports only 2.4GHz routers.
* once configured, it will show the connected IP address on the serial monitor. Now visit the device by entering the IP address on your browser, Make sure your PC/Laptop is connected to the same network.
* Now navigate to **configuration >> Configure Module**, then select the Module Type as **ESP32-DevKit (1)**, and configure the pinout as follows and click on save to save the configuration. It will reboot the system.
<p align="center">
<img src="https://github.com/coredataglobal/RelayFi/blob/main/Images/tasmota_pinout.PNG?raw=true" width="500" height="500" />
</p>
* Now the webpage will appear like this after reboot, One can control the relay from by pressing these buttons.

<p align="center">
<img src="https://user-images.githubusercontent.com/114281669/194279520-ba7696b2-3015-4a56-8c80-edff344f101e.png" width="500" height="500" />
</p>
