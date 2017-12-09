### Flashen

Zum Einspielen der Firmware auf das Gerät, ist ein FTDI-Adapter erforderlich.
Diesen gibt es bspw. bei [Amazon](https://www.amazon.de/FT232RL-FTDI-USB-auf-TTL-Serienadapter-Arduino/dp/B00HSXDGOE)

**Nochmals der Hinweis: Während der Arbeiten am geöffneten Gerät darf keine Netzspannung anliegen!**

Wer den Code nicht selbst kompilieren möchte/kann, hat die Möglichkeit, die neueste Binärdatei bei den 
  - [Releases](https://github.com/jp112sdl/SonoffDualHVIOHMLOX/releases) herunterzuladen und mit dem 
  - [ESP Loader](https://github.com/jp112sdl/SonoffHMLOX/raw/master/tools/ESPLoader.exe) direkt auf den Sonoff zu laden. 

**Vorbereitungen:**
  - FTDI-Adapter noch **nicht** mit dem PC verbinden
  - Sonoff/HVIO mit dem FTDI-Adapter verbinden (siehe [hier](FTDI))
  - Gerät in den Flash-Modus versetzen
    - Sonoff:
      - `GPIO 0`-Taster gedrückt halten, bzw. `GPIO 0 / GND`-Brücke herstellen
      - FTDI-Adapter mit dem USB-Port des PC verbinden
      - Taster loslassen, bzw. `GPIO 0 / GND`-Brücke trennen
    - HVIO:
      - "Flash"-Pads auf der Platine miteinander verbinden
      -  FTDI-Adapter mit dem USB-Port des PC verbinden
      - "Flash"-Pads _können_ wieder getrennt werden
  - COM-Port des FTDI-Adapter im Windows-Gerätemanager notieren (oder merken :))

Nun den ESP Loader starten und den entsprechenden COM-Port sowie die Firmwaredatei auswählen.

![Flasher1](https://github.com/jp112sdl/SonoffDualShutterHMLOX/blob/master/Images/ESP_Flasher1.png)

Mit einen Klick auf den Button "Flash" wird der Flash-Vorgang gestartet.

![Flasher2](https://github.com/jp112sdl/SonoffDualShutterHMLOX/blob/master/Images/ESP_Flasher2.png)

Der Flash-Vorgang war erfolgreich, wenn die blaue (Sonoff) oder grüne (HVIO) LED anfängt, schnell zu blinken.

Jetzt kann der Sonoff vom FTDI-Adapter getrennt werden, sofern man nicht sofort die [Erstkonfiguration](https://github.com/jp112sdl/SonoffDualHVIOHMLOX/wiki/Konfiguration) durchführen möchte.