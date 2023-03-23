
![Bildschirm­foto 2023-03-23 um 13 04 07](https://user-images.githubusercontent.com/117283253/227198778-5a4b701f-6a2f-4d9a-996d-6b60aaf8dfb7.png)

1- Hier kann man mit Klick auf den kleinen Knopf den Prozess manuell starten. 
Die Flow wird jeden Tag automatisch durchgeführt. Dieses Intervall ist auch in diesem Node zu anpassen.

Außerdem sind in diesem Node alle Adressen von Zip-Dateien definiert. Um eine neue Sensor hinzuzufügen:

- auf diesem Node doppelklicken,
- In die neue Fenster  auf “...” Feld klicken,
- Im nächsten Fenster kann man eine neue Adresse hinzufügen.

2- Dieser Node trennt Adressen und schickt einzelne Adressen zum nächsten Schritt.

3- Um zu verhindern Adressen im lauf der Flow übergeschrieben werden, speichern wir diese Information in eine neue JavaScript Variable 

5- Anhand der Adresse des dritten Schritt Zip-Datei im Flow abgeholt. 

6- Hier wird die Zip-Datei dekomprimiert. 

7- Mit Javascript Hilfe, wird in diesem Node nach einer Datei gesucht, deren Name mit 'produkt_' anfängt.

8- Die CSV-Datei wird hier gelesen und zu eine Array umgewandelt.

9- Die in Schritt 8 gelesene Daten werden hier geändert, damit sie für die Speicherung in der Datenbank kompatibel sind.

10- Die Daten werden an die Datenbank gesendet und im Bucket "DWD" gespeichert.


***

[DWD-Wetterbericht](https://github.com/Klima-Dashboard/data-tools/issues/1)