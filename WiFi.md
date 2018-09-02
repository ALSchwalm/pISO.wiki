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

8. You can now access the services [documented below](https://github.com/ALSchwalm/pISO/wiki/WiFi#services) at the given IP address.

## Creating a new wireless network

The pISO is also able to create its own wireless network. Follow the steps below to configure this feature. Be default, the pISO will create a network named 'piso' with a default password of 'password'. If you do not want to change these defaults, you can skip to step 5 below.

1. Remove your SD card from the Raspberry Pi and plug it in to your computer
2. Open the 'piso.config' file on the SD card.
3. Edit the 'wifi.ap' section to contain the SSID (network name) and password you would like to use. For example, you might use something like:
```
[wifi.ap]
ssid="new-wifi-name"
password="somenetworkpassword"
```
4. Plug the SD card back in to your Raspberry Pi and power it on.
5. Select 'WiFi' from the main menu

![](https://raw.githubusercontent.com/ALSchwalm/pISO/master/assets/wifi-1.jpg)

6. Select 'Activate AP' to start the wireless access point

![](https://raw.githubusercontent.com/ALSchwalm/pISO/master/assets/wifi-4.jpg)

7. You should now see the network you configured as available on you devices and be able to connect with the password you selected.
8. Once you have connected from a device, you can access the services [documented below](https://github.com/ALSchwalm/pISO/wiki/WiFi#services). The pISO's IP address will be '10.55.55.1' in this configuration.

## User Configuration

Most of the network services provided by pISO require credentials to access. By default, the username required will be 'piso' and the password will be 'password'. These can be changed as follows:

1. Remove your SD card from the Raspberry Pi and plug it in to your computer
2. Open the 'piso.config' file on the SD card.
3. Edit the 'user' section so that it contains the username and password you want. For example, you might change it to:
```
[[user]]
name="adam"
password="mystrongpassword"
```
4. Plug the SD card back in to your Raspberry Pi and power it on. You can now access you network services with your configured username and password.

## Services

pISO provides a few network services. To access these, you will need to know you username and password (default username is 'piso' and password is 'password'. See 'User Configuration' above), and the IP address of the pISO. Currently, pISO will start the following servers:

1. An FTP server
2. A SMB (windows file server)

These services allow the user to add/remove files to the pISO without unplugging it from a host device. Note however, that a given virtual drive cannot be in use in two places at once (as this would cause corruption). So you must 'unplug' the virtual drive (by selecting it from the main screen) before it is visible in the FTP or SMB servers.