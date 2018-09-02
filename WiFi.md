If pISO is attached to a Raspberry Pi Zero W, then it can make use of the wireless capabilities to provide a few services. Setting up these services are documented on this page.

## Connecting to an existing network

To connect the pISO to an existing wireless network, you must configure the credentials that should be used. To do this, follow the steps below:

1. Remove your SD card from the Raspberry Pi and plug it in to your computer
2. Open the 'piso.config' file on the SD card.
3. Add a 'wifi.client' section to the config describing the SSID to connect to and the password to use. For example, you might add (for a network named 'home-ap'):
```
[[wifi.client]]
ssid="home-ap"
password="somenetworkpassword"
```
4. Plug the SD card back in to your Raspberry Pi and power it on.
5. Select 'WiFi' from the main menu

![](https://raw.githubusercontent.com/ALSchwalm/pISO/master/assets/wifi-1.jpg)

6. You will see a list of the networks you have configured. Select the one you want to connect to.

![](https://raw.githubusercontent.com/ALSchwalm/pISO/master/assets/wifi-2.jpg)

7. Once the connection is complete, the screen will show the IP address you have been given on the network.

![](https://raw.githubusercontent.com/ALSchwalm/pISO/master/assets/wifi-3.jpg)

8. You can now access the services [documented below](link) at the given IP address.