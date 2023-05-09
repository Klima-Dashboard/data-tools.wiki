## Registrierung

Wir verwenden Keycloak als Tool zur Nutzerverwaltung. Neue Nutzer können ganz einfach über die [Keycloak Nutzeroberfläche](https://keycloak.klima-daten.de/realms/klima-dashboard/login-actions/registration?execution=99d81aef-6de8-4104-be24-381c1afc3e78&client_id=account-console&tab_id=SZ4QN2o4kVE) angelegt werden. Zur Registrierung gelangt Ihr auch über die verschiedenen Logins von Wordpress, Node-RED oder Grafana. Als neue\*r Nutzer\*in habt Ihr erstmal nur Lesezugriff auf die verschiedenen Applikationen.

## Rollen

In Keycloak gibt es für jede Anwendung (in Keycloak Client genannt) verschiedene Client-Rollen, die die Rollen in den jeweiligen Anwendungen wiederspiegeln. Die Rollen, die für die verschiedenen Clients existieren, werden von der jeweiligen Applikation vorgegeben. In allen Fällen existiert jedoch eine Admin Rolle (komplette Zugriffsrechte) und eine Reader Rolle (Read only Rechte). Solltet Ihr eine bestimmte Berechtigung für eine Anwendung benötigen, wendet euch bitte per Mail an mh@tpwd.de.

## Gruppen
Zusätzlich zu den einzelnen Rollen gibt es Gruppen, die bestimmte Rollen für alle Anwendungen aufeinmal zuweisen. Wir haben eine Superuser-Gruppe, eine Editor-Gruppe und eine Reader-Gruppe. In den meisten Fällen sollte es ausreichen, einem Nutzer eine Gruppe zuzuweisen.

## Influxdb
Eine Ausnahme für unser Rollenmodell stellt InfluxDB dar. Influxdb unterstützt momentan leider noch keine Integration mit keycloak ([ InfluxDB 2.0: Support for OAuth authentication #13188 ](https://github.com/influxdata/influxdb/issues/13188)). Direkter Zugriff zu InfluxDB sollte allerdings auch nur für Entwickler und Administratoren relevant sein. Solltet Ihr dennoch aus irgendeinem Grund direkten Zugriff zu InfluxDB benötigen, so wendet euch bitte ebenfalls an mh@tpwd.de.

