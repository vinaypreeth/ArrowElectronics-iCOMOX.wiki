# Introduction
COMOX is an open development platform which includes working iCOMOX device firmware and iCOMOX Monitor GUI software which communicate with each other by use of an Application Programming Interface (API) which is contained in a Software Development Kit (SDK). The SDK enables deployment of custom user applications.

The SDK can be downloaded [here ](https://www.shiratech-solutions.com/products/icomoxsmip/) and contains:

 * iCOMOX firmware source code and project
 * iCOMOX Monitor GUI software source code and project
 * iCOMOX SDK Manual
This wiki page covers only the basic concepts of the SDK. The iCOMOX SDK Manual should be referenced for further detail.

# iCOMOX Firmware
The iCOMOX device uses an ADUCM4050 ARM M4F microcontroller. The embedded firmware is written in C and includes a project created using the [CrossCore Embedded Studio IDE](https://www.analog.com/en/design-center/evaluation-hardware-and-software/software/adswt-cces.html#software-overview) and the [ICE-2000 emulator](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/emulators.html#eb-overview) by Analog Devices.

# iCOMOX Monitor GUI Software
The iCOMOX Monitor GUI Software is written in Python and can be targeted for Windows, MAC OS X, among others. The environment can be downloaded [here](https://www.python.org/) and includes an IDE. But the iCOMOX Monitor GUI project was created using a different IDE, [PyCharm](https://www.jetbrains.com/pycharm/), which supports further features. It requires a separate download and is supported on Windows, MacOS.

# API
The iCOMOX is controlled via an API with commands that are described as C structs. These commands are exchanged between the iCOMOX device and the iCOMOX Monitor GUI Software. Different interfaces can add more complexity to the layers below the API (frame sync header, fragmentation control, etc.), in order to support its transfer over the respective interface.

The API communications protocol supports messages with the following communication directions:

 * “OUT” messages from the iCOMOX Monitor GUI software to the iCOMOX device
 * “IN” from the iCOMOX device to the iCOMOX Monitor GUI software.

## API Message Codes
The iCOMOX always acknowledges any OUT messages from the iCOMOX Monitor GUI software with a respective IN message. Message codes include:

* Hello (to verify connectivity and basic information)
* Reset
* GetConfiguration
* SetConfiguration
* Read/Write/VerifyEEPROM
* Report (for reading sensor data)

## API Functions
The following files include functions for sending and receiving the above message codes.

* iCOMOX_messages.py: contains wrappers around struct.pack() & struct.unpack()
   * See functions OUT_MSG_xxx() (e.g. OUT_MSG_Hello()). These convert parameters for the OUT messages into a bytearray type.
   * See functions IN_MSG_xxx() (e.g. IN_MSG_GetConfiguration()). These take the bytearray of the incoming message and splits it into the fields it is made of.
* messages_utils.py:
   * on_get_in_message_size(). Reads the bytearray accumulated thus far by the GUI and returns how many bytes are needed to be read in order to complete the message (it returns -1 if it detects invalid message, and 0 if it detects a complete message that can processed now).

# Communication Interfaces
## USB Interface
All the iCOMOX products have a USB interface which is implemented as UART over USB.

## SMIP Interface
The iCOMOX-SMIP has a wireless interface to mesh network created by Shiratech’s SMIP dongle. This dongle is connected to the host via a USB interface. The dongle implements HDLC packets over UART over USB. Each iCOMOX-SMIP wireless interface has a unique MAC address, which allows it to have a unique identity in the mesh network. It is used to allow the iCOMOX-SMIP to transfer packets to/from dongle and/or other iCOMOX-SMIP devices. The firmware supports communication only between an iCOMOX-SMIP to the host (via the dongle, and maybe also other iCOMOX-SMIP devices which serve as routing nodes in the mesh).

## TCP/IP Interface
The iCOMOX-NB-IoT and the iCOMOX-PoE support TCP/IP communications. The iCOMOX device behaves as the client and the iCOMOX Monitor GUI software behaves as the server. This means that the iCOMOX device initiates the connection procedure to the iCOMOX Monitor GUI software. If the link is disconnected, the iCOMOX will try to initiate the connection procedure again and again – until a link is reestablished.