
Here, some examples of full implementations using Pilauncher. Please feels free to contribute with more recipes.

## Wi-Fi Hostspot and NordVPN

This hostspot command enable by default a hostspot running over WiFi, and uses the ethernet cable to go out. Alternative you able to launch the VPN command, for instance using Nordvpn CLI, to enable it with this hostspot.

**Steps:**

### Hostspot creation:

```bash
nmcli con add type wifi ifname wlan0 con-name Hostspot autoconnect yes ssid Hostspot
nmcli con modify Hostspot 802-11-wireless.mode ap 802-11-wireless.band bg ipv4.method shared
nmcli con modify Hostspot wifi-sec.key-mgmt wpa-psk
nmcli con modify Hostspot wifi-sec.psk "veryveryhardpassword1234"
nmcli con up Hostspot
```

For more information about these steps, please follow the next [thread](https://gist.github.com/narate/d3f001c97e1c981a59f94cd76f041140)

### Norvpn installation:

Please see this [guide](https://support.nordvpn.com/hc/en-us/articles/20226600447633-How-to-log-in-to-NordVPN-on-Linux-devices-without-a-GUI).

After the nordvpn installation, if you want normal access to your RaspberryPi, you should need add somo ports, like this:

```bash
nordvpn whitelist add port 22
nordvpn whitelist add port 67
```

and, if you want enable the VPN for instance with your Hostspot network, you should add it too, like this:

```bash
nordvpn add subnet 10.42.0.0/24
```

### Pilauncher config:

You should have some lines like this in your apps.yml file:

```yml
---
HOSTSPOT:
  Info:
    l1: sudo nmcli c show Hostspot | grep STATE | awk '{print "stat:",$2}'
    l2: sudo nmcli c show Hostspot | grep 'wireless.ssid' | awk '{print "ssid:",$2}'
    l3: sudo nmcli c show eth0 | grep ADDRESS | awk '{print "eth0:",$2}'
    l4: sudo nmcli c show Hostspot | grep ADDRESS | awk '{print "wln0:",$2}'
  Hostspot Off:
    cmd: sudo nmcli con down Hostspot
  Hostspot On:
    cmd: sudo nmcli con up Hostspot
  Status:
    cmd: nmcli c show --active | grep wlan0 | awk '{if(/Hostspot/) print "ready on",$4}'
  Back:
    cmd: back

---
VPN:
  Info:
    l1: /home/pi/bin/vpnstatus
    l2: nordvpn status | grep City | awk '{if(/City:/) print "City:",$2}'
    l3: nordvpn status | grep IP | awk '{if(/IP:/) print "IP:",$2}'
    l4: nordvpn status | grep Transfer | awk '{if(/Transfer:/) print $2.$3,"/",$5.$6}'
  Colombia:
    cmd: nordvpn connect Colombia
  Alemania:
    cmd: nordvpn connect Germany
  Argentina:
    cmd: nordvpn connect Argentina 
  VPN Off:
    cmd: nordvpn disconnect
  Status:
    cmd: /home/pi/bin/vpnstatus
  Back:
    cmd: back

```
