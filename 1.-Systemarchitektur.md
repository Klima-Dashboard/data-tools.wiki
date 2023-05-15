Für die technische Realisierung des Klima-Dashboards und der oben beschriebenen inhaltlichen Module setzen wir auf einen verteilten Ansatz, bei dem wir die folgenden Open-Source-Software-Komponenten miteinander verbinden. Die Aufteilung des Dashboards in mehrere Komponenten hat den Vorteil, dass einzelne Komponenten relativ einfach gewartet und aktualisiert werden können. Außerdem können mit diesem Ansatz komplexe Anwendungsszenarien einfach umgesetzt werden. Dies reduziert dann auch deutlich den Schulungs- und Einarbeitungsaufwand.

# Technische Komponenten 

## Node-RED

https://nodered.org

Node-RED ist ein sogenanntes „Low Code“-Werkzeug um unterschiedliche Sensoren und Computer-Hardware, Cloud-Dienste und Schnittstellen zu verbinden. Über den browserbasierten Editor können auch Nutzer:innen neue Datenquellen erstellen bzw. Daten aus unterschiedlichen Quellen einlesen, dynamisch bearbeiten lassen und zur dauerhaften Speicherung an externe Datenbanken weiterleiten. Die jeweiligen Abläufe („flows“) werden einfach aus vordefinierten Bausteinen per „drag and drop“ zu komplexen Prozessen zusammengestellt. Falls die vorhandenen Bausteine nicht ausreichen, können weitere einfach aus dem Internet heruntergeladen oder ganz neu definiert werden. Node-RED ist gerade im IoT-Bereich sehr verbreitet und bietet damit die besten Aussichten die zahlreichen im Softwareentwicklungsplan genannten Datenquellen, die SenseBox-Sensoren und auch derzeit noch gar nicht absehbare Daten auszulesen. Dabei kann Node-RED nicht nur die jeweiligen Daten selbst verarbeiten, sondern auch die Meta-Informationen der jeweiligen Datenquelle (z.B. ihren Erreichbarkeitsstatus) auswerten. Damit ist Node-RED gleichzeitig für das Service- bzw. Device-Management zuständig. 

## InfluxDB

https://www.influxdata.com/products/influxdb

Für die Speicherung der in Node-RED erfassten und aufbereiteten Daten werden wir InfluxDB einsetzen. Dieses Datenbanksystem ist speziell für die Erfassung von Zeitreihen („time series“) ausgelegt. InfluxDB ist mit Abstand das beliebteste System für diesen Anwendungszweck und bereits seit fast 10 Jahren am Markt.

Doku: https://docs.influxdata.com

## Grafana

https://grafana.com/grafana

Obwohl InfluxDB auch eine eigene Oberfläche für die Auswertung und Visualisierung der gespeicherten Daten bereitstellt, werden wir für diesen Zweck das deutlich mächtigere Grafana einsetzen. Diese seit 2014 verfügbare Software bietet eine große Bandbreite an Darstellungsformen (wie z.B. Zeitbasierte Graphen, Heatmaps, Linien- und Kreisdiagramme, Ampeldarstellungen , Tabellen, Karten, ...) durch die unterschiedliche (Echtzeit-)Daten (natürlich auch aus den Themenbereichen „Wetter“, „Wasser“, „Energie“, Wald“ oder „Landwirtschaft“) hervorragend dargestellt werden können. Einzelne Datenvisualisierungen („panels“) können thematisch zu komplexeren, interaktiven Dashboards zusammengestellt werden. Sowohl einzelne Panele als auch ganze Dashboards können in externe Webseiten (wie die o.g. WordPress-Seite) eingebunden oder in die sozialen Netzwerke geteilt werden. Nutzer:innen können über die Oberfläche eigene Dashboards zusammenstellen oder eigene Datenvisualisierungen generieren.

Eine weitere wichtige Funktion von Grafana sind die „alerts“, durch die bei der Über- oder Unterschreitung von frei definierten Grenzwerten Benachrichtigungen über unterschiedliche Kanäle an unterschiedliche Empfänger gesendet werden können. So könnte z.B. auf unerwartete Umweltereignisse oder den Ausfall einzelner Datenquellen oder Sensoren reagiert werden.

## Wordpress

https://wordpress.org

Mit einem Marktanteil von über 65% aller CMS-basierten Webseiten ist WordPress das bekannteste Redaktionssystem (CMS) für Webseiten. Im Kontext des Klimadashboards dient es auch hier als allgemeines Redaktionssystem um die Projektstartseite, spezielle Landingpages oder allgemeine Infoseiten (wie das Impressum oder die Datenschutzhinweise) sowie die seitenübergreifende Navigation zu generieren.

Da in Wordpress auch sehr einfach systemfremde Inhalte eingebettet werden können, kann es auch genutzt werden, um umfangreichere Themenseiten oder „Stories“ mit einer Mischung aus redaktionellen Inhalten und dynamischen Datenvisualisierungen (vergleichbar z.B. zu https://interaktiv.tagesspiegel.de/lab/karte-sars-cov-2-in-deutschland-landkreise) zu erstellen. Diese Mischform ist besonders gut geeignet, um die anspruchsvollen Datenvisualisierungen laienfreundlich zu präsentieren und in einem erklärenden Kontext zu setzen.
  
Über entsprechende Plugins lassen sich in Wordpress einfach Formular-Generatoren einbinden, die für die manuellen Dateneingabe von nicht- maschinenlesbaren Daten genutzt werden können. So können auch sehr einfach zukünftige Mitmachaktionen wie z.B. Citizen Science Projekte umgesetzt werden.

## Keycloak

https://www.keycloak.org

Keycloak ist das meistgenutzte Open Source SSO Tool. Es unterstützt alle modernen Authentifizierung- und Authorisierungsprotokolle. Wir nutzen für unsere Services das sogenannte OpenID Protokoll, welches gleichzeitig Authentifizierung (basierend auf OAuth2) als auch Autorisierung beinhaltet und nutzen hierfür Keycloak Identity Provider. Keycloak ist also der zentrale Ort an dem alle unsere Nutzerkonten gespeichert werden, die dann in den verschiedenen Services genutzt werden können. Die verschiedenen Berechtigungen für die einzelnen Services werden ebenfalls bei Keycloak Eingestellt, sodass für einen Account die Rechte für jeden Service genau zugeschnitten werden können. Keycloak besitzt auch noch viele weitere Möglichkeiten, wie das anbinden von anderen Identity Providern (Github, Google, Facebook, ...), Two Factor Authentication, sowie eine Integrierte Oberfläche zur Nutzererstellung und Verwaltung.

## Maßnahmen-Tracker

Eventuell https://github.com/kausaltech/kausal-watch

Achtung: Der aktuelle Stand kann sich noch jederzeit ändern!