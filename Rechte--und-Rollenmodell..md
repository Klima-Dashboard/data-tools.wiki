# Rechte- und Rollenverwaltung

Wir verwenden Keycloak als Tool zur Rollenverwaltung. In gibt es für jede Anwendung (in Keycloak Client genannt) verschiedene Client-Rollen, die die Rollen in den jeweiligen Anwendungen wiederspiegeln. Die Rollen, die für die verschiedenen Clients existieren, werden von der jeweiligen Applikation vorgegeben. In allen Fällen existiert jedoch eine Admin Rolle (komplette Zugriffsrechte) und eine Reader Rolle (Read only Rechte).

## Gruppen
Zusätzlich zu den einzelnen Rollen gibt es Gruppen, die bestimmte Rollen für alle Anwendungen aufeinmal zuweisen. Wir haben eine Admin-Gruppe, eine Editor-Gruppe und eine Reader-Gruppe. In den meisten Fällen sollte es ausreichen, einem Nutzer eine Gruppe zuzuweisen. **ACHTUNG!** die Editor Gruppe gibt einem Nutzer alle Rechte in Node-RED, da es dort keine eigene "Editor" Rolle gibt. Die Default-Gruppe für neue Nutzer ist die Reader-Gruppe, was bedeutet, dass neue Nutzer nur Leseberechtigungen haben.

Eine Ausnahme für unser Rollenmodell stellt InfluxDB dar. Influxdb unterstützt momentan leider noch keine Integration mit keycloak. Hier existiert also nur der default User mit Admin Rechten, dessen Daten in unserem 1password gespeichert sind. Direkter Zugriff zu InfluxDB sollte allerdings auch nur für Entwickler und Administratoren relevant sein.

## Zuweisung von Gruppen und Rollen in Keycloak
Um die Rollen und Berechtigungen in unserem System zu ändern, können wir die Keycloak-Oberfläche verwenden wir die Keycloak Oberfläche. Hier müsst Ihr euch mit dem Keycloak Admin Account (nicht superuser) unter https://keycloak.klima-daten.de anmelden und die Administrator Console auswählen. Achtet darauf die richtige Realm auszuwählen (Klima-Dashboard). Im ersten Screenshot ist zu sehen, wo Ihr einem Nutzer eine Gruppe zuweisen könnt. Solltet Ihr mal eine Rolle direkt zuweisen müssen, achtet darauf, dass Ihr in Keycloak bei "assign roles" die option "Filter by clients" auswählt, damit auch tatsächlich die Rollen für die jeweiligen Clients angezeigt werden (Screenshot 2).

### Zuweisung von Gruppen 
![image](https://user-images.githubusercontent.com/15246633/232806207-320a676b-fb7e-4037-9fa0-d21ebfd9d3af.png)

### Direkte Zuweisung von Rollen
![image](https://user-images.githubusercontent.com/15246633/232808100-89028c2c-1f80-4732-8f82-b83f8505e557.png)


