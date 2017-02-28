Sometimes when releasing new firmware updates, it's necessary to update the files of the LCD Display in order to get new functionalities and menus. 

> ### Format the micro SD Card  
It's not always necessary but we recommend you to format the micro SD card of the LCD Display, you need to do it in **FAT16**. In Windows you can use the native format tool or [this official tool](https://www.sdcard.org/downloads/formatter_4/)   

>FAT32 will not work!


>As it's a defective SD we will send you a new 8GB SD Card (class 10) for gcode storage.
 format the Storage SD (8GB) to be used as LCD SD.
Go to windows logo, type cmd and open a command prompt.
from there type DISKPART and press intro. It will open the diskpart app in the terminal.Imágenes integradas 1
type list diskImágenes integradas 2
type select disk 2 (for me the SD was disk 2, select the one which has the same size as the Storage SD: around 7500MB)Imágenes integradas 3
type list partImágenes integradas 4
type cleanImágenes integradas 5
type create part primary size=500Imágenes integradas 6
type activeImágenes integradas 7
type format fs=fat quickImágenes integradas 8
Now you can close the command prompt
Physically eject the sd and insert back in. Copy the SD files for the LCD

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