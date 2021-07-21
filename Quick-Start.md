## Introduction
The first step in using any iCOMOX product is to confirm the sensors are capturing and reporting data. All products have a USB connection and can be easily verified in this way. There are further instructions for other connectivity options at the end of this page.

Before running the iCOMOX Data Acquisition Kit for the first time, perform the following steps:

1. To ensure that you are running the latest firmware version, start with downloading and flashing the latest firmware version.

1. Install the iCOMOX Monitor.

    > **Note:** For the PC to correctly recognize the iCOMOX, the FTDI driver must be installed. For FTDI driver installation instructions, refer to Appendix: FTDI D2XX Driver.

1. Communication with the iCOMOX is enabled via both **serial USB cable connection** and through the **SmartMesh connection**. Choose your preferred communication method and follow the instructions in the corresponding section.
 
# Connecting with the USB Cable
To connect with the USB cable, perform the following steps:

1. Note that due to the functionality of the USB chip on the iCOMOX device it may be necessary to disconnect USB hubs from the computer even if hubs are being used to supply other unrelated USB devices. USB hubs can introduce connectivity problems with the iCOMOX device.

1. Insure that the USB connection is very tightly coupled to the iCOMOX device. Connections that are inadequately tight can deliver power to the device but result in intermittent or bad data connections. Once tightly coupled, tighted the screws to insure a continuously suitable connection.

1. Turn on the iCOMOX by sliding the slide switch on the iCOMOX (see page - Connecting iCOMOX).

1. Connect the iCOMOX to the Windows PC using the USB-C cable.

1. The iCOMOX LED will illuminate in orange and the board will vibrate for 2 seconds, indicating that the built-in test is in progress. Once completed, the iCOMOX LED will be illuminated in green, signaling that the iCOMOX has loaded successfully. If a hardware malfunction has been detected, the LED will illuminate in red (refer to the Troubleshooting page).

1. Launch the Device Manager and note which COM port represents the iCOMOX.

1. Launch the iCOMOX Monitor (when installation is required, refer to page -Monitor Installation Instructions). Monitor Launch can take up to 40 seconds.

1. In the Communication panel, select the USB communication mode.

1. From the COM port drop-down menu, select the suitable COM port (refer to previous step).

    > **Note:** If the COM port drop-down menu is empty, close the iCOMOX Monitor window, check the USB connection, turn the iCOMOX off and then on again, and repeat from previous steps.
     
    
     <img src="https://github.com/vinaypreeth/sample/blob/main/Monitor_Configuration_tab_USB.png" height="450" width="650" align="center">
     <div align="center"><b>Figure: The Monitor Configuration Tab</b></div> 

10. Click the Configuration tab and from the Configuration view, select the sensor data to be acquired.

11. Click Connect.

   > **Note**: After clicking the blue Connect button, the Monitor establishes communication with the iCOMOX. The Colored Status Indicator color changes, as described in the following table.

   **The Colored Status Indicator Color Table – USB Connection**
  |Status Indicator Color	|Significance|
|:-----------------------------:|:--------------|
|<img src="https://github.com/vinaypreeth/sample/blob/main/red.png" height="30px" align="">     |         Disconnected|
|<img src="https://github.com/vinaypreeth/sample/blob/main/yellow.png" height="30px">	    |  Trying to establish wired communication with the iCOMOX|
|<img src="https://github.com/vinaypreeth/sample/blob/main/green.png" height="30px">	     |                 Wired communication established|

  > **Note:** 5-10 seconds after the Colored Status Indicator in the iCOMOX Monitor Software turns green, the signals from the sensors appear on the plots. The green LED on the iCOMOX device blinks repeatedly when data is being transferred from the iCOMOX to the PC. When data is not being transferred, the green iCOMOX LED remains green during normal operation or red if the built-in self-test has failed indicating possible hardware malfunction.

12. Verify the following, which signifies that the connection has been established successfully:
    * The Colored Status Indicator is green.
    * The Status Bar displays the Connected to iCOMOX message.
    * The iCOMOX green LED should repeatedly toggle on and off.

    <img src="https://github.com/vinaypreeth/sample/blob/main/Monitor_live_data_tab_USB.png" height="450" width="650" align="center">
      <p align="center"><b>Figure: The Monitor Live Data tab</b></p>
13. verify that live data is displayed, in accordance with the sensors selected in previous step.
# Extending iCOMOX connectivity beyond USB.
Depending on the type of product you have, click on the following link to proceed with further instructions to configure the connection.

iCOMOX SmartMesh IP
iCOMOX NB-IOT
iCOMOX POE