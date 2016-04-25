In this guide, you will find all the steps needed to install the latest version of **Pronterface software** and how to configure it to make it work with the **BCN3D Sigma**.

1. Go to [Pronterface official page](http://www.pronterface.com/) and click on the **Download** section.

    ![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/Pronterface/download_button.png)


2. In the Download section, click on "**Windows & OSX binaries**".

    ![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/Pronterface/download_apartat.png)


3. Now you have to select the correct ZIP depending on your OS. In **green** is marked the download file for **MacOS** and in **red** is marked the download file for **Windows**.

    ![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/Pronterface/download_final.png)


4. Now extract the ZIP that you have dowloaded and go to the extracted folder.


5. Open the file "**pronterface.exe**"

    ![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/Pronterface/Executable.png)


6. Now you need to change the information of our printer in the settings tab. Go to **Settings** -> **Options**.

    ![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/Pronterface/options_selection.png)


7. Write the correct configuration parameters according to the following image.

    ![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/Pronterface/config.png)


8. Try to start the communication with the printer. Firstly you have to set the correct serial port pressing the **Port** button. 

    ![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/Pronterface/port_set.png)


9. Now press the **Connect** button. The program will try to connect to the printer. 

    > *NOTE: If the printer it's properly connected, it will reset when button is pressed.*

    ![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/Pronterface/connect.png)


10. If this message appears on the command prompt, the printer it's properly connected.

    ![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/Pronterface/conection_ok.png)


**Congratulations!** Now you are ready to use Pronterface with your BCN3D Sigma. If you want to use it with any other printer from BCN3D Technologies, you only have to change the settings of the printer and it will work flawlessly.

Here it's an overview of the main interface:

![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/Pronterface/overview.png)

* In **red** is marked the printer connection section. Here you can set the connection port and baudrate. You can also disconnect the printer and reset the connection.

    > Remember that the Baudrate will be 250000 for the **BCN3D Sigma**

* In **green** is marked the printer control section. Here you can adjust temperatures, do manual autohoming, set extruder temperatures, move the axis, and many more.

* In **blue** is marked the file section. Here you can load a file from the computer and print via the USB cable. If you disconnect the printer the print will stop.

* In **orange** is marked the print simulation area. Here you can see how the design will be printed and where in the build platform.

* In **purple** is marked the command prompt. Here you can see what you are sending to the printer and what it returns to you. 
* In **yellow** is marked the Gcode sender. Here you can directly send a Gcode to the printer like M303 for auto PID tune. We'll use this area to send g-codes manually.