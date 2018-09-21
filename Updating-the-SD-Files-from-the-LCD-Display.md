> ## IMPORTANT
> When a new release is done, normally is needed updating the SD files of the display. That way we can update menus, graphics and functionalities. You can find more information on how to update the [LCD SD files here](https://www.bcn3dtechnologies.com/wp-content/themes/BCN3D/pdfs/how-to-change-the-micro-sd-card-files-of-the-lcd-screen.pdf).

Sometimes when releasing new firmware updates, it's necessary to update the files of the LCD Display in order to get new functionalities and menus. 

### Format the micro SD Card  
It's not always necessary but we recommend you to format the micro SD card of the LCD Display. We support a couple of options. 

* RMPET. Oficial tool from 4D Systems. Only for Windows. Download [here](https://drive.google.com/drive/folders/0B_mZMNL93fTtaVhPN0dpRUdSUHM?usp=sharing).
* Windows native tools via command line. 
***




### RMPET. 4D Systems native Tool

Once you've downloaded the files, unzip them and you'll find an `.exe` and a `.rtf` file.
Launch the `.exe` file and you'll see the next window.

![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/RMPET/RMPET1.PNG)

Insert the SD card and select it on the Drive menu. Follow the instructions on the right column.

Press `Delete Partition Table` -> Select `Maximum FAT16 size (4GB)`-> press `Create Partition Table` with 64K of cluster size -> Press `Format`.

![](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/RMPET/RMPET2.PNG)

***

### Windows native tools via command line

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

### Updating the files

You can find more information on how to update the [LCD SD files here](https://www.bcn3dtechnologies.com/wp-content/themes/BCN3D/pdfs/how-to-change-the-micro-sd-card-files-of-the-lcd-screen.pdf). 

***

Now your LCD should be updated with new features. Bear in mind that you can always check the version installed during the splash screen at the bottom right corner. 