he iCOMOX PoE product can also connect with the iCOMOX Monitor GUI software running on a PC via an Ethernet connection. This is achieved by establishing an Ethernet or PoE network and selecting a different communications method in the GUI. All features of the iCOMOX and GUI will operate similarly however the update rate may differ.

<img src="https://github.com/vinaypreeth/sample/blob/main/iCOMOX%20PoE-dataflow.png" width="85%">
<p align="center"><b>Figure: iCOMOX PoE Dataflow</b></p>

See the [ User Manual](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables) for instructions for configuring the connection and further details. Refer to the section "Connecting the iCOMOX PoE to a TCP Server Using TCP Over Ethernet."

### Firewall Troubleshooting

Sometimes it is necessary to make adjustments to the settings of any firewalls you have in place. If the connection must pass through a router or other corporate firewalls, you may need to adjust these. It is also possible that the settings for the Windows firewall on your PC must also be configured. A full discussion of firewall settings is outside the scope of this document and you should refer to IT personnel for more details. Here are some simple steps to first check.

* Determine which network profile you are using
   * Connect to the network of the selected Ethernet adapter. (Connecting the iCOMOX first will help you identify which adapter is active.)
   * Open the available Network icon in the Notification area.
   * Select the network, then connect to it. After connecting, select it then click Properties.
   * Note whether Public, Private, or Domain is the active profile.
* Access Windows Defender settings by typing "Windows Defender Firewall"at the start menu.
* On the left side, click on "Allow an app or feature through Windows Defender Firewall"
* Scroll through the list of allowed apps and features and find iCOMOX Monitor
* See figure below-showing check marks by Domain and Private for iCOMOX Monitor. It may be necessary to check the box for the Public profile if that is the one that is active.

<img src="https://github.com/vinaypreeth/sample/blob/main/firewall.jpg" width="95%">
<p align="center"><b>Figure: Windows Defender Firewall allowed apps</b></p>

### Additional Troubleshooting
* Turn off the iCOMOX-PoE
* Check if you can reach with ping from your computer to the IP address set in EEPROM for the iCOMOX device. If so there may be another device with the same IP address.
* Turn iCOMOX-PoE back on
* Reread the EEPROM parameters and check if the parameters match what you expect.
* Check in your router that the static IP address you provided to the iCOMOX is not within the router’s DHCP pool. If it is the case, then configure the iCOMOX with a static IP address that is outside of this pool, or enable the DHCP option. Rewrite the EEPROM.
* Check the firewall of your PC and of your router, and ensure that it does not block incoming TCP connections on port 1210. You can verify that TCP packets do not arrive with wireshark. In the capture filter please enter “TCP AND PORT 1210”, to filter out all the non relevant packets of the selected interface.
* If the connection succeeds, the indicator int the GUI turns green. But if it turns yellow, then this at least confirms that the selected port is available. If it does not turn yellow, then try a different port.
