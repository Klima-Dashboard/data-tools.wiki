## A- Daten Vorbereiten
A-1- Wie in Screenshot angezeigt, sollen erst die Dateien von [https://apw.brandenburg.de/](https://apw.brandenburg.de/) heruntergeladen werden.

![218809114-8281ad82-b423-4507-9076-9b837be5ca37](https://user-images.githubusercontent.com/117283253/227222101-2cb92d54-2a88-4fd5-99c7-c5e23a4b96f8.png)



A-2. Nach dekomprimieren, sollen die Dateien so angepasst  werden dass in eingebaute NodeRED flow zu lesen sein.
Dafür sollen die Ordner nur die ID (z.B. 37413750) heißen und zwei Dateien mit Namen “messreihen.csv” und “Metadaten.csv” enthalten.
Alle diese dateien sollen in Wordpress unter “/uploads/Grundwasser-Messungen/gok” hochgeladen werden.

![Bildschirm­foto 2023-03-23 um 14 44 04](https://user-images.githubusercontent.com/117283253/227223234-1d020ea7-745d-48a8-9edb-aaec403a4362.png)

***
## B- NodeRed Flow
![Bildschirm­foto 2023-03-23 um 14 49 06](https://user-images.githubusercontent.com/117283253/227242262-c1776710-586b-43f8-b22e-9e11eb339646.png)


B-1- Hier kann man mit Klick auf den kleinen Knopf den Prozess manuell starten. 
Außerdem sind in diesem Node alle Station-IDs  definiert. Um eine neue Station-ID hinzuzufügen:
- auf diesem Node doppelklicken,

- In die neue Fenster  auf “...” Feld klicken,

![Bildschirm­foto 2023-03-23 um 15 15 15](https://user-images.githubusercontent.com/117283253/227236088-d58c16de-868e-46b5-9b85-74fef4379bbe.png)

- Im nächsten Fenster soll man ID (Ordner-Name von A-2 z.B. 37413750 ) und Station-Geodaten in json hinzufügen.

![Bildschirm­foto 2023-03-23 um 15 11 20](https://user-images.githubusercontent.com/117283253/227236180-183e738b-60b9-459f-a772-4641f816da61.png)

B-2- Dieser Node trennt Station-IDs und schickt einzelne Station-IDs zum nächsten Schritt.

B-3- Um zu verhindern Adressen im lauf der Flow übergeschrieben werden, speichern wir diese Information in eine neue JavaScript Variable (msg.temp)

B-5- Anhand von msg.temp wird in diesem Node Adresse zu Metadaten eingebaut und gelesen. 

B-6,B-7- Die Metadaten werden hier von CSV format zu eine JS Array umgewandelt und in eine Variable gespeichert(8)

B-8- Anhand von msg.temp wird in diesem Node Adresse zu Messreihen eingebaut und gelesen. 

B-9- Die Mesreihen werden hier von CSV format zu eine JS Array umgewandelt

B-10- Die in Schritt 9 gelesene Daten werden hier geändert, damit sie für die Speicherung in der Datenbank kompatibel sind.

B-11- Die Daten werden an die Datenbank gesendet und im Bucket "apw" gespeichert.



