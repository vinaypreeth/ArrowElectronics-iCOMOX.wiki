The iCOMOX Flash Programmer is a Windows utility for programming the flash memory of the iCOMOX via the USB-C port. It is based on the CrossCore Serial Flash Programmer™ by Analog Devices.

# Installing the iCOMOX Flash Program
To install the iCOMOX Flash Programmer, perform the following steps:

1. Download and run the latest version of the iCOMOX Flash Programmer from: https://www.shiratech-solutions.com/products/icomox/<br/>
 The iCOMOX Flash Programmer Setup Wizard open
 
   <img src="https://github.com/vinaypreeth/sample/blob/main/iCOMOX_Flash_Programmer_Installer.png" height="35%" width="45%">
   <p><b>Figure: iCOMOX Flash Programmer Installer</b></p>

1. Click Next. The Setup Type window opens.

   <img src="https://github.com/vinaypreeth/sample/blob/main/iCOMOX_Flash_Programmer_Installer(setup%20type%20window%20opens).png" height="35%" width="45%">
   <p><b>Figure: iCOMOX Flash Programmer Installer</b></p>

1. Click Typical. The Select Installation Folder window opens.

   <img src="https://github.com/vinaypreeth/sample/blob/main/iCOMOX_Flash_Programmer_Installer(select%20installation%20folder).png" height="35%" width="45%">
   <p><b>Figure: iCOMOX Flash Programmer Installer</b></p>

1. Browse to the installation path on your PC and click Next. The Begin Installation window opens.

   <img src="https://github.com/vinaypreeth/sample/blob/main/iCOMOX_Flash_Programmer_Installer(Browse%20to%20installation%20path).png" height="35%" width="45%">
   <p><b>Figure: iCOMOX Flash Programmer Installer</b></p>

1. Click Install to begin installation. The License Terms window appears.

   <img src="https://github.com/vinaypreeth/sample/blob/main/iCOMOX_Flash_Programmer_Installer(click%20begin%20to%20installation).png" height="35%" width="45%">
   <p><b>Figure: iCOMOX Flash Programmer Installer</b></p>

1. When additional installations are required:<br/>
  a. Follow the relevant instructions.<br/>
  b. Select the ‘I agree to the license terms and conditions’ checkbox.<br/>
  c. Click Install, restart the PC and repeat the installation process from Step 1.

1. When additional installations are **not** required:<br/>
  a. Select the ‘I agree to the license terms and conditions’ checkbox.<br/>
  b. Click Install. The Successfully Installed window appears.

   <img src="https://github.com/vinaypreeth/sample/blob/main/iCOMOX_Flash_Programmer_Installer(successfully%20window).png" height="35%" width="45%">
   <p><b>Figure: iCOMOX Flash Programmer Installer</b></p>
1. Click Finish to complete the installation process.

# Flashing
## Flashing the iCOMOX SMIP
To program the Flash, perform the following steps:

1. Disconnect the USB cable from the iCOMOX SMIP.

    > **Note:** After disconnecting the USB cable, make sure that the switch is off, to prevent the iCOMOX SMIP from consuming the batteries.
 
1. Detach the iCOMOX SMIP from the motor, by removing the mounting element from the back side of the iCOMOX SMIP.

1. Remove the 4 screws on the back of the iCOMOX SMIP to remove the iCOMOX SMIP cover.

   > **Note:** For more detailed instructions regarding the unmounting and opening of the iCOMOX, refer to page [Battery Replacement](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables).

   <img src="https://github.com/vinaypreeth/sample/blob/main/Removing%20the%20iCOMOX%20Cover.png" height="35%" width="40%">
   <p><b>Figure: Removing the iCOMOX Cover</b></p>

1. Launch the iCOMOX Flash Programmer.

1. Click the Browse button to select the .hex file to be programmed.

   <img src="https://github.com/vinaypreeth/sample/blob/main/iCOMOX_Flash_Programmer%20(1).png" height="35%" width="50%">
   <p><b>Figure:iCOMOX Flash Programmer</b></p>

   > **Note:** For the PC to correctly recognize the iCOMOX, the FTDI driver must be installed. For installation instructions, refer to [Appendix](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables).

1. Connect the iCOMOX SMIP to the PC using the USB-C cable and turn the iCOMOX SMIP on by sliding the slide switch on the iCOMOX SMIP in the direction of the LED (the direction opposing the USB-C cable).
 
   <img src="https://github.com/vinaypreeth/sample/blob/main/Switching_the_iCOMOX_on.png" width="35%">
   <p><b>Figure:Switching the iCOMOX on</b></p>

