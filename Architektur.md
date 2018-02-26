Im Folgenden wird die Architektur von *Pigeon Defender* visualisiert und erläutert.

[[https://github.com/jdepoix/pigeon-defender/blob/master/wiki/images/architecture.png|alt=Architektur]]

In der Abbildung sind jeweils ein Sensor (**S**), Aktor (**A**) und Circuit Breaker (**C**) abgebildet. Diese sind mit verschiedenen Topics eines MQTT Brokers verbunden.

Wird jetzt beispielsweise der Sensor durch eine Taube ausgelöst, published dieser auf das Topic `/sensors/<certificate-id>`. Ein Publish auf dieses Topic löst eine [[Lambda Funktion|AWS#aws-lambda]] aus. Diese prüft dann in der [[Datenbank|AWS#aws-dynamodb]] zu welcher Gruppe der Sensor gehört, der die Nachricht gesendet hat. Wenn diese Gruppe aktiv ist und sich Aktoren in der Gruppe befinden, wird ein jeweils ein publish auf das topic `actors/<certificate-id>` der Aktoren ausgeführt. Diese Aktoren subscriben wiederum auf diese Topics und werden so über die Anwesenheit einer Taube informiert.

Wenn jedoch der Circuit Breaker betätigt wird, führt er ein publish auf das Topic `/circuit-breakers/<certificate-id>` aus. Diese Nachricht löst eine andere Lambda Funktion aus, welche in der Datenbank die Gruppe deaktiviert. Somit lösen darauf folgenden Sensor Nachrichten nichtmehr die Aktoren aus und der Balkon kann ungehindert genutzt werden. 