### Probleme
Da die grafischen Elemente in den selben Klassen sind wie der Code der die Logik umsetzt, wird viel innerhalb einer Klasse gemacht ohne nach außen kommunizieren zu müssen. Das hat zur Folge das der Code von außen nicht zugreifbar ist. Dadurch ist auch der Zugriff von einem test-Package schwierig da die Struktur des Programms so aufgebaut ist das keine Kontrollwerte sichtbar sind.


### Lösung
Klare Trennung von Logik und Grafik.

Um die Logik ausgiebig testen zu können hätte man die Logik vom grafisch Teil trennen müssen. Dadurch hätte man in der Logik klare Schnittstellen einbauen müssen und dann von außen auch besser gewisse Werte testen können um den reibungslosen Ablauf des Programms zu testen.

Ein umstrukturieren des Programms ist zeitlich allerdings nicht mehr möglich. Um doch einen Teil testen zu können wurde an einigen Stellen die Sichtbarkeit angepasst.