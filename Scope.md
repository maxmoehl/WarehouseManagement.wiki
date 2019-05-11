Auf dieser Seite wird definiert wo die Grenzen der Anwendung liegen und über welche Kanäle/an welchen Stellen die Anwendung nach draußen kommunizieren würde.

### [Roboter](https://github.com/maxmoehl/WarehouseManagment/wiki/Roboter)
Sämtlicher Code der Roboterklasse könnte entweder zentral auf einem Server ausgeführt werden oder lokal auf den einzelnen Robotern. Den Code auf die Roboter auszulagern hätte den Vorteil das man keine Latenzzeiten hat und das ein zentraler Server weniger belastet würde. Wenn der Code auf einem zentralen Server ausgeführt würde, würden die load() und move() Methoden über das Netzwerk an die physischen Roboter kommuniziert.

In jedem Fall stehen die Roboter in direkter Kommunikation mit dem Server um Informationen über ihre genaue Position, die aktuelle Ladung und die Route zu teilen.

### [StorageNode](https://github.com/maxmoehl/WarehouseManagment/wiki/Nodes)
Da die Roboter alle Daten mit dem Server kommunizieren muss nicht extra eine Erfassung der Lagerbestände erfolgen. Als zusätzliche Sicherheit könnte man die Einzelnen Lagereinheiten mit Sensoren ausstatten um zu kontrollieren ob Waren auch wirklich an der Stelle sind an der sie sein sollen. In diesem Fall müssten die Sensoren dann auch mit dem Server kommunizieren und der Server würde Datenmisstände dem User zur manuellen Kontrolle melden.

### [Controller](https://github.com/maxmoehl/WarehouseManagment/wiki/Controller) & [DeliveryNode](https://github.com/maxmoehl/WarehouseManagment/wiki/Nodes)
Der Controller übernimmt lediglich Funktionen die zur Simulation benötigt werden und würde in einer realen Anwendung nicht benötigt werden. Die Uhrzeit würde durch die tatsächliche Zeit ersetzt und Sensoren an den Andockstellen (DeliveryNodes) würden dem System neuen Wareneingang melden.

### [DataConnection](https://github.com/maxmoehl/WarehouseManagment/wiki/DataConnection)
Die DataConnection simuliert die verbindung zur Datenbank und würde in einer realen Anwendung durch einen Datenbanktreiber ersetzt werden. Die DataConnection dokumentiert dann alle Warenbewegung auf einer angeschlossenen Datenbank.