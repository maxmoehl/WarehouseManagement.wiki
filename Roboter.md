Funktion
--------
Die Roboterklasse repräsentiert einen physischen Roboter im Warenlager, der Waren zwischen verschiedenen Punkten hin und her transportieren kann. Um Waren zu transportieren und umzuladen hat der Roboter ein Inventar ([inventoryMaterialType](https://maxmoehl.github.io/warehousemanagment/navigation/Robot.html#inventoryMaterialType) und [inventoryAmount](https://maxmoehl.github.io/warehousemanagment/navigation/Robot.html#inventoryAmount)) und eine Methode [load](https://maxmoehl.github.io/warehousemanagment/navigation/Robot.html#load--) um Waren, wenn er an einem Lager oder einer Verladebay ist, ein beziehungsweise auszuladen.

Ein Roboter ist immer einer [DeliveryNode](https://maxmoehl.github.io/warehousemanagment/navigation/DeliveryNode.html) zugeordnet die beim erzeugen übergeben wird und an der er initialisiert wird. Bei allen Aktionen versucht er immer die Anforderungen der Heimat-Node zu erfüllen.

Ein kompletter Arbeitsdurchlauf ist in der [work](https://maxmoehl.github.io/warehousemanagment/navigation/Robot.html#work--)-Methode definiert. Hier ein Überblick wie diese Methode arbeitet:

![Work](https://github.com/maxmoehl/WarehouseManagment/blob/master/Pictures/Robot%20Decision%20Tree.png)
_(Alle Fotos sind unter [Pictures](https://github.com/maxmoehl/WarehouseManagment/blob/master/Pictures) in voller Auflösung zu finden)_

Diese Methode wird, solange der Roboter arbeitet, in einer while-Schleife immer wieder aufgerufen. Die while-Schleife wird nur dann unterbrochen wenn der Roboter abeschaltet werden soll (nach aufrufen der [shutdown](https://maxmoehl.github.io/warehousemanagment/navigation/Robot.html#shutdown--)-Methode) und das Inventar leer ist.

Die [work](https://maxmoehl.github.io/warehousemanagment/navigation/Robot.html#work--)-Methode verwendet zum Navigieren die [navigateTo](https://maxmoehl.github.io/warehousemanagment/navigation/Robot.html#navigateTo-warehousemanagment.navigation.Node-)-Methode. Diese Methode verwendet den Dijkstra Algorithmus, um den kürzesten Weg von der [currentNode](https://maxmoehl.github.io/warehousemanagment/navigation/Robot.html#currentNode) zur gegebenen Node zu berechnen und dann als [graph](https://maxmoehl.github.io/warehousemanagment/navigation/Robot.html#graph) zu setzen, der dann beim nächsten Schritt abgelaufen wird. Um Waren ein beziehungsweise auszuladen wird die [load](https://maxmoehl.github.io/warehousemanagment/navigation/Robot.html#load--)-Methode verwendet, die in Abhängigkeit davon ob Waren im Inventar sind oder nicht, versucht ein- oder auszuladen.