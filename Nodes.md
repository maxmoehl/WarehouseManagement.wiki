## [Node](https://maxmoehl.github.io/warehousemanagement/navigation/Node.html)
Eine Node repräsentiert einen Wegpunkt auf der Karte. Roboter nutzen diese als universale Wegpunkte um sich über die Map zu bewegen. Jede Node hat verschiedene [neighbourNodes](https://maxmoehl.github.io/warehousemanagement/navigation/Node.html#neighbourNodes) zu denen man sich direkt bewegen kann
## [StorageNode](https://maxmoehl.github.io/warehousemanagement/navigation/StorageNode.html)
StorageNodes erben von Node und erweitern diese um ein Lager und alle wichtigen Funktionen die ein Lager bereitstellen muss.
## [DeliveryNode](https://maxmoehl.github.io/warehousemanagement/navigation/DeliveryNode.html)
DeliveryNodes erben von StorageNodes und sind in der Lage Lieferungen anzunehmen und diese ins Netzwerk abzugeben beziehungsweise Waren aus dem Netzwerk zu beziehen.