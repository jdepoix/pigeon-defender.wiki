Die Backend Services von *Pigeon Defender* werden ausschließlich von [AWS](https://aws.amazon.com/de/what-is-aws/) gehostet und verwenden dazu folgende AWS Dienste.

### AWS IoT
[AWS IoT](https://aws.amazon.com/de/iot-core/) ist ein Dienst, zur Verwaltung einer großen Anzahl an Geräte in einem *Internet of Things* System.

*Pigeon Defender* nutzt AWS IoT um die Sensoren, Aktoren und Circuit Breaker als *Things* bei AWS zu registrieren. So bekommen die Geräte ein eindeutiges Zertifikat zugewiesen, womit sich die Geräte für die Kommunikation mit AWS Diensten identifizieren und authentifizieren können.

Darüber hinaus bietet AWS IoT einen [MQTT Broker](https://docs.aws.amazon.com/iot/latest/developerguide/iot-message-broker.html), den *Pigeon Defender* für die in [[Architektur|Architektur]] beschriebene MQTT Kommunikation verwendet. Auch hierbei werden die von AWS IoT ausgestellten Zertifikate von den Geräten verwendet, um die Kommunikation zu verschlüsseln und sich bei AWS IoT zu authentifizieren. Durch diese eindeutige Identifizierung aller Geräte, können in AWS IoT gerätespezifische MQTT Routing Regeln angelegt werden. So kann sichergestellt werden, dass Geräte nur auf die für sie vorgesehenen Topics publishen/subscriben können.

### AWS Cognito
Damit User die Möglichkeit haben sich über die [[Web App|Web App]] zu registrieren und ihre Geräte zu verwalten, wird der Authentifizierungsdienst [AWS Cognito](https://aws.amazon.com/de/cognito/) verwendet. Da dieser Dienst sehr gut in die anderen AWS Dienste integriert ist, wird die nutzerbasierte Authentifizierung sehr stark vereinfacht. Ebenfalls können somit kritische Sicherheitsthemen zu AWS ausgelagert werden, was die Komplexität des Codes minimiert. 

### AWS DynammoDB
Zur Verwaltung der Geräte und Gruppen verwendet *Pigeon Defender* die [NoSQL Datenbank DynammoDB](https://aws.amazon.com/de/dynamodb/).

Dazu werden die Daten in die Tabellen **Devices** und **Groups** unterteilt. Diese Tabellen sind wie folgt strukturiert.

**Groups**
```js
{
  "id": String,
  // Representiert ob die Gruppe aktiv ist, oder durch einen Circuit Breaker deaktiviert wurde.
  "active": Boolean,
  "name": String,
  // Referenz auf den User.
  "userId": String,
  "description": String
}
```

**Devices**
```js
{
  "id": String,
  // Referenz auf die Gruppe.
  "groupId": String,
  // Referenz auf den User.
  "userId": String,
  // Der Gerätetyp. Entweder "SENSOR", "ACTOR", oder "CIRCUIT_BREAKER".
  "type": String,
  // Die Geschwindigkeit mit der sich der Aktor bewegen soll. Ein Integer Wert zwischen 0 und 100.
  "speed": Integer
}
```

### AWS Lambda
Um die verwendeten AWS Dienste zusammenzuführen wie in [[Architektur|Architektur]] beschrieben, wird der FaaS Dienst [AWS Lambda](https://aws.amazon.com/de/lambda/features/) verwendet.

Dazu wird eine Lambda Funktion ausgeführt, wenn eine MQTT Nachricht auf das Topic `/sensors/*` gepublished wird. Diese greift auf die DynammoDB Tabellen *Devices* und *Groups* zu und published daraufhin wieder auf die Topics `/actors/<actor-id>` der entsprechenden Aktoren, falls notwendig.

Den zugehörigen Lambda Code finden Sie im [Modul `messaging`](https://github.com/jdepoix/pigeon-defender/tree/master/messaging).

### Serverless Framework
Zum Deployment der AWS Services nutzt *Pigeon Defender* das [Serverless Framework](https://serverless.com/). Dieses ermöglicht es alle Konfigurationen der AWS Dienste über eine Konfigurationsdatei zu Verwalten und automatisiert zu deployen.

Die Serverless Konfiguration von *Pigeon Defender* finden Sie [hier](https://github.com/jdepoix/pigeon-defender/blob/master/messaging/serverless.yml). Um Änderungen am Lambda Code oder der Serverless Konfiguration zu deployen, führen sie `serverless deploy` aus. Selbstverständlich muss dafür die [Serverless CLI lokal installiert](https://serverless.com/framework/docs/providers/aws/guide/installation/) sein.