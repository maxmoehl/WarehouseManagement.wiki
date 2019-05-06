Auf dieser Seite wird definiert wo die Grenzen der Anwendung liegen und über welche Kanäle/an welchen Stellen die Anwendung nach draußen kommunizieren würde.

### Roboter
load() und move() Methode würden über das Netzwerk direkt an die physischen Roboter kommuniziert.

### StorageNode
load() und unload() Methoden würden ein Update auf der Datenbank ausführen um dort den Bestand zu aktualisieren.

### Controller
Wenn Shipments am Warenhaus ankommen beziehungsweise abfahren ein Update auf der Datenbank ausführen um die Zeiten festzuhalten (eventuell auftretende verzögerungen usw).

### DataConnection
Die Warenlieferungen und die Materialtypen die aktuell in Listen gespeichert werden würden auf einer Datenbank liegen und die Klasse DataConnection würde den Datenbanktreiber bereitstellen.