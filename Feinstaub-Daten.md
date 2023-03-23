![Bildschirm­foto 2023-03-23 um 11 42 31](https://user-images.githubusercontent.com/117283253/227179393-79d836b2-61b3-48c2-b536-fb7f632fc89f.png)

1- Hier kann man mit Klick auf den kleinen Knopf den Prozess manuell starten. 
Die Flow wird jede Minute automatisch durchgeführt. Dieses Intervall ist auch in diesem Node zu anpassen.
![Bildschirm­foto 2023-03-23 um 11 51 09 2](https://user-images.githubusercontent.com/117283253/227181730-5f6aec38-43e1-407b-b947-da1c0ec01721.png)

Außerdem sind in diesem Node alle Sensoren definiert. Um eine neue Sensor hinzuzufügen:
- auf diesem Node doppelklicken,

- In die neue Fenster  auf “...” Feld klicken,

![Bildschirm­foto 2023-03-23 um 11 51 09](https://user-images.githubusercontent.com/117283253/227181791-20a84e8d-c517-43f4-8de3-642db86f3ddd.png)

- Im nächsten Fenster kann man eine neue Sensor-ID hinzufügen.
![Bildschirm­foto 2023-03-23 um 11 52 42](https://user-images.githubusercontent.com/117283253/227181818-fdd4bc01-39ef-4230-bbac-a2e1ad02342c.png)

2- Dieser Node trennt Sensor Informationen und schickt einzelne Sensor-IDs zum nächsten Schritt .

3- Anhand von Sensor-ID von zweiten Schritt werden Informationen von API nachgefragt. 

4- Die in Schritt 3 abgerufenen Daten werden hier geändert, damit sie für die Speicherung in der Datenbank kompatibel sind.

5- Die Daten werden an die Datenbank gesendet und im Bucket "Feinstaub" gespeichert.
