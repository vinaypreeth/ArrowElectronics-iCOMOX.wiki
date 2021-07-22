# Overview
The iCOMOX Monitor is a Windows GUI software application written in Python. It communicates with the iCOMOX device for the purposes of configuring the device and receiving sensor data from it. In the iCOMOX Monitor the communication interface is selected, desired sensor data is selected, and the sensor samples are displayed graphically.

  <img src="https://github.com/vinaypreeth/sample/blob/main/Monitor_overview1%20(1).png"><br/>


  <img src="https://github.com/vinaypreeth/sample/blob/main/Monitor_overview2.jpg"><br/>


 <img src="https://github.com/vinaypreeth/sample/blob/main/Monitor_overview3.png"><br/>


   <img src="https://github.com/vinaypreeth/sample/blob/main/Monitor_overview4.png"><br/>

    
   <img src="https://github.com/vinaypreeth/sample/blob/main/Monitor_overview5.png"><br/>


   <img src="https://github.com/vinaypreeth/sample/blob/main/Monitor_overview6.png"><br/>
  
  <p align="center"><b>Figure: Monitor Overview</b></p>.

Main Window comprises the following components:

* Top Menu Bar – Displays the File – Exit and Help – About tabs.
* Communication Panel - contains the following features:
   * USB/SMIP/TCP-IP communication selection (1).
   * Drop down menu for the COM port selection of the iCOMOX USB Manager (2).
   * Drop down menu the SmartMesh (SMIP) mote selection (3).
   * Connect/Disconnect button to enable/disable communication (4).
   * Colored Status Indicator (5).
   * Drop down menu and text field for the TCP server IP address and port (6).
   * Connected client name and ID (7).

  <div align="center"><img src="https://github.com/vinaypreeth/sample/blob/main/Communication_Panel.png">
       <p><b>Figure: Communication Panel</b></p></div>

* Status Bar - Displays connection status, errors and SMIP data packets numbering.

## Tab Views
The Main Window provides the following six-tab views:

* Live Data
* Statistic
* Configuration
* Information
* EEPROM
* Clients
### Live Data View

 <div align="center"><img src="https://github.com/vinaypreeth/sample/blob/main/Monitor_Live_Data_View.png">
       <p><b>Figure: Monitor Live Data View</b></p></div>

The Live Data view provides a live display of the collected data as well as anomaly detection algorithm configuration and display. The following data are displayed:

* Axis selection
* Vibrations Spectrum (from both analog and low power accelerometers)
* Magnetic Field Spectrum
* Tachometer - Displays the motor speed, calculated by sensing the variations in the motor’s magnetic field
* Acoustic Spectrum

### Statistics View
The Statistics view displays live statistical information extracted from the acquired sensor data. The information for each axis is presented separately.

<div align="center"><img src="https://github.com/vinaypreeth/sample/blob/main/Monitor_Statistics_View.png">
       <p><b>Figure: Monitor Statistics View</b></p></div>

### Configuration View

  <img src="https://github.com/vinaypreeth/sample/blob/main/Monitor_Configuration_View.png">
     <p align="center"><b>Figure: Figure: Monitor Configuration View</b></p>

The Configuration View displays the following three main functional areas:

* Data Acquisition:

Output channel selection – USB or Auxiliary (TCP/IP / SMIP).
   * Raw data mode sensor selection for data acquisition and display in the Main Window.
   * Save data to SD card – `Refer to the SD Card chapter`.
   * Anomaly detection – enables the use of anomaly detection algorithm (configured and displayed in the Live Data tab) – `Refer to the Anomaly Detection chapter.`
   * Configure periodic scheduled reporting – Set the iCOMOX PoE to transmit a fixed amount (repetitions) of selected sensors samples, every certain amount of minutes (activation period).
   * Set – Send a set configuration command to the iCOMOX, to have it configured in accordance with the selected checkboxes.
   * Get – Read and display the iCOMOX current configuration.

* Save to File - Enables saving currently acquired live sensor data into a log “xlsx” file.

   * Select the directory – choose the path on your PC for the data file to be saved.
   * Select sensor data to save - Select which sensors data should be saved to the data file.
   * Start/stop log file recording.
 
   > **Note**: After selecting the Save to File option, the directory for file storage must be specified by clicking Browse button. Afterwards, the required sensor data to be saved into the log file must be selected. Once this has been done, the user can click the “Start” button at any time, while the iCOMOX is connected, to start the data recording. When the user presses the “Stop” button, the system stops recording the data and saves the log file in the specified directory.

