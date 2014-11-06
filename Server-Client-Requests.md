Auf dieser Seite gibt es eine Liste aller Requests, die ein Client an den Server senden kann. Anders gesagt: Eine Beschreibung der API des Servers. 

Der Server antwortet immer mit dem HTTP-Code 200 OK und einem JSON payload, wenn kein Fehler aufgetreten ist. Im Falle eines Fehlers wird ein HTTP-Code != 200 zurück gegeben und meist eine kurze Beschreibung des Fehlers im Text-Format.

## `/canteen`
Informationen zu Mensen
### `/canteen/nearest`
Status: Implemented, offline.

Die Mensen, die der übergebenen Position am nächsten sind. Dabei werden maximal X Ergebnisse zurückgeliefert, wobei X derzeit vom Server bestimmt wird. Die Position wird per HTTP-Query-string über die Variablen "lat" und "lng" übergeben, also z.B. `canteen/nearest?lat=52.284364&lng=8.022781`