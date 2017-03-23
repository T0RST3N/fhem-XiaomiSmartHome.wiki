# Benötigte PERL Module
Folgende Perl Module müssen installiert sein:
* JSON
* MULTICAST
* CBC (for AES encryption)
* Crypt::Cipher::AES (for AES encryption)

`root@fhemdev:~# apt-get install libio-socket-multicast-perl`

`root@fhemdev:~# apt-get install libjson-perl`

`root@fhemdev:~# apt-get install libcrypt-cbc-perl`

`root@fhemdev:~# cpan Crypt::Cipher::AES`

# DEFINE
`define <DEINNAMEWIEDUWILLST> XiaomiSmartHome <IP_DES_MI_GATEWAYS>`

# Developermode des Gateways einschalten!
Ohne den Developermode ist keine Kommunikation mit dem XiaomiSmartHome Gateway möglich.
Hier ist beschrieben wie man den Developermode einschaltet.
https://louiszl.gitbooks.io/lumi-gateway-local-api/content/device_discover.html

# devStateIcon
motion: `motion:motion_detector@red off:motion_detector@green`

magnet: `open:fts_door_open@red close:fts_door@green`

# motionOffTimer
You can set a motion Off Timer Attribut on the motion sensor device. You can set 1, 5 or 10 seconds after
the motion sensors will automatically set to off.
Background: The motionsensors does not send off immediately.
The Motionsensor send a no_motion after 60, 120, 180, 300, 600, 1800 seconds no motion is detected. 


# Password for WRITE (Change GW LED Color, ...)
* Start Xioami APP
![](https://github.com/T0RST3N/fhem-XiaomiSmartHome/blob/master/images/1.png)
![About](https://github.com/T0RST3N/fhem-XiaomiSmartHome/blob/master/images/2.png)
Click About

![gateway information](https://github.com/T0RST3N/fhem-XiaomiSmartHome/blob/master/images/3.png)
Click Gateyway information

![Pushbutton](https://github.com/T0RST3N/fhem-XiaomiSmartHome/blob/master/images/4.png)
Click on the left Pushbutton

![Password](https://github.com/T0RST3N/fhem-XiaomiSmartHome/blob/master/images/5.png)

Set the password on the GatewayDevice in FHEM
![FHEM Set password](https://github.com/T0RST3N/fhem-XiaomiSmartHome/blob/master/images/6.PNG)