* Miscellaneous:

   * Reset – sends a hardware or software reset command to the iCOMOX. Software reset resets the iCOMOX by performing a soft reset to the ADUCM4050 MCU. Hardware reset shuts down the circuit’s input voltage, then starts it again.
 
 > **Note:** After resetting the iCOMOX using the Monitor Reset button, to complete the reset action it is necessary to:<br\>
 > *In USB mode - click ‘Disconnect’ and then ‘Connect’.<br\>
 > *In TCP/IP mode – re-select the iCOMOX PoE client from the client table.

   * Binary file to text file conversion –` Converts the binary data file to readable text format`

### Information View

 <div align="center">   <img src="https://github.com/vinaypreeth/sample/blob/main/Monitor_Information_View.png">
   <p><b>Figure: Monitor Information View</b></p></div>

The Information View displays the following data:

* iCOMOX hardware information:
   * Type/Edition
   * Board revision
   * MCU serial number
* iCOMOX firmware information:
   * Firmware release version
   * Firmware build version
   * Production serial number.
   * Part number.
* Name – User configurable string, describing the iCOMOX client.
* BIT status code – Built-in test result.
   * 0x00 means that all components passed the test successfully. Other status codes represent sensors that did not pass the test (in such case, please refer to the [Troubleshooting](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables) page)

### EEPROM View
 <div align="center"> <img src="https://github.com/vinaypreeth/sample/blob/main/Monitor_EEPROM_View.png">
   <p><b>Figure:Monitor EEPROM View</b></p></div>

The Configuration View displays the following functionalities:

* Part number text field (read only) – displays the part number.
* Serial number (read only) – displays the connected iCOMOX PoE unique serial number.
* Name (r/w) – Allows the user to set the iCOMOX with a custom identification string (for example, “Water pump A floor 2”).
* Board type (read only) – displays the iCOMOX board type: NB-IoT/SMIP/PoE.
* Board revision (read only) – displays the board revision.
* Client static IP address – Configures a static IP for the iCOMOX client within the LAN.
* Mask address – The mask address of the LAN in which the iCOMOX and the PC running the iCOMOX Monitor resides.
* Default gateway – The default gateway of the LAN in which the iCOMOX and the PC running the iCOMOX Monitor resides.
* Server IP address (r/w) – The IP address of the machine running the iCOMOX Monitor.
* Server port (r/w) – The port number representing the machine running the iCOMOX Monitor.
* Delay before connecting [sec] – A delay in seconds between each re-connection attempt.
* Read EEPROM button – Clicking this button will display the settings already programmed to the EEPROM in the text corresponding text fields.
* Program EEPROM button – Clicking this button will result in programming the settings inserted in the text fields to the EEPROM.
* Verify EEPROM button – Clicking this button will perform a comparison between the settings written in the text fields, and the settings programmed to the EEPROM, and display success/failure in the status bar.

### Clients View
   <div align="center"> <img src="https://github.com/vinaypreeth/sample/blob/main/Monitor_Clients_View.png">
   <p><b>Figure:Monitor EEPROM View</b></p></div>

* client table – Displays the list of iCOMOX clients currently connected to the TCP/IP server.
   * Type – SMIP/NB-IoT/PoE
   * iCOMOX Name – User configurable string, for example: “PoE Roof, Antenna motor”
   * Unique ID – A factory programmed ID, unique to each individual iCOMOX board.
   * IP address + Port – Shows the remote IP address and port of an iCOMOX client.
* Deselect client button – Stops the selected iCOMOX live data from being displayed in the Live Data view. Once clicked, get/set commands from the configuration tab will no longer apply.
* Disconnect client button – Disconnects the iCOMOX client from the TCP/IP server. Has the same implications as the Deselect buttons with the addition of causing the iCOMOX to re-connect to the TCP/IP server.

## Installing the iCOMOX Monitor
To install the iCOMOX Monitor, perform the following steps:

1. Download the iCOMOX installer file from:<br/>http://www.shiratech-solutions.com/products/icomox/.

1. Run the installer file (the ‘iCOMOX Monitor 2.7.0.msi’ file) to launch the installer. The Setup Wizard opens.

    <img src="https://github.com/vinaypreeth/sample/blob/main/iCOMOX_Monitor_Installer.png" height="35%" width="40%">
  <p><b>Figure: iCOMOX Monitor Installer</b></p>

1. Click Next. The Create Application Shortcuts window opens.

   <img src="https://github.com/vinaypreeth/sample/blob/main/iCOMOX_Monitor_Desktop_icon.png" height="35%" width="40%">
   <p><b>Figure: Figure: iCOMOX Monitor Desktop icon</b></p>

