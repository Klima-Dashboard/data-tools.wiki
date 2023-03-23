
<img width="940" alt="Bildschirm­foto 2023-03-23 um 11 01 03" src="https://user-images.githubusercontent.com/117283253/227174018-fc18f503-2d14-4c5f-8034-afd18f42a979.png">

1- Hier kann man mit Klick auf den kleinen Knopf den Prozess manuell starten. Die Flow wird jede Minute automatisch durchgeführt. Dieses Intervall ist auch in diesem Node zu anpassen. 

![Bildschirm­foto 2023-03-23 um 11 51 09 2](https://user-images.githubusercontent.com/117283253/227188056-9769b05e-30d6-448c-aed4-21cd96bc4cd8.png)


Außerdem sind in diesem Node alle Boxen definiert. Um eine neue Box-Id hinzuzufügen:

- auf diesem Node doppelklicken,

- In die neue Fenster  auf “...” Feld klicken,

- Im nächsten Fenster kann man neue Box Informationen hinzufügen.

![Bildschirm­foto 2023-03-23 um 11 22 16](https://user-images.githubusercontent.com/117283253/227175042-64c6049f-5ea5-43bf-a6f7-85b810fa6cfa.png)

![Bildschirm­foto 2023-03-23 um 11 23 45](https://user-images.githubusercontent.com/117283253/227175073-6d3ae12e-ea40-4ea1-809b-84ce44c41d32.png)




2- Dieser Node trennt Box Informationen und schickt einzelne Box-IDs zum nächsten Schritt .

3- Anhand von Box id von zweiten Schritt werden Informationen von API nachgefragt. 

4- Die in Schritt 3 abgerufenen Daten werden hier geändert, damit sie für die Speicherung in der Datenbank kompatibel sind.

5- Die Daten werden an die Datenbank gesendet und im Bucket "OpenSenseMap" gespeichert.

***

github issue: [data-tool #2](https://github.com/orgs/Klima-Dashboard/projects/1?pane=issue&itemId=13517566)

grafana: [Dashboard](https://grafana.bad-belzig.klima-daten.de/dashboards/f/WOeQg05Vz/opensensemap)