Der Aktor besteht aus einem Wemos D1 Mini ESP8266 Microcontroller und einem Motor, um Tauben auf dem zu verscheuchen. Da der Aktor ständig mit dem MQTT-Broker verbunden sein muss, um auf Aktivierungs-Nachrichten zu warten, wird der Aktor nicht mit einem Akku betrieben. Stattdessen ist liefert ein 12V-Netzteil die Stromversorgung. Dadurch wird auch die Ansteuerung eines 12V Gleichstrommotors ermöglicht, der durch die Drehbewegung Lärm und Bewegung erzeugt und so die Tauben verschrecken kann.

Beim Einschalten verbindet sich der Microcontroller mit dem WLAN-Netzwerk und dem MQTT Broker und subscribed auf `actors/<certificate-id>` gepublished, wobei `<certificate-id>` der Fingerprint des Zertifikats des Aktors entspricht.



<img src="https://github.com/jdepoix/pigeon-defender/blob/master/wiki/images/actor_circuit.svg" alt="Aktor Schaltplan" width="600">

### Verwendete Bauteile
* Wemos D1 Mini (ESP8266)
* 1000µF Kondensator
* 1kΩ Widerstand
* AMS1117 Spannungswandler
* IRF3708 N-Kanal MOSFET
* 12V Netzteil
* 12V Gleichstrommotor