## Adding TP-LINK's HS100 to your HA Bridge
Connect from a browser to your HA Bridge.

Select the **Add/Edit** Button.

To handle the **On/Off items** we have two **Type**s we can pick from, `TCP Device` or `Execute Command/Script/Program`.

On the **Edit/Copy a device** page fill in the following minimum fields. (Note, not all fields are used, when running a script):
* **Name** - Type in the name you will speak to identify the device. eg. `living room`
* **Device Type** - Optional, I select `Switch`.
* **Map Type** (Legacy) - Optional, "You can select `TCP Device` or `Execute Command/Script/Program` if you like. Does not appear to serve any purpose at this time.
* **Target** - Optional, Enter the DNS name or IP address of your smart switch.
* **Map ID** - Not used.
#### For TCP Device method
* **On Items**
  * **Type** - Select `TCP Device`
  * **Target Item** - Copy/Paste this string to the input field: `tcp://target IP address:9999/0x0000002ad0f281f88bff9af7d5ef94b6c5a0d48bf99cf091e8b7c4b0d1a5c0e2d8a381f286e793f6d4eedfa2dfa2`
    * Replace `target IP address` with the IP address of your HS100 smart plug. 
    * Note, ${device.targetDevice} substitution does not work with the `TCP Device` **Type** selection.
  * **Manage** - Click the **Add** button
* **Off Items**
  * **Type** - Select `Execute Command/Script/Program`
  * **Target Item** - Copy/Paste this string to the input field: `tcp://target IP address:9999/0x0000002ad0f281f88bff9af7d5ef94b6c5a0d48bf99cf091e8b7c4b0d1a5c0e2d8a381f286e793f6d4eedea3dea3`
    * Replace `target IP address` with the IP address of your HS100 smart plug. 
  * **Manage** - Click the **Add** button.
#### For *bash* script method
* **On Items**
  * **Type** - Select `Execute Command/Script/Program`
  * **Target Item** - Type in `/opt/habridge/bin/hs100.sh ${device.targetDevice} 9999 on`
  * **Manage** - Click the **Add** button
* **Off Items**
  * **Type** - Select `Execute Command/Script/Program`
  * **Target Item** - Type in `/opt/habridge/bin/hs100.sh ${device.targetDevice} 9999 off`
  * **Manage** - Click the **Add** button.
> The script `hs100.sh` is from [George Georgovassilis'](https://blog.georgovassilis.com/2016/05/07/controlling-the-tp-link-hs100-wi-fi-smart-plug/) [linuxscripts project](https://github.com/ggeorgovassilis/linuxscripts) on github. Later you will need to save a copy of [hs100.sh](https://raw.githubusercontent.com/ggeorgovassilis/linuxscripts/master/tp-link-hs100-smartplug/hs100.sh) in the `/opt/habridge/bin/` directory on your HA Pi.

Now click on the **Add Bridge Device** button. (toward the top of the screen)

Next, near the top click on the **Bridge Devices** button. You should now see the device you just added. Toward the right are some action buttons. Click on **Test ON** and **Test OFF** to verify your configuration works.

Now you can say "Alexa, discover devices." If all goes well, she will report finding 1 device. You can then say: "Alexa, turn on the living room light." If everything is working, your light will come on.
