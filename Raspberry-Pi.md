# Connecting to Raspberry Pi (Rpi)

## Finding IP Address
To connect to Rpi via ssh, you need the IP address. You can run the following code in a terminal <br />
`sudo arp-scan -l`

and look for the name "TP-LINK TECHNOLOGIES CO.,LTD.".

You can filter the results by using this name with grep <br />
`sudo arp-scan -l | grep "TP-LINK TECHNOLOGIES CO.,LTD."`

however other devices may be using this TP-Link also. Hence we used the MAC address instead.<br />
`sudo arp-scan -l | grep "c0:4a:00:10:da:69" | awk '{print $1}'`

## Connecting to Rpi via SSH
Once the IP is found you can type in <br />
`ssh ubuntu@<YOUR-IP-ADDRESS>`

or <br />
`ssh ubuntu@$(sudo arp-scan -l | grep "c0:4a:00:10:da:69" | awk '{print $1}')`