1. Locate the BOOT and RESET buttons on the iCOMOX SMIP and perform the following sequence:<br/>
   a. Hold down both the BOOT and the RESET buttons.<br/>
   b. Release the RESET button.<br/>
   c. Release the BOOT button.<br/>

   <img src="https://github.com/vinaypreeth/sample/blob/main/BOOT_and_RESET_Buttons.png" width="35%">
   <p><b>Figure:The BOOT and the RESET Buttons</b></p>

   <img src="https://github.com/vinaypreeth/sample/blob/main/Serial_Port_drop-down_menu%20(1).png" height="35%" width="50%">
   <p><b>Figure:The Serial Port Drop-down menu</b></p>

1. Select the suitable COM port (USB Serial Port) from the drop-down menu and click Start. Flashing should begin.

   > **Note:** You can launch the Device Manager prior to performing this step, to verify which COM port to choose in later steps.
   
   <img src="https://github.com/vinaypreeth/sample/blob/main/Done-iCOMOX_Monitor%20(1).png" height="35%" width="50%">
   <p><b>Figure:“Done"</b></p>

1. Verify that “Done” appears at the end of the status report, indicating that flashing was successful.

    > **Note:** [Page explains how to read the flash version. This method can be used to verify the flash has been successfully updated.](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables)

1. Restart the iCOMOX by clicking the RESET button (see Figure: The BOOT and the RESET Buttons in Step 7) on the iCOMOX, or by disconnecting the USB cable and switching the iCOMOX switch off and then back on.

1. Launch the iCOMOX Monitor, connect to the iCOMOX using the USB cable, then navigate to the Information tab. To verify that the flashing was successful, verify that the Information tab displays the correct firmware version.

  > **Note:** In case that the Information tab does not display the iCOMOX firmware version, please first try reconnecting by using the Disconnect/Connect button.

## Flashing the iCOMOX NB-IoT/PoE
To program the Flash, perform the following steps:
<hr/>
<b>CAUTION:</b>While programming of the flash is in progress, do not stop the programming process or disconnect the USB cable, as it may result in permanent and irreversible damage to the flash.
<hr/>
1. Launch the iCOMOX Flash Programmer.

1. Click the Browse button to select the .hex file to be programmed.

   <img src="https://github.com/vinaypreeth/sample/blob/main/iCOMOX_Flash_Programmer%20(1).png" height="35%" width="50%">
   <p><b>Figure:iCOMOX Flash Programmer</b></p>

   > **Note:** For the PC to correctly recognize the iCOMOX, the FTDI driver must be installed. For installation instructions, refer to [Appendix](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables).

1. Perform the following sequence:<br/>
  A. Connect the iCOMOX to the PC using the USB-C cable.<br/>
  B. hold down the Bootloader button (the button next to the power switch).<br/>
  C. Turn the iCOMOX on by sliding the slide switch on the iCOMOX in the direction opposing the USB-C cable.<br/>
  D. Release the Bootloader button.
  
   <img src="https://github.com/vinaypreeth/sample/blob/main/Switching_iCOMOX_ON-NB-IoT_PoE.png" height="35%" width="50%">
   <p><b>Figure:Switching the iCOMOX on</b></p>

   <img src="https://github.com/vinaypreeth/sample/blob/main/Serial_Port_drop-down_menu%20(1).png" height="35%" width="50%">
   <p><b>Figure: The Serial Port drop-down menu</b></p>

  Select the suitable COM port (USB Serial Port) from the drop-down menu and click Start. Flashing should begin.

   > **Note:** You can launch the Device Manager prior to performing this step, to verify which COM port to choose in later steps.

   <img src="https://github.com/vinaypreeth/sample/blob/main/Serial_Port_drop-down_menu.png" height="35%" width="50%">
   <p><b>Figure: "Done"</b></p>

1. verify that “Done” appears at the end of the status report, indicating that flashing was successful.

1. Restart the iCOMOX by switching the iCOMOX switch off and then back on.

1. Launch the iCOMOX Monitor, connect to the iCOMOX using the USB cable, then navigate to the Information tab. To verify that the flashing was successful, verify that the Information tab displays the correct firmware version.

  > **Note:** In case that the Information tab does not display the iCOMOX firmware version, please first try reconnecting by using the Disconnect/Connect button
