
<img width="940" alt="Bildschirm­foto 2023-03-23 um 11 01 03" src="https://user-images.githubusercontent.com/117283253/227174018-fc18f503-2d14-4c5f-8034-afd18f42a979.png">
1- Hier kann man mit Klick auf den kleinen Knopf den Prozess manuell starten. Außerdem sind in diesem Node alle Boxen definiert. Um eine neue Box-Id hinzuzufügen:
- auf diesem Node doppelklicken,
- In die neue Fenster  auf “...” Feld klicken,
- Im nächsten Fenster kann man neue Box Informationen hinzufügen.
![Bildschirm­foto 2023-03-23 um 11 22 16](https://user-images.githubusercontent.com/117283253/227174454-06d2bb80-7228-4c41-90ac-4ee19763da4e.png)
![Bildschirm­foto 2023-03-23 um 11 23 45](https://user-images.githubusercontent.com/117283253/227174791-0b584408-cfb6-4432-84e1-bdd8bdca0d8c.png)



2- Dieser Node trennt Box Informationen und schickt einzelne Box-IDs zum nächsten Schritt .
3- Anhand von Box id von zweiten Schritt werden Informationen von API nachgefragt. 
4- Die in Schritt 3 abgerufenen Daten werden hier geändert, damit sie für die Speicherung in der Datenbank kompatibel sind.
5- Die Daten werden an die Datenbank gesendet und im Bucket "OpenSenseMap" gespeichert.
