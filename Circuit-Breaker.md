Mit dem Circuit Breaker kann der Nutzer die Aktoren auf einem Balkon deaktivieren, um die Aktoren nicht auszulösen, wenn er den Balkon betritt. Wenn der Nutzer den Balkon wieder verlässt, kann er die Aktoren durch ein erneutes Betätigen des Circuit Breakers wieder "scharf stellen".

Um diese Funktionalität umzusetzen, besteht der Circuit Breaker aus einem Wemos LOLIN32 Lite (ESP32) Microcontroller, zwei Tastern und jeweils einer roten und einer grünen LED. Da der  Circuit Breaker beliebig in der Wohnung platziert werden soll, wird er über einen LiPo-Akku mit Strom versorgt.

Mit dem ersten Taster kann die dem Circuit Breaker zugeordnete Gruppe aktiviert und mit dem zweiten Taster deaktiviert werden. Wenn eine Gruppe deaktiviert ist, lösen die Aktoren dieser Gruppe nicht mehr aus. Mit den LEDs wird dem Nutzer der Zustand der Gruppe dargestellt. Wenn die Gruppe durch Drücken des ersten Tasters aktiviert wird, leuchtet die grüne LED kurz auf. Wenn die Gruppe mit dem zweiten Taster deaktiviert wird leuchtet die rote LED kurz auf.

Damit der Circuit Breaker möglichst wenig Strom verbraucht, wird die Deep Sleep Funktion des ESP32 genutzt. Nur wenn ein Taster gedrückt wird, wacht der Mikrocontroller auf, um die Nachricht zum Aktivieren oder Deaktivieren der Gruppe zu senden.
Danach wechselt der ESP wieder in den Deep Sleep.

Im Gegensatz zum ESP8266 kann der ESP32 über externe Pins aus dem Deep Sleep aufgeweckt werden. Außerdem lässt sich feststellen, welcher Pin den Wakeup ausgelöst hat. So kann im Code für den Circuit Breaker je nachdem welcher Taster gedrückt wird entweder eine Aktivierungs- oder eine Deaktivierungsnachricht verschickt werden.

Um eine Nachricht zu verschicken, wird zuerst versucht eine Verbindung mit dem WLAN-Netzwerk und dem MQTT Broker aufzubauen. Dann wird die Nachricht auf das Topic `circuit-breakers/<certificate-id>` gepublished, wobei `<certificate-id>` der Fingerprint des Zertifikats des Sensors entspricht. Zum Aktivieren einer Gruppe wird die JSON formatierte Nachricht `{"active":true}` auf das Topic gepublished. Zum Deaktivieren wird `{"active":false}` gepublished.

### Verwendete Bauteile
* Wemos LOLIN32 Lite (ESP32)
* 2x 2kΩ Widerstand
* 2x 10kΩ Widerstand
* IRF3708 N-Kanal MOSFET
* 2x Taster
* 2x LED (rot, grün)
* 3.7V LiPo Akku

### Schaltplan
<img src="https://github.com/jdepoix/pigeon-defender/blob/master/wiki/images/circuit-breaker_circuit.svg" alt="Circuit Breaker Schaltplan" width="300">

Im obigen Schaltplan sind alle Bauteile des Circuit Breakers abgebildet. Der LiPo Akku für die Stromversorgung ist an der integrierten Akku-Buchse des Wemos LOLIN32 Lite Mikrocontrollers angeschlossen. Die beiden Taster werden jeweils über einen 10kΩ Pull-Down-Widerstand auf GND gezogen. Die beiden LEDs werden über strombegrenzende 2kΩ Widerstände angesteuert.

### Implementierung
Der Arduino-Code für den ESP32 ist [hier](https://github.com/jdepoix/pigeon-defender/tree/master/arduino/circuitbreaker) zu finden. Zum Kompilieren ist zusätzlich die PubSubClient MQTT Library erforderlich.

Damit der Microcontroller Verbindung zu einem WLAN-Access-Point aufbauen kann, müssen in der [actor.ino](https://github.com/jdepoix/pigeon-defender/blob/master/arduino/actor/actor.ino) Datei die Platzhalter `{SSID}`, `{PASSWORD}` und `{MQTT SERVER}` durch die entsprechenden Zugangsdaten ersetzt werden. Außerdem muss der korrekte Zertifikat-Fingerprint `{CERTIFICATE FINGERPRINT}` für das Topic eingetragen werden.

Da die Verbindung zum MQTT Broker TLS 1.2 verschlüsselt ist, müssen die von AWS ausgestellten Zertifikaten im PEM Format in die [certificates.h](https://github.com/jdepoix/pigeon-defender/blob/master/arduino/circuitbreaker/certificates.h) Header-Datei eingefügt werden. Dabei ist `cert` das Device-Zertifikat, `private_key` der Private-Key und `root_CA` das Root-Certificate.