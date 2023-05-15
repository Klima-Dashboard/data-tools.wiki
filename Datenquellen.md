Auf dieser Seite sammeln wir alle Datenquellen und die notwendigen Informationen dazu, wie und wo dort jeweils genau Daten zu finden sind. 

# Bundesebene (Staatliche Angebote)

## Destatis (Statistisches Bundesamt)

Das Statistische Bundesamt betreibt einen Genesis-Dienst (siehe https://de.wikipedia.org/wiki/GENESIS_%28Statistik%29) zur Abfrage von statistischen Daten: https://www-genesis.destatis.de/genesis/online 

Ein Abfrage der Daten per API ist möglich (https://www-genesis.destatis.de/genesis/online?Menu=Webservice#abreadcrumb). Vorher ist eine Registrierung unter https://www-genesis.destatis.de/genesis/online?Menu=RegistrierungForm&REGKUNDENTYP=001#abreadcrumb notwendig.

Bei dem Abruf von Rohdaten bietet sich die Rest-Methode "data/tablefile" an (https://www-genesis.destatis.de/genesisWS/rest/2020/data/tablefile, siehe Punkt 2.5.12 in der Doku [https://www-genesis.destatis.de:443/genesis/misc/GENESIS-Webservices_Einfuehrung.pdf](https://www-genesis.destatis.de/genesis/misc/GENESIS-Webservices_Einfuehrung.pdf). Wichtige URL-Parameter sind der Username, dass Password, der Name des Datensatzes (z.B. "32212-0001") und das Format. Aus unserer Sicht bietet sich insbesondere das Format "ffcsv" an. Durch die Angabe eines Zeitpunktes (z.B. 01.01.2023 01:00) lässt sich auch prüfen, ob es seit diesem Zeitpunkt neue Daten gibt.

Der Name des Datensatzes muss zunächst über die Suche (z.B. https://www-genesis.destatis.de/genesisWS/rest/2020/find/find?username=XXXXX&password=XXXXX&term=Bodenfl%C3%A4che&category=all&pagelength=20&language=de ermittelt werden. Das Ergebnis zeigt dann zu dem gesuchten Begriff verschiedene sog. Objekte an. Abhängig von diesen muss die Datenabfrage dann z.B. über "cubes" oder "tables" erfolgen. Die "tables" kommen dabei der Darstellung im Web am nächsten und sind besser verständlich. 

Nutzung der Daten ist gemäß der [Datenlizenz Deutschland – Namensnennung – Version 2.0](https://www.govdata.de/dl-de/by-2-0) möglich, siehe auch https://www.destatis.de/DE/Service/Impressum/copyright-genesis-online.html


## Regionaldatenbank (Statistische Ämter des Bundes und der Länder)

Mit der "Regionaldatenbank" ist noch ein zweiter Genesis-Dienst relevant. 

Ein Datenabruf ist hier (anders als bei Destatis) auch relativ einfach über die "GENESIS-Download-Area" möglich. Der Download-Link lautet jeweils https://www.regionalstatistik.de/genesisws/downloader/00/tables/XXXXXXXXXXX_00.csv. XXXXXXXXXXX steht dabei für die jeweiligen Tabellennummer. Die Suche nach "bodenfläche" unter https://www.regionalstatistik.de/genesis/online führt z.B. zu diesem Ergebnis bei dem 12 möglicherweise passende Tabellen gefunden werden:
![Image](https://user-images.githubusercontent.com/664428/221419045-4d6b6549-9aaf-46bf-8480-c0c6ba3bfefd.png)

Sobald die richtige Tabelle identifiziert ist (hier z.B. "33111-01-02-5-B"), ist damit auch der Download-Link klar (in diesem Fall dann also https://www.regionalstatistik.de/genesisws/downloader/00/tables/33111-01-02-5-B_00.csv). 

Weitere Informationen zur GENESIS-Download-Area unter https://www.regionalstatistik.de/genesis/misc/Anleitung_DownloadArea.pdf

Abgesehen davon ist auch ein Abruf von Daten per API (analog zu Destatis) möglich. Die Base-URL lautet hier https://www.regionalstatistik.de/genesisws/rest/2020/. 

Nutzung der Daten ist gemäß der [Datenlizenz Deutschland – Namensnennung – Version 2.0](https://www.govdata.de/dl-de/by-2-0) möglich, siehe auch https://www.regionalstatistik.de/genesis/online?Menu=Impressum#abreadcrumb

## Regionalatlas Deutschland

Der Regionalatlas Deutschland (https://regionalatlas.statistikportal.de/) ist ebenfalls ein Angebot der Statistische Ämter des Bundes und der Länder. Als kartenbasiertes Geo-Informations-System (GIS) des Anbieters Esri (https://www.esri.com/de-de/home) dient es vor allem der Datenvisualisierung. Als Datenquelle dient die Regionaldatenbank (s.o.), so dass der Regionalatlas für das Datendashboard nicht so interessant ist. Er lässt sich aber auch gut direkt in externe Webseiten (siehe z.B. https://bad-belzig.klima-daten.de/testseite-fuer-inhalte/) einbinden:

`<object type="text/html" data="https://regionalatlas.statistikportal.de/?BL=DE&TB=TB1&TCode=AI001-5&ICode=AI0101&LYR=G&scl=288895&E=748199&N=5779579&Jhr=2015&clMet=equal-interval&clsn=8&pal=Red%203&opc=1 " style="height:300px; width:100%; border:none"></object>` 


## Open Data Portal des Rhein-Kreis Neuess

Das Open-Data-Portal des Rhein-Kreis Neuss bietet enthält einige interessante Datenbestände, teilweise auch für das ganze Bundesgebiet. Diese Daten können sehr komfortable recherchiert, gefiltert und abgerufen werden.

URL der Startseite https://opendata.rhein-kreis-neuss.de
API Dokumentation: https://opendata.rhein-kreis-neuss.de/api/v2/console



## Marktstammdatenregister


Beispiel-API-Call: https://www.marktstammdatenregister.de/MaStR/Einheit/EinheitJson/GetErweiterteOeffentlicheEinheitStromerzeugung?sort=&page=1&pageSize=10&group=&filter=Landkreis~ct~%27mittelmark%27~and~Bundesland~eq~%271400%27

Inoffizielle API-Doku: https://marktstammdaten.api.bund.dev/

## Kraftfahrt-Bundesamt

## Deutscher Wetterdienst

## Bundesnetzagentur

# Bundesebene (Zivilgesellschaft)

## SensorCommunity (https://sensor.community/de/)

`Sensor.community ist ein von vielen Mitwirkenden betriebenes, globales Sensornetzwerk, das open data Umweltdaten generiert. 
Unsere Mission ist es, das Leben der Menschen zu inspirieren und zu bereichern, indem wir eine Plattform bieten.`

Link to API-Doku: https://github.com/opendata-stuttgart/meta/wiki/APIs

## OpenSenseBox (https://opensensemap.org/)

`Unsere Vision ist es, die openSenseMap.org zur Wikipedia für Umweltdaten zu machen, um Bildung, Umwelt- und Klimaschutz, Begeisterung für MINT, Citizen Science, Open Data und Open Source zu wecken und zu fördern.`

OpenSenseBox bietet eine umfangreiche API an, diese ist unter https://docs.opensensemap.org/ beschrieben.

The data obtainable through the openSenseMap API at https://api.opensensemap.org/ is licensed under the [Public Domain Dedication and License 1.0](https://opendatacommons.org/licenses/pddl/summary/).

# Landesebene

## Geoportal Brandenburg

## APW Auskunftsplattform Brandenburg (LfU)

## Landesamt für Umwelt Brandenburg (LfU)

## UFZ - Helmholtz-Zentrum für Umweltforschung GmbH

## Solaratlas Brandenburg

## Forst Brandenburg

## Energiesteckbriefe der Energieagentur Brandenburg

https://github.com/Klima-Dashboard/data/tree/main/Energieagentur%20Brandenburg

## datenadler.de - Das Open-Data-Portal für Brandenburg

# Lokale Angebote

Derzeit keine Angebote bekannt.