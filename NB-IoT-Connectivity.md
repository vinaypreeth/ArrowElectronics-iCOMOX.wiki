The iCOMOX NB IoT product can also connect with the Windows-based iCOMOX Monitor GUI software (or any cloud based application) via an NB IoT connection. This is achieved by installing a SIM card in the iCOMOX device. Then the APN settings, and TCP server IP address and port (or MQTT parameters) are programmed into the EEPROM of the iCOMOX via the USB connection.

<img src="https://github.com/vinaypreeth/sample/blob/main/iCOMOX%20NB-IoT-dataflow.png" width="85%">
<p align="center"><b>Figure: iCOMOX NB-IoT Dataflow</b></p>

Then the connection method in the iCOMOX Monitor GUI is switched to TCP/IP mode. All features of the iCOMOX and GUI will operate similarly however the update rate may differ.

See the [User Manual](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables) for instructions for configuring the connection and further details. Refer to the section "Connecting the iCOMOX NB-IoT to a TCP Server Over NB-IoT."

A thorough explanation for NB-IoT is outside the scope of this documentation because it depends on many factors such as wireless provider, firewall settings, and so on. An example is nevertheless provided below using a SIM card provided by 1NCE using a TCP connection.

* If the iCOMOX is not already connected to your computer with a USB cable from a previous step, connect it now.
* Start the iCOMOX Monitor software.
* Select the appropriate COM port.
* Click on the radio button for USB
* Click the Connect button. The button turns green to indicate connection.
* Select the Configuration tab and deselect the checkbox "Raw sensors data to acquire"
* Click the Set button.

 <img src="https://github.com/vinaypreeth/sample/blob/main/iCOMOX_config_settings.png" width="75%">

* Select the E2PROM tab and enter the Context type, authentication, and APN settings for your wireless provider.
* Enter the IP address and port for the server to which you plan to connect your iCOMOX device. (Or enter MQTT parameters if using MQTT.)
* Set the "Reconnecting delay" to 5 seconds.
* Insure that "Manual operator selection" and "Use SSL" checkboxes are both deselected.
* Click Program EEPROM then Verify EEPROM

<img src="https://github.com/vinaypreeth/sample/blob/main/iCOMOX_eeprom_settings_for_1nce.png" width="75%">

* Open iCOMOX Software on the server located at the remote address specified in E2PROM tab.
* Click on the Clients tab to see available clients. Select the client that was just setup in these previous steps. For further detail and an image of this tab, see the iCOMOX User Manual and locate the section that addresses Monitor -> Clients View.
* Click on the Configuration tab, check the box "Raw sensors data to acquire", and click the Set button.
* In the Configuration tab, click the "Reset" button to reset the remote device.
* Click on the Live Data tab and watch for data collection.
* See https://www.mcc-mnc.com/ for more information about mobile data networks by country.

