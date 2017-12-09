Um den Sonoff Dual oder HVIO mit dem WLAN sowie dem Smarthome-System zu verbinden, muss man den Konfigurationsmodus starten.

**Tipp:**
Es empfiehlt sich, zunächst die Vorbereitungen am Smarthome-System vorzunehmen (HomeMatic oder Loxone), um alle Konfigurationsparameter im Gerät festlegen zu können.

Beim Anlegen der Spannung blink die blaue (Sonoff) / grüne (HVIO) LED ca. 4 Sekunden lang schnell.

Wird während dieser Zeit der weiße Taster gedrückt, wechselt die LED zu einem dauerhaften Leuchten.

Der Konfigurationsmodus ist jetzt aktiv.

Am PC/Notebook sucht man nun nach neuen WLAN-Netzen. Es taucht ein neues WLAN namens `DualSwitch-xx:xx:xx:xx:xx:xx` auf, mit dem man sich verbindet.

Nach kurzer Zeit öffnet sich automatisch die Seite des Konfigurationsportals (geschieht dies nicht nach ca. 10...15 Sekunden, so ist im Browser die Seite http://192.168.4.1 manuell aufzurufen).

<img src="https://github.com/jp112sdl/SonoffDualHVIOHMLOX/blob/master/Images/wm_start.png" width="300">

Nach einem Klick auf "DualSwitch konfigurieren" öffnet sich die Konfigurationsseite.

Auf der Konfigurationsseite sind folgende Angaben zu machen (je nach Modell und Smarthome-System):
  - **SSID** (kann auch oben angeklickt werden)
  - **WLAN**-Sicherheitsschlüssel
  - **IP der CCU2** (HomeMatic) oder des **MiniServers** (Loxone)
  - **Sonoff Gerätename** (muss **identisch** sein mit dem **Namen des CUxD-Geräts** in HomeMatic) 
  - **Backend** eingesetztes Smarthome-System
  - **Loxone:**
    - **UDP-Port**


<br><br>_Links HomeMatic, rechts Loxone:_

<img src="https://github.com/jp112sdl/SonoffDualShutterHMLOX/blob/master/Images/wm_hm.png" width="300"><img src="https://github.com/jp112sdl/SonoffDualShutterHMLOX/blob/master/Images/wm_lox.png" width="300">