![splash](https://github.com/elexis/elexis.github.io/assets/1553397/389c4a56-47a4-4332-9d13-b4f7de96413d)<br>
Elexis ist eine quellenoffene Software für Arztpraxen die unter der [Eclipse Public License V.1.0](https://www.elexis.info/epl-v10.html) von Gerry Weirich ab 2007 entwickelt wurde. Mittlerweile liegt Elexis in der Version 3.12 vor. Ab Version 3.11 wird das [neue Datenschutzgesetz](https://www.kmu.admin.ch/kmu/de/home/fakten-trends/digitalisierung/datenschutz/neues-datenschutzgesetz-rev-dsg.html) (revDSG) unterstützt. 

Elexis basiert auf der Eclipse RCP und gliedert sich in
* [Elexis Core](https://github.com/elexis/elexis-3-core) (Kern)
* [Elexis Base](https://github.com/elexis/elexis-3-base) (Erweiterungen)

Elexis besitzt eine klassische Client/Server Architektur. Die Metadaten werden SQL basiert (MySQL/Postgres) gespeichert und die Primärdaten in Filesystemen abgelegt.

Für automatisierte(s) Indexierung/Monitoring steht Elexis Server zur Verfügung:
* [Elexis Server](https://github.com/elexis/elexis-server)

Elexis Server implementiert Teile der FHIR Spezifikation und erlaubt die Anbindung an Cloudsysteme.

