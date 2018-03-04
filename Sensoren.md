Der Sensor besteht aus einem Wemos D1 Mini ESP8266 Microcontroller und einem PIR Bewegungssensor, um Tauben auf dem Balkon erkennen zu können. Da der Sensor an einer beliebigen Stelle auf dem Balkon platziert werden soll, wird er mithilfe eines Wemos Battery Shields und einem LiPo Akku mit Strom versorgt.

Damit der Akku des Sensor möglichst lange hält wird die Stromversorgung des Wemos D1 Mini über das Signal des PIR Bewegungssensors eingeschaltet. Dazu ist der Sensor direkt mit dem Battery Shield verbunden und nur wenn der PIR Sensor eine Bewegung registriert wird über einen N-Kanal MOSFET der Wemos D1 Mini eingeschaltet.

Beim Einschalten sendet der Microcontroller eine MQTT Nachricht an den Broker, um ein Sensor-Event zu signalisieren. Dazu wird zuerst versucht eine Verbindung mit dem WLAN-Netzwerk und dem MQTT Broker aufzubauen. Dann wird eine Nachricht auf das Topic `sensors/<certificate-id>` gepublished, wobei `<certificate-id>` der Fingerprint des Zertifikats des Sensors entspricht.

Nachdem die Nachricht verschickt wurde, geht der Microcontroller in den Deep Sleep Modus, um keinen Strom zu verbrauchen. Wenn der PIR Sensor kein Signal mehr liefert öffnet der MOSFET den Stromkreis wieder und die Stromversorgung zum Microcontroller wird unterbrochen.

### Verwendete Bauteile
* Wemos D1 Mini (ESP8266)
* IRF3708 N-Kanal MOSFET
* 1000µF Kondensator
* 100Ω Widerstand
* 10kΩ Widerstand
* LED
* PIR Bewegungssensor
* Wemos Battery Shield
* 3.7V LiPo Akku

### Schaltplan
<img src="https://github.com/jdepoix/pigeon-defender/blob/master/wiki/images/sensor_circuit.svg" alt="Sensor Schaltplan" width="600">

Im Schaltplan sind alle verwendeten Bauteile abgebildet. Das Wemos Battery Shield versorgt den PIR Sensor und den Wemos D1 Mini mit Strom. Ein 1000µF Kondensator zwischen GND und VCC sorgt für eine stabilere Stromversorgung.

Der Signal-Ausgang des Sensors ist über einen strombegrenzenden 100Ω Widerstand mit dem Gate des IRF3709 N-Kanal MOSFET verbunden und steuert so den GND des Wemos D1 Mini. Der MOSFET wird über einen Pull-Down Widerstand auf GND gezogen, wenn kein Signal vom Sensor kommt.

Zusätzlich ist hinter dem Pull-Down-Widerstand eine LED eingebaut, damit zu sehen ist, wann der Sensor ein High Signal gibt.

### Implementierung
Der Code für den ESP8266 ist in Arduino implementiert und ist [hier](https://github.com/jdepoix/pigeon-defender/tree/master/arduino/sensor) zu finden. Zum Kompilieren ist zusätzlich die [PubSubClient MQTT Library](https://github.com/knolleary/pubsubclient) erforderlich.

Damit der Microcontroller Verbindung zu einem WLAN-Access-Point aufbauen kann, müssen in der [sensor.ino](https://github.com/jdepoix/pigeon-defender/blob/master/arduino/sensor/sensor.ino) Datei die Platzhalter `{SSID}`, `{PASSWORD}` und `{MQTT SERVER}` durch die entsprechenden Zugangsdaten ersetzt werden. Außerdem muss der korrekte Zertifikat-Fingerprint `{CERTIFICATE FINGERPRINT}` für das Topic eingetragen werden.

Da die Verbindung zum MQTT Broker TLS 1.2 verschlüsselt ist, müssen die korrekten Zertifikate auf das SPIFFS-Dateisystem des ESP8266 abgelegt werden. Dazu müssen im `data` Verzeichnis das Root-Certificate `ca.crt`, das Device-Zertifikat `cert.crt` und der Private-Key `priv.key` mit den von AWS ausgestellten Zertifikaten ersetzt werden und auf das Dateisystem hochgeladen werden. Dazu kann das [Arduino esp8266fs Plugin](https://github.com/esp8266/arduino-esp8266fs-plugin) verwendet werden.