Um den Sonoff Dual oder HVIO mit dem WLAN sowie dem Smarthome-System zu verbinden, muss man den Konfigurationsmodus starten.

**Tipp:**
Es empfiehlt sich, zunächst die Vorbereitungen am Smarthome-System vorzunehmen (HomeMatic oder Loxone), um alle Konfigurationsparameter im Gerät festlegen zu können.

Beim Anlegen der Spannung blinkt die blaue (nur Sonoff Dual, **nicht** beim R2!) / grüne (HVIO) LED ca. 4 Sekunden lang schnell.

Wird während dieser Zeit 
- beim Sonoff Dual der weiße Taster 
- beim HVIO der Taster 2

gedrückt, wechselt die LED zu einem dauerhaften Leuchten.

**Sonoff Dual R2:**
Weißen Gehäusetaster beim Anlegen der Spannung gedrückt halte. Die blaue LED leuchtet dauerhaft.

Der Konfigurationsmodus ist jetzt aktiv.

Am PC/Notebook sucht man nun nach neuen WLAN-Netzen. Es taucht ein neues WLAN namens `DualSwitch-xx:xx:xx:xx:xx:xx` auf, mit dem man sich verbindet.

Nach kurzer Zeit öffnet sich automatisch die Seite des Konfigurationsportals (geschieht dies nicht nach ca. 10...15 Sekunden, so ist im Browser die Seite http://192.168.4.1 manuell aufzurufen).

<img src="https://github.com/jp112sdl/SonoffDualHVIOHMLOX/blob/master/Images/wm_start.png" width="300">

Nach einem Klick auf "DualSwitch konfigurieren" öffnet sich die Konfigurationsseite.

Auf der Konfigurationsseite sind folgende Angaben zu machen (je nach Modell und Smarthome-System):
  - **SSID** (kann auch oben angeklickt werden)
  - **WLAN**-Sicherheitsschlüssel
  - **Modell** `Sonoff Dual` oder `HVIO`
  - **IP der CCU2** (HomeMatic) oder des **MiniServers** (Loxone)
  - **Gerätename** (muss **identisch** sein mit dem **Namen des CUxD-Geräts** in HomeMatic) 
  - **Backend** eingesetztes Smarthome-System
  - **Loxone:**
    - **UDP-Port**
