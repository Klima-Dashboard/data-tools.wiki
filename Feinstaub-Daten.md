![Bildschirm­foto 2023-03-23 um 11 42 31](https://user-images.githubusercontent.com/117283253/227179393-79d836b2-61b3-48c2-b536-fb7f632fc89f.png)

1- Hier kann man mit Klick auf den kleinen Knopf den Prozess manuell starten. 
Die Flow wird jede Minute automatisch durchgeführt. Dieses Intervall ist auch in diesem Node zu anpassen.

Außerdem sind in diesem Node alle Sensoren definiert. Um eine neue Sensor hinzuzufügen:
- auf diesem Node doppelklicken,

- In die neue Fenster  auf “...” Feld klicken,

- Im nächsten Fenster kann man eine neue Sensor-ID hinzufügen.

2- Dieser Node trennt Sensor Informationen und schickt einzelne Sensor-IDs zum nächsten Schritt .

3- Anhand von Sensor-ID von zweiten Schritt werden Informationen von API nachgefragt. 

4- Die in Schritt 3 abgerufenen Daten werden hier geändert, damit sie für die Speicherung in der Datenbank kompatibel sind.

5- Die Daten werden an die Datenbank gesendet und im Bucket "Feinstaub" gespeichert.
