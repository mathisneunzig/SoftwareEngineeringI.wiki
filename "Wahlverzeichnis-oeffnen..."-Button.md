# Verwendete Bibliotheken
javax.swing.JButton

javax.swing.JFileChooser
# Funktion
Der "Wahlverzeichnis oeffnen" Button bietet die Möglichkeit im UI ein Popup zu öffnen, um die Datei mit den Wahlergebnissen auszuwählen. Hierbei ist der JFileChooser so konfiguriert, dass er das aktuelle Verzeichnis öffnet und nur die Möglichkeit bietet, Ordner auszuwählen. Beim bestätigen wird der Dateipfad des ausgewählten Ordners an den CSVReader übergeben, welcher seine AllResultList updatet. Darauf hin wird im EventListener des "Wahlverzeichnis oeffnen" Button (Im Controller) das Model geupdated und die View angestoßen, sich die neuen Informationen zu Laden.
# Verwendete Methoden
Public Class LoadDataListener mit der überschriebenen Methode ActionPerformed (implementiert im Controller). Der Button selbst ist in der View konfiguriert.
Die Methode ActionPerformed öffnet das Popup und kümmert sich um die weitergabe des Dateipfades an den CSV Reader, das Updaten des Models und der View.
