Ist auf der physischen Maschinene der Internetzugang nur über einen Proxy möglich, so müssen einige Anpassungen in der VM und bei Virtual-Box vorgenommen werden, um auch von der VM ins Internet zu gelangen.

# Proxy auf Host-System heruasfinden:

## Windows:
Ort: Systemsteuerung > Internetoptionen ("Eigenschaften von Internet") > Verbindungen > LAN-Einstellungen > Proxyserver > Erweitert

Aufgabe: Hier die ADRESSE und den PORT auslesen

# Proxy in Virtual-Box Einstellungen hinterlegen:
Ort: Datei > Einstellungen > Proxy

Aufgabe: Hier die ausgelesene ADRESSE und PORT eintragen

# Proxy in Virtueller Maschine eintragen

## Ubuntu:
Ort: Einstellungen > Netzwerk > Netzwerk Proxy 

Aufgabe: Hier die ausgelesene ADRESSE und PORT eintragen