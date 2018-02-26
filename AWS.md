Die Backend Services von *Pigeon Defender* werden ausschließlich von [AWS](https://aws.amazon.com/de/what-is-aws/) gehostet und verwenden dazu folgende AWS Dienste.

### AWS IoT
[AWS IoT](https://aws.amazon.com/de/iot-core/) ist ein Dienst, zur Verwaltung einer großen Anzahl an Geräte in einem *Internet of Things* System.

*Pigeon Defender* nutzt AWS IoT um die Sensoren, Aktoren und Circuit Breaker als *Things* bei AWS zu registrieren. So bekommen die Geräte ein eindeutiges Zertifikat zugewiesen, womit sich die Geräte für die Kommunikation mit AWS Diensten identifizieren und authentifizieren können.

Darüber hinaus bietet AWS IoT einen [MQTT Broker](https://docs.aws.amazon.com/iot/latest/developerguide/iot-message-broker.html), den *Pigeon Defender* für die in [[Architektur|Architektur]] beschriebene MQTT Kommunikation verwendet. Auch hierbei werden die von AWS IoT ausgestellten Zertifikate von den Geräten verwendet, um die Kommunikation zu verschlüsseln und sich bei AWS IoT zu authentifizieren. Durch diese eindeutige Identifizierung aller Geräte, können in AWS IoT gerätespezifische MQTT Routing Regeln angelegt werden. So kann sichergestellt werden, dass Geräte nur auf die für sie vorgesehenen Topics publishen/subscriben.

### AWS DynammoDB

### AWS Lambda

### Serverless Framework
Zum Deployment der AWS Services nutzt *Pigeon Defender* das [Serverless Framework](https://serverless.com/). Dieses ermöglicht es alle Konfigurationen der AWS Dienste über eine Konfigurationsdatei zu Verwalten und automatisiert zu deployen.

Die Serverless Konfiguration von *Pigeon Defender* finden Sie [hier](https://github.com/jdepoix/pigeon-defender/blob/master/messaging/serverless.yml).