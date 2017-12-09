**Voraussetzungen:** 
  - installiertes CUxD-Addon auf der CCU
  - ein weiteres CUxD Gerät, das wie folgt erstellt wird:
    - Typ = (28) System
    - Funktion = Exec
    - Control = Schalter
    - Name = beliebig, z.B. Dualschalter    
  - es wird anschließend in der WebUI ein Gerät namens "Dualschalter" mit 16 Kanälen erzeugt. 
 
![cuxddev](https://github.com/jp112sdl/SonoffDualHVIOHMLOX/blob/master/Images/CCU_CUxD_anlegen.png)    
  
### Wichtig: Damit die Rückmeldung (Gerät -> HomeMatic) korrekt funktioniert, müssen nun 2 Kanäle des CUxD-Schalters umbenannt werden.<br>Die Namen müssen lauten: Gerätename:1 und Gerätename:2


Beispiel: Wurde in der Gerätekonfiguration der Name des Sonoff Dual / HVIO mit **Dual1** bezeichnet, so müssen die beiden CUxD Schalterkanäle **Dual1:1** und **Dual1:2** lauten.

![cuxddevname](https://github.com/jp112sdl/SonoffDualHVIOHMLOX/blob/master/Images/Geraetekanalbenennung.png)  

**Einrichtung der Steuerung**

  Wechseln zu "Einstellungen" -> "Geräte" und in die Einstellung des<br>
1. Gerätekanals gehen:<br>
  Unter "SWITCH|CMD_SHORT" wird der Ausschaltbefehl eingetragen:<br>
  `/usr/local/addons/cuxd/curl -s http://{ip}/10`<br>
  In "SWITCH|CMD_LONG" wird der Einschaltbefehl eingetragen:<br>
  `/usr/local/addons/cuxd/curl -s http://{ip}/11`

2. Gerätekanals gehen:<br>
  Unter "SWITCH|CMD_SHORT" wird der Ausschaltbefehl eingetragen:<br>
  `/usr/local/addons/cuxd/curl -s http://{ip}/20`<br>
  In "SWITCH|CMD_LONG" wird der Einschaltbefehl eingetragen:<br>
  `/usr/local/addons/cuxd/curl -s http://{ip}/21`
  

 
  Abschließend mit OK speichern und jetzt kann das Gerät über die Homematic Oberfläche geschaltet werden.
  