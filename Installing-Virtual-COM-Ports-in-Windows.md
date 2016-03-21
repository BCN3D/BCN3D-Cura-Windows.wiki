Sometimes is necessary to connect the printer to the computer to do some debugging, upgrade the firmware or simply because you prefer to drive the printer with a host software in your computer. 

The BCN3D Sigma's electronics has a built-in FTDI USB to UART converter chip that handles serial communication with the PC. This chip is quite famous in electronics and it's very probable you have it already installed the drivers before, even without noticing. 

When you plug in a new device on your PC, Windows (7 minimum) should recognize it and search for the drivers online. Sometimes it doesn't succeed and you need to install the drivers manually. Here's how:

* Go to the [FTDI VCP drivers webpage](http://www.ftdichip.com/Drivers/D2XX.htm) and donwload the correct drivers for your operating system. We recommend downloading and installing the **setup executable** down in the comments column. It's easier. 

* Once downloaded, unzip them if needed and install the drivers. Follow the steps. Finally reboot your computer. 

* Now, the printer should be visible under _Ports (COM & LPT)_ in windows [device manager](http://windows.microsoft.com/es-es/windows/open-device-manager#1TC=windows-7).

![device manager](http://www.usconverters.com/images/device-manager.jpg)

If you have any problems, please refer to the [official documentation from FTDI](http://www.ftdichip.com/Support/Documents/InstallGuides.htm). There you will find all the guides and troubleshoothing needed. Here's an [example of the guide](http://www.ftdichip.com/Support/Documents/AppNotes/AN_119_FTDI_Drivers_Installation_Guide_for_Windows7.pdf) for windows 7.