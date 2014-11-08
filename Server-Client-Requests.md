Auf dieser Seite gibt es eine Liste aller Requests, die ein Client an den Server senden kann. Anders gesagt: Eine Beschreibung der API des Servers. 

Der Server antwortet immer mit dem HTTP-Code 200 OK und einem JSON payload, wenn kein Fehler aufgetreten ist. Im Falle eines Fehlers wird ein HTTP-Code != 200 zurück gegeben und meist eine kurze Beschreibung des Fehlers im Text-Format.

# Unterschiedliche API Versionen
Für breaking changes in der API brauchen wir ein Versionen System. Dazu ist der erste Teil des Request-Pfades immer '/v*/' wobei * für eine Nummer steht. Derzeit haben wir natürlich nur eine API, daher bestehen alle Requests aus: `${server}/v1/${API-Path}`
 
Der API-Path ist im weiteren beschrieben:

## `/canteen`
Informationen zu Mensen
### `/canteen/nearest`
Status: Implemented, online.

Die Mensen, die der übergebenen Position am nächsten sind. Dabei werden maximal X Ergebnisse zurückgeliefert, wobei X derzeit vom Server bestimmt wird. Die Position wird per HTTP-Query-string über die Variablen "lat" und "lng" übergeben, also z.B. `canteen/nearest?lat=52.284364&lng=8.022781`

### `/canteen/id/:id`
Status: Implemented, offline

Liefert genau eine Mensa mit der ID `id`. Optional kann auch die Distanz zur aktuellen Position auf dem Server berechnet werden (nicht auf dem Client berechnen!). Dazu müssen einfach nur die Werte für lat und lng wie bei `/nearest` übergeben werden. Beispiel Request: `/canteen/id/3?lat=52.152&lng=7.1337`. Wenn lat und lng nicht (oder falsch) übergeben werden, ist `"distance"=-1`. 