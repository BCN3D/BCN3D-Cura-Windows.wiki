Sometimes when releasing new firmware updates, it's necessary to update the files of the LCD Display in order to get new functionalities and menus. 

> ### Format the micro SD Card  
It's not always necessary but we recommend you to format the micro SD card of the LCD Display, you need to do it in **FAT16**. In Windows you can use the native format tool or [this official tool](https://www.sdcard.org/downloads/formatter_4/)   

>FAT32 will not work!

1. Go to Windows logo, type `cmd` and open a command prompt.
2. From there type `DISKPART` and press intro. It will open the diskpart app in the terminal.

![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/formatSD/1.png)

3. Type `list disk`

![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/formatSD/2.png)

4. Type `select disk 2` (for me the SD was disk 2, select the one which has the same size as the Storage SD: around 7500MB)

![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/formatSD/3.png)

5. Type `list part` 

![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/formatSD/4.png)

6. Type `clean`

![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/formatSD/5.png)

7. Type `create part primary size=500`

![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/formatSD/6.png)

8. Type `active`

![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/formatSD/7.png)

9. Type `format fs=fat quick`

![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/formatSD/8.png)

Now you can close the command prompt.

Physically eject the sd and insert back in. Copy the SD files for the LCD.

>Caution when doing this on a MacOS machine. We recommend doing it like [this](http://www.liquidx.net/blog/2007/05/26/format-partition-as-fat16-on-mac-osx/)

***

Doing this update it's quite simple. Here you can find the steps to doing so:

   **1)** Undo the screw holding the LCD Cover and take off the micro SD card. You just need to push in and the sd card will come off. Be careful not to lose the card inside the printer. Be aware of the orientation of the SD card as well. The letter must face towards the printer. The SD card will be correctly mounted when you hear the click of the spring. 

<div style="text-align:center">
<img src="https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/cover_undo.JPG" width="500">
<img src="https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/lcd_printer.JPG" width="500">
</div>


***

   **2)** Download the SD files from the releases page ([click here!](https://github.com/BCN3D/BCN3DSigma-Firmware/releases)). The file is the one under the **"Downloads"** section with the name *SD.files.vXXX.zip*. 

unzip it. 

![Get the latest SD Files](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/SD_files.PNG)


***


   **3)** Connect the SD card to your computer and substitute the old files for the new ones. It's better if you delete all the old files and copy the new ones.


***


   **4)** DONE! Insert the SD card back on the LCD Display and close the LCD Cover. 


***

Now your LCD should be updated with new features. Bear in mind that you can always check the version installed during the splash screen at the bottom right corner. 