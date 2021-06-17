# Verwendete Bibliotheken:

java.io.BufferedReader

java.io.File

java.io.FileNotFoundException

java.io.FileReader

java.io.IOException

java.util.ArrayList

de.wwi2020seb.softwareengineering.gruppe7.datamodels.ResultList

de.wwi2020seb.softwareengineering.gruppe7.datamodels.ResultMap

# Funktion:
Der CSVReader hat die Aufgabe einen Ordner mit CSV Dateien auszulesen. Diese CSV Dateien enthalten die jeweiligen Ergebnisse der Wahlen in einem Bezirk. Die CSV Dateien sind nach dem Namen eines Bezirks zu benennen (Bsp.: Niederfeld.csv). 
Der CSVReader liest all diese Informationen aus un strukturiert sie in unseren Datentypen ResultList und ResultMap. 
Ausgegeben werden die ResultList's in form einer ArrayList.

# Methoden:
Der CSV Reader enthält drei grundlegende Funktionen. Einmal einen (privaten) Konstruktor ohne übergabeparameter, welcher ein Objekt der Klasse erzeugt. Dazu wurde ein Singleton implementiert, um sicher zu stellen, dass nur eine Instanz des Readers existiert. 
Die Methode readData liest den ausgewählten Ordner mit den darin liegenden CSV Dateien aus und strukturiert sie in einer ArrayList, welche erstmal private als Attribut gespeichert wird. Die Methode benötigt dazu jedoch den Dateipfad, welcher als String mitgegeben wird.
Dadurch lässt sich jedoch die Methode Dynamisch verwenden, um beliebige Ordner mit CSV Dateien auszulesen.
Die Methode getData gibt dieses private Attribut (Die ArrayList der Ergebnisse) zurück.

# Bedingungen:
Damit der CSVReader richtig funktioniert muss folgendes sicher gestellt werden:
- Die Berechtigung zum lesen der Dateien muss vorhanden sein
- Die CSV Dateien sollten in einem Ordner liegen
- Die CSV Dateien müssen folgendes Format haben:

Bezirksname.csv:

Name1;Votes

Name2;Votes

...


# Rückgabewert der getData() veranschlaulicht:
![](https://github.com/DrBackmischung/SoftwareEngineeringI/blob/feature/Marcel/Unbenannt.PNG)