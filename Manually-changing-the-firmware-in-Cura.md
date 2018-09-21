Cura is very very versatile, it lets you upload a custom firmware to your printer without the need of an IDE (like Arduino) and no compiling at all. The only thing you need is the `.hex` file of the firmware version you want to upload. 

You can get the diferent versions of the firmware in the [releases page](https://github.com/BCN3D/BCN3DSigma-Firmware/releases). Under the release notes you will find the `.zip` files for the Firmware itself **(Source Code.zip)**. and the `.zip` file for the LCD Display **(SD.files.vXXX.zip)**. 

![SD files in zip folder](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/SD_files.PNG)

Just download the `.zip` file and unzip ip. Under the `Compiled Firmware` folder you'll find the `.hex` file we're loking for.

---

Go to Cura > Machine > Install Custom Firmware

![Custom Firmware](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/custom_firmware.png)

Navigate to the unzipped _folder of the firmware > Compiled Firmware > Select the `.hex` file_

---

The Software will start uploading the firmware and a progress bar should appear. When finish, the printer will reboot and your firmware will be uploaded. 

##IMPORTANT! 
> Be aware if the firmware version you atempt to upload needs new files for the LCD display. Notice if in the releases page there's a **SD.files.vXXX.zip**

How to change LCD SD files: [click here]( https://www.bcn3dtechnologies.com/wp-content/themes/BCN3D/pdfs/how-to-change-the-micro-sd-card-files-of-the-lcd-screen.pdf)

Not changing the LCD Display may lead to errors and malfunctions.