Der Aktor besteht aus einem Wemos D1 Mini ESP8266 Microcontroller und einem Motor, um Tauben auf dem zu verscheuchen. Da der Aktor ständig mit dem MQTT-Broker verbunden sein muss, um auf Aktivierungs-Nachrichten zu warten, wird der Aktor nicht mit einem Akku betrieben. Stattdessen ist liefert ein 12V-Netzteil die Stromversorgung. Dadurch wird auch die Ansteuerung eines 12V Gleichstrommotors ermöglicht, der durch die Drehbewegung Lärm und Bewegung erzeugt und so die Tauben verschrecken kann.

Beim Einschalten verbindet sich der Microcontroller mit dem WLAN-Netzwerk und dem MQTT Broker und subscribed auf das Topic `actors/<certificate-id>`, wobei `<certificate-id>` der Fingerprint des Zertifikats des Aktors entspricht.

Wenn der Aktor eine Nachricht empfängt, die auf das Topic `actors/<certificate-id>` gepusht wurde, schaltet der Microcontroller den Motor an. Dazu muss die Nachricht dem Format `{speed:<0-100>, duration:<milliseconds>}` entsprechen. 'speed' ist dabei die Motorgeschwindigkeit zwischen 0% und 100% und `duration` die Zeit in Millisekunden, die der Motor laufen soll.

### Verwendete Bauteile
* Wemos D1 Mini (ESP8266)
* 1000µF Kondensator
* 1kΩ Widerstand
* AMS1117 Spannungswandler
* IRF3708 N-Kanal MOSFET
* 12V Netzteil
* 12V Gleichstrommotor

### Schaltplan
<img src="https://github.com/jdepoix/pigeon-defender/blob/master/wiki/images/actor_circuit.svg" alt="Aktor Schaltplan" width="600">

Alle verwendeten Bauteile im obigen Schaltplan abgebildet. Der Wemos D1 mini Mikrocontroller wird über den AMS1117 Spannungswandler mit Strom versorgt, der die 12V Spannung des Netzteils auf 3.3V herunterregelt.

Der Motorsteuerungs-Pin des Mikrocontrollers ist über einen strombegrenzenden 1kΩ Widerstand mit dem Gate des IRF3709 N-Kanal MOSFET verbunden und steuert so den GND des Gleichstrommotors. Der MOSFET wird über einen Pull-Down Widerstand auf GND gezogen, wenn kein Signal vom Mikrocontrollers kommt. Durch eine Pulsweitenmodulation des Motorsteuerungs-Pins kann die Geschwindigkeit des Motors bestimmt werden.

### Implementierung
Der Arduino-Code für den ESP8266 ist [hier](https://github.com/jdepoix/pigeon-defender/tree/master/arduino/actor) zu finden. Zum Kompilieren ist zusätzlich die PubSubClient MQTT Library erforderlich.

Damit der Microcontroller Verbindung zu einem WLAN-Access-Point aufbauen kann, müssen in der [actor.ino](https://github.com/jdepoix/pigeon-defender/blob/master/arduino/actor/actor.ino) Datei die Platzhalter `{SSID}`, `{PASSWORD}` und `{MQTT SERVER}` durch die entsprechenden Zugangsdaten ersetzt werden. Außerdem muss der korrekte Zertifikat-Fingerprint `{CERTIFICATE FINGERPRINT}` für das Topic eingetragen werden.

Da die Verbindung zum MQTT Broker TLS 1.2 verschlüsselt ist, müssen die korrekten Zertifikate auf das SPIFFS-Dateisystem des ESP8266 abgelegt werden. Dazu müssen im `data` Verzeichnis das Root-Certificate `ca.crt`, das Device-Zertifikat `cert.crt` und der Private-Key `priv.key` mit den von AWS ausgestellten Zertifikaten ersetzt werden und auf das Dateisystem hochgeladen werden. Dazu kann das [Arduino esp8266fs Plugin](https://github.com/esp8266/arduino-esp8266fs-plugin) verwendet werden.