### UDP-Port: 6624
**Der Sonoff kann gesteuert werden, in dem nachfolgend aufgeführte Zeichenfolgen bspw. via socat an ihn gesendet werden:**

| Befehl | Zeichenfolge |
|----------|:-------------:|
Relais 1 ausschalten | `10`
Relais 1 einschalten | `11`
Relais 1 toggle | `12`
Relais 2 ausschalten | `20`
Relais 2 einschalten | `21`
Relais 2 toggle | `22`
Gerät neustarten | `reboot`
Gerät neustarten<br>und in den Konfigurationsmodus versetzen | `bootConfigMode`

Beispielaufrufe in der Linux-Shell mit socat:

Relais 1 einschalten:
`echo "11" | socat - udp-sendto:<ip>:6624`

Relais 2 ausschalten:
`echo "20" | socat - udp-sendto:<ip>:6624`
