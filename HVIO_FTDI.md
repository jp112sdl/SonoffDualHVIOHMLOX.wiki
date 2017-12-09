# Verbindung des Sonoff Dual mit dem FTDI-Adapter:
**Achtung: Der Jumper des FTDI muss auf 3.3V stecken!**

| Pin HVIO | Pin FTDI |
|---|---|
| GND | GND |
| 3V3 | VCC |
| RX | TX |
| TX | RX |

![ftdi_connect](https://github.com/jp112sdl/SonoffDualHVIOHMLOX/blob/master/Images/wiring_ftdi_hvio.jpg)

### Um den ESP des HVIO in den Flash Modus zu versetzen, müssen die beiden Pads mit der Bezeichnung "Flash" auf der Platine miteinander verbunden werden. Erst dann die Spannung anlegen!

_Die abgebildete Tischdecke ich nicht zwingend erforderlich._