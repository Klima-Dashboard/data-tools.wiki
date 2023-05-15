# DIESE SEITE IST WORK IN PROGRESS!!!

Zur Darstellung kommunaler Klimaschutz-Pläne, als Kontext für die im Klima-Dashboard erfassten Daten und zur Nachverfolgung von anvisierten Zielen und geplanten Maßnahmen werden wir eine neue Open-Source-Anwendung "Maßnahmen-Tracker" entwickeln. Nach derzeitigem Planungsstand werden wir die Anwendung vermutlich mit [Directus](https://github.com/directus) umsetzen.

Vorbilder für unseren Maßnahmen-Tracker sind u.a. diese Projekte:

- [kausal-watch](https://github.com/kausaltech/kausal-watch)
- [OZG-Dashboard](https://dashboard.ozg-umsetzung.de/)
- [Koalitionstracker](https://fragdenstaat.de/koalitionstracker/)
- [Sustainable Development Report](https://dashboards.sdgindex.org/profiles/germany)
- [Open SDG](https://github.com/open-sdg/open-sdg)
- [SDG-Portal](https://sdg-portal.de/de/sdg-indikatoren/bad-belzig-stadt?goals[0]=1&goals[1]=2&goals[2]=3&goals[3]=4&goals[4]=5&goals[5]=6&goals[6]=7&goals[7]=8&goals[8]=9&goals[9]=10&goals[10]=11&goals[11]=12&goals[12]=13&goals[13]=14&goals[14]=15&goals[15]=16&goals[16]=17&showAverage=1&longTermComparison=1)

Ergänzungen zu weiteren ähnlichen Angeboten wären sehr willkommen!


## Datenmodell

### Mandanten

Der Maßnahmen-Tracker soll als Onlinedienst für viele (Brandenburger) Kommunen nutzbar werden. Daher wird dieser "mandantenfähig" erstellt. Es soll zukünftig außerdem möglich werden, die Daten auf Landkreis- oder Bundesland-Ebene zusammenzufassen.

**Datenfelder**
* Name (der Gebietskörperschaft)
* untergeordnete Mandanten
* übergeordnete Mandanten
* Ansprechpartner:in
  * Institution/Abteilung
  * Name
  * Position
  * E-Mail
  * Telefon
* Settings
  * SDG nutzen?



### Pläne
Ein Plan umfasst eine Sammlung an Maßnahmen zur Erreichung größerer strategischer Ziele. In der Regel wird es pro Kommune nur einen Klimaschutz-Plan geben, es könnte in der Planungsphase aber beispielsweise auch verschiedenen Planvarianten geben. Es wäre auch denkbar, dass der Maßnahmen-Tracker zukünftig auch andere Pläne, wie z.B. ein INSEK (Integriertes Städtebauliches Entwicklungskonzept) darstellt

**Datenfelder**
* Titel
* Bilder
* Beschreibung
* Links 
* Status (In Planung, In Abstimmung, In Umsetzung, Abgeschlossen, ...)



### Handlungsfelder

Die Handlungsfelder erlauben eine thematische Bündelung/Zuordnung von Maßnahmen oder Zielen. Mögliche Handlungsfelder wären z.B. Energie, Mobilität, Abfall, Bildung, ...)

**Datenfelder**
* Titel 
* Beschreibung
* Bilder 
* Links



### Wirkungskategorien

Wirkungskategorien sind Kategorien, die verwendet werden, um die Auswirkungen einer bestimmten Aktion oder Initiative zu beschreiben und zu quantifizieren. Sie werden häufig in Umwelt- und Nachhaltigkeitsbereich verwendet, um die Auswirkungen von Projekten auf die Umwelt, die Gesellschaft und die Wirtschaft zu bewerten. Die Kategorien werden voraussichtlich fest vordefiniert, um eine übergreifende Auswertung der erfassten Maßnahmen zu ermöglichen. 

**Datenfelder**
* Titel 
* Beschreibung
* Icon 
* Links



### SDG

Die SDG steht für "Sustainable Development Goals" (Nachhaltige Entwicklungsziele). Sie sind eine Reihe von globalen Zielen, die von den Vereinten Nationen im Jahr 2015 verabschiedet wurden und die bis 2030 erreicht werden sollen.
Die SDGs sind eine Erweiterung der Millennium Development Goals (MDGs) und zielen darauf ab, Armut, Ungerechtigkeit und Unterdrückung zu beenden und eine nachhaltige Entwicklung auf globaler Ebene zu fördern.

Insgesamt gibt es 17 SDGs und 169 Unterziele, die in den Bereichen Wirtschaft, Gesellschaft, Umwelt und Frieden angesiedelt sind.

**Datenfelder**
* Titel 
* Beschreibung
* Icon 
* Links



### Indikatoren

für jeden Plan sind individuelle Indikatoren zu definieren, anhand derer die Wirksamkeit der einzelnen Maßnahmen und die Zielerreichung gemessen werden können. Die Erfassung und Darstellung der einzelnen Messwerte könnte ggf. auch manuell erfolgen, im Rahmen dieses Projekts ist aber geplant, hier die Datenvisualisierungen aus Grafana zu nutzen.

**Datenfelder**
* Ist-Wert
* Ziel-Wert (ggf. verknüpft mit einem Ziel-Datum)
* Name
* Einheit
* Links
* Verknüpfte Maßnahmen
* Verknüpfte Ziele
* Verknüpfte Wirkungskategorien



### Ziele
Jeder Plan muss mindestens ein Ziel (ggf. aber auch mehrere Ziele) haben. Am Besten sind diese Ziele terminiert und überprüfbar (anhand der zugeordneten Indikatoren). Möglicherweise beziehen sich einzelne (Teil-)Ziele auch nur auf einzelne Handlungsfelder bzw. Wirkungskategorien des Plans oder stehen in direktem Bezug zu einzelnen SDG-Zielen.

**Datenfelder**
* Titel
* Beschreibung
* Links
* Termin
* Status (Offen, Erfüllt, ...)
* Verknüpfte Maßnahmen
* Verknüpfte Wirkungskategorien
* Verknüpfte SDG



### Maßnahmen
Maßnahmen beschreiben die einzelnen Projekte zur Erreichung der Ziele eines Klimaschutz-Plans. Jede Maßnahme sollte mit mindestens einem Ziel verknüpft sein und anhand mindestens eines Indikators messbar sein. 

**Datenfelder**
* Titel
* Beschreibung
* Bilder
* Links
* Status  (In Planung, In Abstimmung, Finanzierung ausstehend, Ausschreibung läuft, In Umsetzung, Abgeschlossen, ...)
* Impact (klein, mittel, groß)
* (geplanter/tatsächlicher) Start
* (geplantes/tatsächliches) Ende
* geplantes/tatsächliches Budget/Kosten
* Ansprechpartner
* Beteiligte Institutionen
* Verknüpfte Wirkungskategorien
* Verknüpfte SDG
* Verknüpfte Ziele


### Aufgaben/Meilensteine
Aufgaben stellen Teilschritte innerhalb einzelner Maßnahmen dar. Anders als die Maßnahmen selbst, haben sie keinen direkten Impact oder Bezug zu konkreten Indikatoren. Sie ermöglichen aber eine Aufteilung der Maßnahmen und ggf. eine Darstellung per Zeitstrahl/Gantt-Chart.

**Datenfelder**
* Name
* Beschreibung
* Zuständige Person/Institution
* (geplanter/tatsächlicher) Beginn
* (geplantes/tatsächliches) Ende 
* Verknüpfte Maßnahmen

## Rollenmodel
* Superuser
  * verwaltet die Gesamtanwendung
  * erstellt die Mandanten 
  * erstellt die Wirkungskategorien
* Admin 
  * zuständig für einen einzelnen Mandanten
  * definiert die Handlungsfelder
  * kann SDG deaktivieren
  * erstellt/verwaltet die Zugänge für die Redakteure
  * kann das Styling anpassen
* Redakteur
  * arbeitet innerhalb eines Mandanten
  * erstellt/verwaltet
    * Pläne
    * Indikatoren
    * Ziele
    * Maßnahmen
    * Aufgaben
* Anonyme Nutzer
  * nur Lesezugriff

Das Rollenmodell muss im Laufe der Zeit erweitert werden, um z.B. aggregierte Darstellungen zu verwalten oder um komplexere redaktionelle Abläufe zu ermöglichen. 



