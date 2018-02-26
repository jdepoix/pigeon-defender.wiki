*Pigeon Defender* ist ein Internet of Things Projekt, welches sich zum Ziel gesetzt hat, der Verschmutzung von Balkonen durch Tauben Einhalt zu gebieten.

Wenn ein Nutzer ein *Pigeon Defender* System auf seinem Balkon platziert, erkennt dieses die Anwesenheit von Tauben und verjagt diese. Um das größtmögliche Maß an Flexibilität zu bieten, wurde die Lösung nicht in Form eines einzelnen Gerätes implementiert, sondern als Kombination mehrerer Geräte. So kann die Anzahl der einzelnen Gerätetypen dynamisch skaliert und der Größe des Balkons angepasst werden.

Folgende Komponenten werden dabei für ein *Pigeon Defender* System benötigt.

### Sensoren
Ein Sensor ist ein Gerät welches auf einem Balkon platziert werden kann und in der Lage ist die Präsenz von Tauben wahrzunehmen. Wenn ein Sensor eine Taube entdeckt, kann er dies an andere Geräte kommunizieren.

Auf einem Balkon können beliebig viele Sensoren platziert werden, um eine optimale Abdeckung des Balkons gewährleisten zu können.

### Aktoren
Die Aufgabe der Aktoren besteht darin, die Tauben zu verjagen. Dafür warten sie auf Nachrichten von Sensoren. Durch die Nachricht eines Sensors wissen die Aktoren, dass eine Taube anwesend ist und versuchen diese zu vertreiben.

Zum Verjagen der Tauben macht der Aktor sich zum Nutzen, dass sich Tauben am effektivsten durch eine Kombination von Lärm und Bewegung verschrecken lassen. Dabei darf der verursachte Lärmpegel allerdings nicht zu hoch sein, um eine Störung der Nachbarschaft zu vermeiden.

Wie auch bei den Sensoren, können mehrere Aktoren auf einem Balkon platziert werden, um Tauben noch effektiver verjagen zu können.

### Circuit Breaker
Da die Sensoren jedoch auch Bewegungen von Menschen wahrnehmen können, muss vermieden werden, dass die Aktoren auch benachrichtigt werden, wenn der Balkon vom Besitzer genutzt wird.

Dies ermöglichen die Circuit Breaker. Ein Circuit Breaker kann durch Betätigung des Nutzers die Aktoren auf einem Balkon deaktivieren. So kann der Nutzer den Balkon betreten ohne die Aktoren auszulösen. Wenn er den Balkon anschließend wieder verlässt, können die Aktoren durch erneutes Betätigen des Circuit Breakers wieder aktiviert werden.

### Gruppen
Um ermöglichen zu können, dass ein Nutzer auch mehrere Balkone mit *Pigeon Defender* Geräten ausstatten kann, gibt es die Möglichkeit Geräte zu Gruppen zusammenzufügen. So kann ein Nutzern alle seine Geräte nach dem Balkon gruppieren, auf dem sie sich befinden. Somit findet die Kommunikation zwischen den Geräten nur innerhalb der Gruppe statt. Dadurch wird verhindert, dass ein Sensor auf einem Balkon einen Aktor eines anderen Balkons auslöst.

Implementierungsdetails zu den [[Komponenten|Komponenten]] finden Sie auf den jeweiligen Seiten [[Sensoren|Sensoren]], [[Aktoren|Aktoren]], [[Circuit Breaker|Circuit Breaker]].