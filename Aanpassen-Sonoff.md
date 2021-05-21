
Flash Tasmota op Sonoff Basic.

Gebaseerd op:

https://tasmota.github.io/docs/Flash-Sonoff-using-Raspberry-Pi/
https://github.com/pindanet/Raspberry#flash-tasmota-on-sonoff-basic

Start Raspberry Pi 3

## Deel 1


sudo apt install python-pip
sudo pip install esptool
sudo systemctl stop serial-getty@ttyS0.service
sudo systemctl disable serial-getty@ttyS0.service
sudo cp /boot/cmdline.txt /boot/cmdline.bak

sudo nano /boot/cmdline.txt
Remove "console=serial0,115200"

sudo nano /boot/config.txt
Add enable_uart=1
Add dtoverlay=pi3-miniuart-bt
Add dtoverlay=pi3-disable-bt

Shutdown and Power off Raspberry Pi 3


## Deel 2


Open Sonoff Basic en soldeer de connecties op de voorbehouden plaats.

￼


Zie voor meer uitleg :
 
https://www.sigmdel.ca/michel/ha/sonoff/flashing_sonoff_en.html 

with PSU Of 

https://tasmota.github.io/docs/Getting-Started/




 ￼


Start de Raspberry Pi 3

wget http://ota.tasmota.com/tasmota/release/tasmota.bin

Start Sonoff while holding the button ( 3.3V ) for 10 seconds to start in flashing mode
esptool.py --port /dev/ttyAMA0 read_flash 0x00000 0x100000 Sonoff_backup_01.bin

Restart Sonoff while holding the button  ( 3.3V ) for 10 seconds to start in flashing mode
esptool.py --port /dev/ttyAMA0 erase_flash

Start Sonoff while holding the button  ( 3.3V ) for 10 seconds to start in flashing mode
esptool.py --port /dev/ttyAMA0 write_flash -fm dout 0x0 tasmota.bin

Shutdown and Power off Raspberry Pi 3

Power off Sonoff

Connect Sonoff to 220 V AC

Zoek voor tasmota_XXXXXX-XXXX Wifi Acces Point 
( klik op WiFi symbool of kijk bij WiFi op je smartphone )

Connect your device to a power source and grab your smartphone
 (or tablet or laptop or any other web and Wi-Fi capable device).

Search for a Wi-Fi AP named tasmota_XXXXXX-#### 
(where XXXXXX is a string derived from the device's MAC address and #### is a number)
 
and connect to it. 
In this example the Wi-Fi AP is named tasmota_3D5E26-7718.

Connect to tasmota_XXXXXX-XXXX
Surf to http://192.168.4.1

Configure Sonoff Wifi
Vul de naam van je netwerk in ( SSID ) en je paswoord.

￼

Save configuration, 
Sonoff will reboot and connect to your home AP

The tasmota_XXXXXX-#### network will no longer be present on your smartphone. 
Therefore your smartphone will automatically be disconnected and should connect back to its data network.

Nadat de Sonoff opnieuw is opgestart heeft hij via DHCP een IP Adres gekregen. 
Zoek dit IP Adres op en ga met een browser vervolgens naar het IP Adres toe om de Sonoff verder te configureren.

## Testen:
Schakel de sonoff uit en sluit 220V aan op de input, vervolgens sluit je op de output een toetsel ( bv lamp ) aan dat op 220V werkt.
Als je de sonoff terug onder spanning plaatst, kan je via toggle de lamp bedienen.



## Get latest version
curl -s https://api.github.com/repos/arendst/Tasmota/releases/latest | grep -oP '"tag_name": "\K(.*)(?=")' | cut -d$'v' -f 2

wget -qO- http://tasmota_8be4af-1199/cm?cmnd=Status%202 | python -c 'import sys, json; print(json.load(sys.stdin)["StatusFWR"]["Version"])' | cut -d$'(' -f 1



Voor verdere URL en mogelijke knelpunten voor het installeren van Tasmota op Sonoff 
zie bijlage : Software - 01 - 05 Flash Tasmota op Sonoff Basic




