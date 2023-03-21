![Bildschirm­foto 2023-03-21 um 17 10 38](https://user-images.githubusercontent.com/117283253/226674266-8761a17a-7d79-4e6c-ac2d-ba31164f40f4.png)

1. Um den Flow zu starten: Klicken Sie auf das kleine blaue Quadrat.
2. In diesem Node wird eine Abfrage an den Server gesendet, um die Daten zu erhalten.
3. Die vom Server erhaltenen Daten werden in diesem Node in CSV umgewandelt.
4. Hier wird geprüft, ob es sich bei den Daten um Bio-Ethanol oder Bio-Diesel handelt.
5. Basierend auf 4 werden Datum und Messung eingestellt.
6. Die in Schritt 5 abgerufenen Daten werden hier geändert, damit sie für die Speicherung in der Datenbank kompatibel sind.
7. Die Daten werden an die Datenbank gesendet und im Bucket "Destatis" gespeichert.

Eine Beispiel Query für Influxdb:

`from(bucket: "Destatis")`

  `|> range(start: v.timeRangeStart, stop: v.timeRangeStop)`

  `|> filter(fn: (r) => r["_measurement"] == "biodiesel")`

  `|> filter(fn: (r) => r["_field"] == "TRS001" or r["_field"] == "TRS002" or r["_field"] == "TRS003")`

  `|> aggregateWindow(every: v.windowPeriod, fn: mean, createEmpty: false)`

  `|> yield(name: "mean")`

![Bildschirm­foto 2023-03-21 um 17 28 42](https://user-images.githubusercontent.com/117283253/226676236-8bb2f4af-f399-43b1-b120-3335d0eb26b3.png)

