# Perspektiven und Views

Begrifflichkeiten: In Elexis nennen wir die gesamte Bildschirmanzeige eine Perspektive. Die einzelnen
sich darauf befindlichen Fenster, heissen Views. Die Perspektiven können sich je Anwender
und Aufgabenbereich unterscheiden. Jeder Anwender kann sich seine eigene Bildschirmanzeige
(also Perspektive) zusammenstellen und diese abspeichern.

Views:

![Menüleiste](https://github.com/elexis/elexis.github.io/assets/1553397/a6899752-61c8-4a63-a0ff-8b5d37d5a476)

Perspektive:

![Perspektive](https://github.com/elexis/elexis.github.io/assets/1553397/7ec6230d-599b-45ae-b3dd-b7e2f98a47f5)

# Menüleiste

Das Folgende beschreibt die Basis-Menüpunkte.


* **Datei - Anwender abmelden**
:Es öffnet sich das Anmeldefenster wo Benutzername und Passwort eingegeben werden kann.
* **Datei - Mandant wechseln...**
:Der Mandant kann im nachfolgenden Feld ausgewählt und somit geändert werden. Der Anwender bleibt derselbe, aber arbeitet für einen anderen Mandanten. Als Beispiel werden AUF dann auf den neuen Mandanten ausgestellt.
* **Datei - Verbindung**
:Die Verbindung zur Datenbank herstellen bzw. Ändern. Dies wird eigentlich nur beim Einrichten des Programms benötigt und kann dort nachgelesen werden.
* **Datei - Einstellungen**
:In den Eistellungen können dieverse Sachen eingestellt und definiert werden.
* **Datei - Datenimport**
:Hier können Fremddaten verschiedener Art importiert werden (Kontaktdaten, Daten anderer Praxisprogramm etc.). Die hier zur Verfügung stehenden Optionen hängen ganz von den installierten Import-Plugins ab.
* **Datei - Referenzdaten aktualisieren**
:Hiermit kann der Artikelstamm aktualisiert werden. (Weitere Infos dazu finden Sie unter Artikelstamm: [https://wiki.elexis.info/At.medevit.ch.artikelstamm https://wiki.elexis.info/At.medevit.ch.artikelstamm]).
* **Datei - Beenden**
:Damit wird das Elexis geschlossen.

* Das Menü **Bearbeiten** ist ähnlich wie bei anderen Programmen für die Bedienung der Zwischenablage vorgesehen.

* Das Menü **Fenster** wird im nächsten Eintrag erklärt, unter **Funktionen Perspektive**.

* **Hilfe - Medelexis Support**
:Haben Sie ein Problem und ihr Supporter braucht Zugriff auf den Rechner, können Sie über Medelexis Support einen TeamViewer öffnen.
* **Hilfe - Weblogin**
:Über diesen Punkt gelangen Sie zum [https://wfe.medelexis.ch/wfe/wfe Web Frontend], wo Sie Ihre Lizenzdaten anschauen können.
* **Hile - Lizenz anzeigen**
:In dieser Übersicht sehen Sie alle installierten Plugins.
* **Hilfe - Key Assistent**
:Es öffnet sich ein kleines Fenster in dem alle Tastenkombinationen ersichtlich sind. Dieses Fenster kann auch mit Ctrl + Shift + L geöffnet werden (ab Elexisvesion 3.1).
* **Hilfe - Quality Feedback**
:Haben Sie einen Fehler, der in Elexis aufgetreten ist, zB. eine Fehlermeldung, können Sie mit diesem Menüpunkt bei uns ein Ticket eröffnen. Mit diesem Feedback werden auch gleich die Elexis-Logdateien mitgeschickt, in denen unsere Entwickler das Problem nachvollziehen können.
* **Hilfe - DB Überprüfung**
:Diesen Punkt benötigen Sie nur auf Anweisung der Medelexis.
* **Hilfe - Über Elexis**
:In diesem Fenster können alle Plugins nachgeschaut werden und ist vor allem für die Supporter wichtig.

* Den **Shredder** sollten Sie nicht oder mindestens mit Vorsicht benützen, dadurch wird die gesammte Datenbank anonymisiert und alle Patienten-Daten und -Namen werden überschrieben.

## Funktionen Perspektive

(1) Die Perspektiven können über verschiedene Wege geöffnet werden. Die Standardperspektiven
sind unterhalb der Menüleiste ersichtlich.

(2) Zusätzlich kann eine Leiste mit den Namen der Perspektiven eingeblendet werden. (Das kann in den Einstellungen unter ''Anwender - Startleiste'' eingestellt werden.)

(3) Neben den Perspektiven-Icons wird der aktuell angewählte Mandant an

gezeigt. Rezepte, AUF, ect. werden über diesen Arzt ausgestellt.

![Menüleiste](https://github.com/elexis/elexis.github.io/assets/1553397/703e5017-a4b6-4ccf-b0a5-da10779c5c5e)

Über den Menüpunkt Fenster können die Perspektiven geladen und gespeichert werden.

![Fenster](https://github.com/elexis/elexis.github.io/assets/1553397/023b4a71-88f4-4c0e-b4a5-8a92a2f58695)

![Fenster_Perspektive](https://github.com/elexis/elexis.github.io/assets/1553397/00f4dcbd-d2f7-4922-960a-0b8891b5ec76)

Im Folgenden sind die einzelnen Funktionen kurz erklärt:

* **Perspektive fixieren**
:Verhindert, dass in der aktuellen Perspektive vordefinierte Views geschlossen werden können.
* **Speichere Perspektive**
:Speichert die aktuelle Ansicht in den Standard (Achtung überschreibt bisherige Konfiguration).
* **Save Perspective As…**
:Speichern als: Hier können Sie Ihrer Perspektive beim Speichern einen eigenen Namen geben, damit keine anderen Perspektiven überschrieben werden.
* **Reset Perspective**
:Setzt die Perspective auf die zuletzt gespeicherte Einstellung zurück. Falls Sie sich auf Ihrer Perspektive also einmal nicht mehr zurechtfinden sollten, weil zu viele Fenster geöffnet sind, stellt diese Funktion die zuletzt gespeicherte Version Ihrer Perspektive wieder her.
* **Speichern als Start-Perspektive**
:Speichert die aktuelle Perspektive unter dem momentan angemeldeten Benutzer als Startperspektive ab. D.h. beim Neustart von Elexis wird mit dem entsprechenden Benutzer die eigene Perspektive geladen.
* **Patientenübersicht**
:Ruft die entsprechende Perspektive auf (diese Auswahl ändert, je nach Perspektive, die Sie gerade angewählt haben).
* **Other…**
:Mit dieser Option erhalten Sie ein Fenster, in dem alle zur Verfügung stehenden Perspektiven aufgelistet sind (Bild).

![Other_Perspektiven](https://github.com/elexis/elexis.github.io/assets/1553397/04a0d6e5-41ec-4cfd-9597-5e0cc5b47563)

In den Einstellungen unter ''Anwender'' können Sie die Perspektive unter einem bestimmten Namen speichern, dann können Sie sie auch von einer anderen Arbeitsstation aus, unter diesem Name einlesen.

## Funktionen Views

Als Views werden die einzelnen Fenster bezeichnet. Diese können auf dem ganzen Bildschirm
(also der Perspektive) dorthin verschoben werden, wo Sie die View gerne hätten. Wählen Sie dazu
die View an und halten Sie die linke Maustaste gedrückt und verschieben Sie die View an die
gewünschte Stelle. Elexis zeigt jeweils mit einem grauen Rahmen an, wo die View beim Loslassen
der Maustaste platziert wird.

Die Views können auch in der Breite und Höhe verändert werden, indem Sie an den Rändern ziehen.

![Views](https://github.com/elexis/elexis.github.io/assets/1553397/54c43d1e-2992-4413-a9d2-6705605ee2cb)

![591px-View_verschieben](https://github.com/elexis/elexis.github.io/assets/1553397/7dd62719-0abd-40bb-a7cd-9d633733a718)

Mit einem Doppelklick auf den Reiter einer View bzw. eines Fensters können sie dieses vergrössern. Erneuter Doppelklick führt wieder zur Ausgangslage.

Über das "X" auf jeder einzelnen View ist es möglich diese zu schliessen. 

Geöffnet werden Sie entweder über das Menü ''Fenster => Ansicht => Other'', über das "View öffnen Icon" ![View-öffnen_Icon](https://github.com/elexis/elexis.github.io/assets/1553397/afb388c5-43ae-49f1-95fe-f983987e7dd4) oder ab der Version 3.1
 mit der Tastenkombination _Ctrl + N_.

![Show_View](https://github.com/elexis/elexis.github.io/assets/1553397/b76dc166-a93a-4b8c-98ce-9c29249d7610)

In dem Fenster kann über Eintippen der View-Bezeichnung (1) nach dieser gesucht werden oder es
kann durch den Baum gescrollt werden (2).


Falls Sie sich verklickt haben und nicht mehr wissen, wie sie zurückkommen, verwenden Sie bitte das ‚Home‘-Icon ![Home-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/caa98946-4700-43e9-aaaa-a0a9e2418328) und/oder den Reset-Knopf ![Reset-Knopf](https://github.com/elexis/elexis.github.io/assets/1553397/b54239ec-2dcc-497b-babd-d3aed6d7c1a3) oben links.

## Übersicht Views

Übersicht der wichtigsten Views mit Kurzbeschrieb:


**Patientenübersicht**

AUF = Arbeitsunfähigkeitszeugnisse

Fälle und Fall = Krankenkassen Eingaben

Kompendium online = Kompendium

Konsultation = Eingabe für z.B. Heutige Konsultation

Konsultationen = Übersicht von allen Konsultationen

Medikationsliste = Fix-Medikamente und History des Patienten

Patienten = Pat suchen

Pat Detail = Angaben zum Patienten eingeben

Parallelanzeige = Grafische Agenda mit Spalten


**Briefe**

Briefauswahl = Brief erstellen

Eingangsfach = Dokumente welche vom z.B. Scanner abgelegt werden müssen

Omnivore = Dokumente welche unter einem Pat abgelegt sind


**Labor**

Labor (Roche) = Laborverordnungen und Laboreingaben

Labor neu/Inbox = Laborwerte welche die Ärzte noch anschauen müssen


**Adressen**

Kontakte = Alle Kontakte (Ärzte usw.)

Details zum Kontakt = Details von allen Kontakten


**Bestellungen**

Artikelauswahl = unter Artikelstamm sind alle Medikamente drin und unter Eigenartikel kann man Eigene eingeben

Bestellung = kann man das ganze Bestellwesen abwickeln

Lager = Hier wird das ganze Lagersortiment angezeigt


**Abrechnungen**

ESR = Zahlungsdatei in das Elexis importieren

Kons. nach Datum = Positionen suchen

Konsultationen zum verrechnen= Rechnungen kontrollieren und die Vorgeschlagenen Rechnungen können in die Rechnungsliste übermittelt werden

Rechnungsdetail = Rechnung in der Rechnungsübersicht anwählen und in dieser View genauer einsehen

Rechnungsliste = Rechnungen suchen, stornieren oder ausdrucken

Rechnungsübersicht = alle Rechnungen einsehen

# Agenda

## Agenda Einstellungen

Innerhalb der Agenda können beliebig viele Bereiche definiert werden. Obwohl diese Bereiche sehr flexibel und anpassbar sind, sollten sie nach einer bewährten Einführungsphase nicht mehr ständig geändert werden. In der Regel werden Ihre Bedürfnisse vorgängig abgeklärt und sind dann bereits in der vorkonfigurierten Datenbank beinhaltet.

### Einstellungen Agenda

Über das Menü "Einstellungen" in der Rubrik " Agenda" werden die einzelnen Bereiche definiert. Dabei handelt es sich um die Anzahl und Bezeichnung der parallel geführten Agenden, dies können beispielsweise eigene Agenden für jeden Arzt einer Gemeinschaftspraxis oder auch für bestimmte Ressourcen sein (z.B. Arzt, EKG, Labor, Ergometrie, etc.).

![800px-Einstellungen_Agenda](https://github.com/elexis/elexis.github.io/assets/1553397/782e6b1b-69a4-4c4a-905c-7dd544185f44)

In Elexis werden Einträge nach Termintypen unterschieden. Dies können beispielsweise „Erstkonsultation“, „Besuch“, „Ferien“, „Fortbildung“ usw. sein. Die ersten beiden Einträge „frei“ und „gesperrt“ müssen mit dieser Bedeutung in gleicher Reihenfolge angegeben werden, dürfen aber auch anders genannt werden (z.B. „leer“ und „reserviert“). Die weiteren Zeilen können beliebig mit eigenen Benennungen ergänzt werden.


Ein einzelner Termin durchläuft unter Umständen unterschiedliche Stati. Im untersten Feld können beliebig viele Terminstati definiert werden, wobei ebenfalls wichtig ist, dass die ersten beiden Einträge von ihrer Bedeutung her vorgegeben sind (jedoch auch anders benannt werden können).


Falls Sie einen Label-Printer für den Druck von Terminkarten einsetzen, wählen Sie in der Unterrubrik "Druck" die entsprechende Systemvorlage.

![800px-Einstellungen_Agenda](https://github.com/elexis/elexis.github.io/assets/1553397/782e6b1b-69a4-4c4a-905c-7dd544185f44)


Über die "Tageseinteilung" wird eingestellt, welche Zeiträume für jeden Wochentag standardmässig für die einzelnen Agendabereiche **nicht** planbar sind, was nachträglich separat pro Tag wieder geändert werden kann. Diese Zeiträume werden später mit dem Termintyp „gesperrt“ bezeichnet.

![Agenda_Tageseinteilung](https://github.com/elexis/elexis.github.io/assets/1553397/9aa86927-ef56-491d-ba77-52eb0883caf1)

Über die "Zeitvorgaben" sehen Sie für jeden Bereich und jeden Termintyp eine Zeitangabe in Minuten. Durch Anklicken

 eines Feldes lassen sich die Eingaben überschreiben. Diese Zeit wird die Agenda jeweils standardmässig für die entsprechenden Termintypen vorgeben. Sie können diese dann auch manuell anpassen. Wenn Sie an einer Stelle 0 eingeben, dann wird dieser Termintyp beim entsprechenden Bereich gar nicht angeboten. Die oberste Zeile ist die Standarddauer, die immer dann angewendet wird, wenn keine spezifische Dauer gefunden werden kann.

![800px-Agenda_Zeitvorgaben](https://github.com/elexis/elexis.github.io/assets/1553397/68b71849-efea-4144-8e11-8d55c6f4274f)

### Einstellungen Anwender

Die Darstellung der Agenda, insbesondere die Farben- und Icon-Wahl ist anwenderspezifisch und lässt sich für jeden Anwender unterschiedlich definieren. In der Rubrik „Agenda“ wählen Sie unter "Agenda-Ansicht" ob in der ersten Zeile eines Termineintrages in der kompakten Agenda der Grund angezeigt werden soll. Und ob die Spaltenbreite in der AgendaGross gespeichert werden sollen.

![800px-Agenda-Ansicht](https://github.com/elexis/elexis.github.io/assets/1553397/4d8bee9d-8ea7-4711-bef3-fb54fdb71f3e)

Die Farbeinstellungen für die Agenda werden im Bereich "Agenda-Farben" vorgenommen.

![1_Agendafarben](https://github.com/elexis/elexis.github.io/assets/1553397/5e3a8a7f-753c-4bc0-a246-8added869adf)

Durch einen Doppelklick auf einen Termintypen oder einen Terminstatus, öffnet sich das Fenster mit der Farbpalette. Sie können eine bereits vorhandene Grundfarbe wählen oder auch eigene Farben definieren. Legen Sie für den Termintyp „gesperrt“ eine dunkle Farbe fest, somit wird die
Schrift in der jeweiligen Agenda-Ansicht umgekehrt angezeigt.

![Agenda-Farbpalette](https://github.com/elexis/elexis.github.io/assets/1553397/4df74777-3186-4a60-89df-db44eed4b321)

In den Einstellungen "Agenda-Icons" können für die View Agenda, Icons zu den betreffenden Termingründen hinzugefügt werden, die dann in der View angezeigt werden.

![Agenda-Icons](https://github.com/elexis/elexis.github.io/assets/1553397/fa6c8430-fe88-492d-a160-52b7b6f79fb8)

## Agenda Views

Elexis besitzt 5 Views, welche mit der Agenda zusammenhängen. Wie bereits beschrieben,können Sie sich die einzelnen Views anzeigen.

Agenda – meist für Ärzte (nur ein Bereich wird angezeigt)

Agenda gross – tabellarische Übersicht über einen Bereich

Parallelanzeige – grafische Übersicht aller Bereiche an einem Tag

Wochenanzeige – grafische Übersicht eines Bereiches über eine Woche

Termine – zukünftige und vergangene Termine des aktuell gewählten Patienten 

WICHTIG: In Elexis ist immer ein Patient angewählt. Alle Views aktualisieren sich auf diesen Patienten. Bei der Terminvergabe bedeutet das, dass Sie den Termin im Regelfall für den aktuell gewählten Patienten vergeben. 

### View Agenda

Diese View ist für Ärzte gedacht. Sie ist klein und lässt sich problemlos in einer Perspektive unterbringen.

![View_Agenda](https://github.com/elexis/elexis.github.io/assets/1553397/6164f156-70ce-4f8b-a7d3-7bc14573c19b)

Standardmässig wird Ihnen der aktuelle Tag der Agenda angezeigt. Über die Datums-Schaltfläche öffnet sich ein Kalender-Fenster, in welchem Sie den anzuzeigenden Tag wählen können. Mit den Schaltflächen '''"<"''' und '''">"''' wechseln Sie in der Ansicht tageweise vor, bzw. zurück.

![View_Agenda_Datum](https://github.com/elexis/elexis.github.io/assets/1553397/c1e9d55f-abb6-491b-99d2-3f25cc96bb01)

Über die Schaltfläche ![Heutiger-Tag-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/849cb653-7e61-483f-b4fd-d2cd2c35d91a)
 gelangen Sie mit einem Klick sofort zurück zum aktuellen Tag. Um einen Tagesplan der Agenda auszudrucken wählen Sie das Druckersymbol ![Drucker-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/1326484d-39c5-454c-af96-addfb39b8402). Weitere Funktionen stehen im Menü, welches durch das Symbol 
![Dropdown-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/d8acbc1f-b13b-43d6-80f1-867621699ad2)

![Dropdown_Agenda_View](https://github.com/elexis/elexis.github.io/assets/1553397/15e0027c-a581-408b-ad30-d506f99d07c3)

Über den ersten Punkt wählen Sie den anzuzeigenden Bereich (bspw. Arzt, MPA, SP1, SP2, Notfall,
o.ä.).

![Agenda_Dropdown_Bereich](https://github.com/elexis/elexis.github.io/assets/1553397/759dc3ef-36f0-4da9-bf16-d78b26712df0)

Im zweiten Punkt definieren Sie für den gewählten Tag, die von der Vorgabe abweichenden Tagesgrenzen.

![Agenda_Tagesgrenzen](https://github.com/elexis/elexis.github.io/assets/1553397/16eeca1d-0b98-4a4b-8573-693186b0c155)

Durch wählen des Menüpunktes "Neues Fenster" öffnet sich die View ‚Agenda‘ ein weiteres mal.

Um die Termine eines Bereiches in eine andere Anwendung zu übergeben oder weiter zu verarbeiten, lassen sich diese über den Punkt "Agenda exportieren" an einem frei wählbaren Ort speichern.

![Agenda_exportieren](https://github.com/elexis/elexis.github.io/assets/1553397/a4c192af-0998-41bb-91f7-90b2abe6762e)

Auch der umgekehrte Weg, den Import von Terminen, lässt sich bewerkstelligen. Sie können Informationen aus einer iCal-Datei in Elexis übernehmen.

![Agenda_Termine_importieren](https://github.com/elexis/elexis.github.io/assets/1553397/5106d20d-ca30-4f36-abc2-72d81b8c8e02)

Um den Tagesplan auszudrucken, steht Ihnen neben der Schnelldruck-Schaltfläche auch der Menüpunkt "Tagesliste drucken" zur Verfügung.


Zu guter letzt lassen sich, über den Menüpunkt "Patienten-Termine drucken" die anstehenden Termine eines einzelnen Patienten als Terminkarte oder Terminübersicht ausdrucken. Die dafür benötigte Systemvorlage heisst "Terminkarte".


Mit diesem Symbol
![Tagesliste_mit_Barcode-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/bf86b727-d23a-4113-a592-825669a06f30)
 kann eine Tagesliste gedruckt werden mit den zugehörigen Barcodes.

![Tagesliste_mit_Barcode](https://github.com/elexis/elexis.github.io/assets/1553397/bae4e88d-73ed-4ad5-b5d2-70b267e08495)

In den Agenden können auch Serientermine erstellt werden. Mit dem Serientermin-Symbol ![Serientermine-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/0450e1bd-fdfa-4c9c-be0c-959be6db6e98)
 können die Einstellungen der Serientermine vorgenommen werden.

![Serientermine](https://github.com/elexis/elexis.github.io/assets/1553397/f1d9777f-1e13-447c-84f5-e407bf7ab9f0)

### View Agenda Gross

Falls Sie z.B. beim Empfangsrechner eine Agenda-Ansicht bevorzugen, die mehr Informationen auf einen Blick liefert, verwenden Sie die View ‚Agenda gross‘. Diese View dient zur Terminvergabe und/oder Statusänderung.

![View_AgendaGross](https://github.com/elexis/elexis.github.io/assets/1553397/cacb2ee0-88b5-41f8-9049-24a7e1cdfadb)

Es sind alle Termine des angewählten Agendabereichs aufgeführt und können schnell gewechselt werden.

![AgendaGross_Bereiche](https://github.com/elexis/elexis.github.io/assets/1553397/c3ab4e60-14b0-4af1-ab43-47022dec2cf6)

Zusätzlich ist ein Kalender aufgeführt, über den das Datum schnell gewechselt werden kann. Das Menü bietet Ihnen die gleichen Funktionen wie in der View ‚Agenda‘. 

Beachten Sie, wenn Sie beide Views gleichzeitig geöffnet haben, so verhält sich die Anzeige datumsmässig **nicht** parallel.

### View Parallelanzeige

Die View Parallelanzeige bietet bei mehreren Agendabereichen schnellen Überblick über die einzelnen Termine der verschiedenen Bereiche.

![View_Parallelanzeige](https://github.com/elexis/elexis.github.io/assets/1553397/87b07325-0be3-458d-8822-3e2fb3d1e8a7)

Die Angabe, welche Bereiche in der Parallelanzeige zu sehen sind, erfolgt über das Symbol ![Agenda_Bereichauswahl-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/80c69faa-ac61-456b-92a9-a4d8117dbbc6)
Treffen Sie im zugehörigen Fenster Ihre Wahl der anzuzeigenden Bereiche.

![Parallelanzeige_Bereiche](https://github.com/elexis/elexis.github.io/assets/1553397/98197ae8-c527-4e20-9a4d-d6e9b4083dcb)

Die Wahl des anzuzeigenden Tages erfolgt analog der Möglichkeit in der View ‚Agenda‘ über die einzelnen Schaltflächen rechts oben im Fenster.

![View_Agenda_Datum](https://github.com/elexis/elexis.github.io/assets/1553397/38df9fe2-7e22-4f40-883e-0884c349ee11)

Zudem können Sie das Raster der Anzeige nach Ihren Bedürfnissen einstellen. Klicken Sie dazu auf die Lupe und wählen Sie den Zoomfaktor.

![Parallelanzeige_Zoom](https://github.com/elexis/elexis.github.io/assets/1553397/56bd0874-f34b-4d6e-a9a7-c2d1d1ff5b88)

Das Menü bietet Ihnen die gleichen Funktionen wie in der View ‚Agenda‘. 

Beachten Sie, wenn Sie beide Views gleichzeitig geöffnet haben, so verhält sich die Anzeige datumsmässig **nicht** parallel.

### View Wochenanzeige

Diese View zeigt die Wochenübersicht für den aktuellen Mandanten. Daraus sind freie Zeitfenster für die Terminvergabe am schnellsten ersichtlich.

![View_Wochenanzeige](https://github.com/elexis/elexis.github.io/assets/1553397/733f45d1-1ddb-4697-8191-c2aea3de3bcf)

Die Wahl der anzuzeigenden Wochentage erfolgt über die Schaltfläche 
![Agenda_Bereichauswahl-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/636e0904-4b50-4f87-848c-8044a58baf66).

![Wochenanzeige_Tage](https://github.com/elexis/elexis.github.io/assets/1553397/5061a8b0-47ec-4b28-9b13-e3716c37a68e)

### View Termine

Diese View zeigt einen kurzen Überblick über die bereits eingetragenen und noch ausstehenden Termine eines Patienten. Hieraus ist schnell ersichtlich, wann der Patient den nächsten Termin hat.

![View_Termine](https://github.com/elexis/elexis.github.io/assets/1553397/64f51118-1a77-4bca-bd2a-eb1f6c7c5836)

In der Termin View können auch Serientermine erstellt werden 
![Serientermine-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/9e6a54bd-4f2d-44a0-8b8d-1f7b38a17e24)
. 

Mit den Sortierungs-Butoon ![Termin-Sortierungs-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/82b01eb3-e5f6-4d5e-874c-d111665b4f24) kann die Terminliste auf- oder absteigend sortiert werden.

## Termine

### Termin vergeben

Um einen Termin einzutragen klicken Sie mit Rechts-/ oder Doppelklick auf einen freien Zeitraum und wählen Sie "Neuer Termin".

![Termin_vergeben](https://github.com/elexis/elexis.github.io/assets/1553397/488d6427-a379-4061-bd73-345ae13d88ec)

Daraufhin öffnet sich folgendes Fenster:

![Termin_eintragen](https://github.com/elexis/elexis.github.io/assets/1553397/4154ff7d-fccd-48b8-8d28-d884c563a88c)

1. Legen Sie Datum, Zeit und Dauer des Termines fest. Grundsätzlich werden die Daten vom gewählten freien Bereich übernommen. Nun können Sie, falls nötig, das Datum über den Kalender verändern. Die Startzeit definieren Sie entweder über das Feld, in welches Sie die Uhrzeit eintragen oder indem Sie den grauen Balkenbereich an die gewünschte Stelle verschieben.

Die Dauer des Termines wird primär aus den Einstellungen zum entsprechenden Termintyp übernommen. Sie können jedoch einen Termin auch länger oder kürzer erfassen, indem Sie den Minuten-Wert im entsprechenden Feld verändern. Sie können dazu auch die Pfeil-Schaltflächen verwenden.

![Termin_Zeiteinstellung](https://github.com/elexis/elexis.github.io/assets/1553397/3b35d30d-8879-4af8-ab71-adefd3503b15)

![Terminzeitraster_15min](https://github.com/elexis/elexis.github.io/assets/1553397/20d349bf-0a10-4e94-9c3c-4d3771868ba1)

Tipp:
Durch Klicken auf das "Lineal" lässt sich der Zeitraster für die Definition des Startzeitpunktes verändern.

30min: ![Terminzeitraster_30min](https://github.com/elexis/elexis.github.io/assets/1553397/0bbdae6b-7d8c-4589-b426-90210952ed2f)

15min: ![Terminzeitraster_15min](https://github.com/elexis/elexis.github.io/assets/1553397/8e09d599-45c0-4625-8dcc-fba233690ed3)

10min: ![Terminzeitraster_10min](https://github.com/elexis/elexis.github.io/assets/1553397/b529d553-8f2a-49ab-88b3-fe4f9c68b72c)

5min: ![Terminzeitraster_5min](https://github.com/elexis/elexis.github.io/assets/1553397/5ddcb3af-dfb7-4a81-b4de-a566541e18cb)

2. Falls Sie bereits bei der Erstellung des Termines einen Patienten gewählt haben, wird dieser in den neuen Termin übernommen. Sie können den Termin jedem beliebigen Kontakt zuordnen oder auch bloss einen Freitext erfassen (wenn Sie z.B. den Namen des Patienten nicht genau verstanden haben).

3. Wählen Sie einen Termintyp und Status.

4. Geben Sie einen Grund ein.

Aufgrund der Einstellungen zu Termintyp und-status wird der festgelegte Termin auch entsprechend farblich markiert. Bei Bedarf kann der Termin auch einem anderen Bereich zugeordnet werden.

Über die Schaltfläche "Einsetzten" wird der Termin in der Agenda eingetragen und Sie können bei Bedarf weitere Termine erfassen. 

5. Mit einem Klick auf "ok" wird der Termin gespeichert und zusätzlich schliessen Sie das Fenster und kehren zur vorher gewählten View zurück.

### Termin ändern/löschen

Um einen Termin zu ändern oder zu löschen, verwenden Sie das Kontextmenü. Klicken Sie mit der rechten Maustaste auf den Termin und nehmen Sie die gewünschte Änderung vor. Sie können den Termin auch durch Doppelklick öffnen.

![Termin_Rechtemausmenü](https://github.com/elexis/elexis.github.io/assets/1553397/8770ddba-5152-4309-8bc4-9e09e813ca9d)

Sie können per Mausklick den Status, eine Verkürzung oder Verlängerung beeinflussen. Ebenfalls lässt sich ein Termin mit einem Klick löschen.

Über den Menüpunkt "Termin Ändern" öffnet sich wiederum das Fenster mit den detaillierten Angaben zum gewählten Termin. Hier können Sie alle gewünschten Änderungen ebenfalls vornehmen und mit der Schaltfläche "ok" übernehmen.

# Abo Management

In der Abo Mangagement Perspektive gibt es voreingestellt 3 Views.

Account = Lizenzangaben

Rechnugen = Übersicht der Abonnementsrechnungen

Service Abo = Pluginliste
![Abomanagement_Perspektive](https://github.com/elexis/elexis.github.io/assets/1553397/eb04787f-bb72-42de-9b1a-aceed469a350)

## View Account
In der View "Account" finden Sie die Angaben zu Ihrer Lizenz und die Unternehmensdaten.

## View Rechnungen

Die Abonnementsrechnungen werden elektronisch übermittelt. 

In der Rechnungsview können Sie über Doppelklick die Rechnung öffnen und ggf. ausdrucken.

### Rechnungsinformationen

In der Beschreibung sehen Sie das Plugin, welches verrechnet wurde inkl. der Angabe, wie lange das Plugin bereits genutzt wird. Befindet sich das Plugin noch in der Testphase (erste 30 Tage), wird das auf der Rechnung entsprechend dargestellt. Die Menge stellt die Anzahl der Elexis-nutzenden Ärzte dar. Gemäss unserem Rabattmodell: 

### Anzahl Mandanten (Faktor)

| Anzahl    | Rabatt | Total | 
| -------- | ------- | ----- |
| 1. Arzt  | 0%      | 100%  |
| 2. Arzt  | 30%      | 170%  |
| 3. Arzt  | 40%      | 230%  |
| 4. Arzt  | 40%      | 270%  |
| 5. Arzt  | 50%      | 280%  |
| ab 5. Arzt  | 50%      | 330%  |

Sollte die Anzahl der Ärzte nicht stimmen, bitten wir Sie dies im [https://wfe.medelexis.ch/wfe/wfe Webfrontend] zu ändern und uns kurz zu benachrichtigen.

### Überweisungsinformationen

Die Überweisungsinformationen finden Sie am Ender der Rechnung.

## View Service Abo

In der Service Abo View finden Sie alle erhältlichen Plugins. Die Plugins sind nach Thema in verschiedenen Ordnern gruppiert.


In der ersten Spalte finden Sie immer den Namen des Plugins. Darauf folgen die Spalten Preis und Lizenz. In der Lizenz-Spalte ist ersichtlich ob das Plugin fix abonniert (grün), noch in der Testphase (gelb + Test bis 02.01.17) oder gekündigt ist (Gekündigt per 01.01.17).


Im unteren Teil des Service Abos finden Sie die Service Infos, dort werden die Plugins kurz beschrieben.

![View_Service_Abo](https://github.com/elexis/elexis.github.io/assets/1553397/15702fd0-7f55-4b65-9d48-d5fc4a0e78c3)

### Plugin abonnieren

Um ein neues Plugin hinzuzufügen gehen Sie in das Service Abo und suchen das entsprechende Plugin, über das Suchfenster im oberen Teil der View oder über das Durchschauen der einzelnen Kategorien.


Haben Sie das entsprechende Plugin gefunden, setzten Sie in das Kästchen vor dem Pluginnamen ein Häckchen. Unten Rechts klicken Sie auf "Änderungen übernehmen". Das Plugin wird dann bei einem Neustart installiert.


Mit der Neuinstallation eines Plugins, haben Sie 30 Tage eine gratis Testphase. Während dieser Zeit können Sie das Plugin ausprobieren und testen. Wenn Sie das Plugin innerhalb dieser Zeit nicht mehr wollen, können Sie es deinstallieren ohne Kosten.

Wird das Plugin innerhalb der Testphase nicht gekündigt, wird es am Ende der Testphase automatisch auf "abboniert" umgestellt und ist ab diesem Zeitpunkt kostenpflichtig.

### Plugin deinstallieren/künden

Um ein Plugin zu deinstallieren, müssen Sie das Häckchen vor dem Pluginnamen entfernen. Nach der Kündigung eines Plugins können Sie dieses noch bis Ende Jahr weiterverwenden, da Sie ja für das ganze Jahr im Voraus zahlen.

Ein Plugin, das Sie bereits einmal gekündigt haben, können Sie selber nicht wieder installieren. Wird das Plugin wieder benötigt müssen Sie sich an die Medelexis wenden.

### Icons

* Mit dem blauen Pfeil sucht das Elexis nach Aktualisierungen. 

* Die Kugel bezieht die aktuelle Lizenzdatei neu vom Server, Usernamen und Passwort werden dabei abgefragt.


# Abrechnung

Über die Noten gelangt man in die Abrechnungsübersicht.

![Rechnung_öffnen_Icon](https://github.com/elexis/elexis.github.io/assets/1553397/91792d6d-7e31-4209-a1f9-1f6b8e070c3c)

## Konsultationen zum Verrechnen

Diese View dient dazu, diejenigen Konsultationen auszuwählen, von welchen eine Rechnung erstellt werden soll. Es werden dabei nur die Konsultationen des aktuellen Mandanten angezeigt (je nach Berechtigung).

![Konsultationen_zum_Verrechnen](https://github.com/elexis/elexis.github.io/assets/1553397/aa8526b0-cd6a-4209-b3aa-a137d80ae10a)

::(1)	Links werden alle offenen Behandlungen angezeigt.

::(2)	Rechts werden die ausgewählten Behandlungen nochmals zur Kontrolle angezeigt, bevor sie als Rechnung erstellt werden.

Die Behandlungen können von der linken Seite hinüber gezogen werden mit Drag&Drop oder auf der rechten Seite (1) im Rechnungs-Vorschlag über ein Kriterien-Menü automatisch ausgewählt werden.

* Wird der Patientenname in die Auswahl gezogen, werden dadurch alle Konsultationen aller Fälle zur Abrechnung markiert.
* Ziehen Sie die Fälle in die Liste, werden alle Konsultationen des gewählten Falles zur Abrechung markiert.
* Wenn nur einzelne Konsultationen herübergezogen werden, werden auch nur diese Konsultationen vorgemerkt.


Sie können nachträglich weitere Elemente zufügen, oder Sie können mit Rechtsklick auf ein Element, dieses entfernen oder Sie können die ganze Auswahl wieder löschen. Zu diesem Zeitpunkt sind noch keinerlei Änderungen der Daten erfolgt.


Wenn Sie die Auswahl fertig erstellt haben, können Sie auf "Rechnungen erstellen" klicken (1), dann werden Rechnungen für alle in der Auswahl befindlichen Elemente erstellt. Dabei werden immer alle Konsultationen, die zu einem Fall gehören, zusammengefasst. Wenn von einem Patienten also mehrere Fälle in der Auswahl sind, werden auch mehrere Rechnungen erstellt. 

![Rechnung_erstellen_Icon](https://github.com/elexis/elexis.github.io/assets/1553397/1bb66ea4-7550-4438-a013-57d0966b4234)

**Automatischer Rechnungsvorschlag**

Die Einstellungen für einen automatischen Rechnungsvorschlag lassen sich über den Zauberstab öffnen.

![Behandlungen_zum_Verrechnen_automatisch_auswählen](https://github.com/elexis/elexis.github.io/assets/1553397/70b8da50-4804-4232-b68d-01723d2155cb)

In nachfolgendem Einstellungsfenster, können verschiedene Kriterie ausgewählt werden.

![Rechnung_erstellen_Automatik](https://github.com/elexis/elexis.github.io/assets/1553397/af387abd-4a66-4bf0-b629-a43375fbdf9c)

* **Fälle vorschlagen, die zum Abrechnen vorgemerk sind:**
: Wenn Sie diese Checkbox anklicken werden die Konsultationen jener Fälle ausgewählt, bei denen Sie ein Abrechnungsdatum im Fall-Detail spezifiziert hatten.
* **Behandlungsserien vorschlagen, welche angefangen haben vor...:**
: Damit werden sämtliche unverrechneten Konsultationen eines Falls (bis heute) ausgewählt, sofern mindestens eine der Konsultationen vor dem Stichtag stattgefunden hat.
* **Behandlungsserien vorschlagen, die geendet haben vor...:**
: Sämtliche unverrechneten Konsultationen eines Falles werden ausgewählt, sofern die letzte Konsultation vor dem Stichtag stattgefunden hat.
* **Behandlungsserien vorschlagen, deren Betrag höher ist als...:**
: Konsultationen eines Falles,  deren Gesamtbetrag höher als der genannte Grenzwert ist, werden ausgewählt.
* **Behandlungsserien des vergangenen Quartals vorschlagen:**
: Hierbei wird das letzte Kalenderquartal abgerechnet. Es gelten also die Stichtage 31.3., 30.6, 30.9. und 31.12.
* **Konsultationen vorschlagen, von...:**
: Konsultationen in diesem Zeitraum werden vorgeschlagen.
* **Behandlungsserien vorschlagen, vom Abrechnungssystem...:**
: Alle Konsultationen des gewählten Abrechnungssystems werden angezeigt.

Alle diese Punkte werden kombiniert. Das heisst es müssen alle gewählten Kriterien zu treffen.

Je nach Auswahl erscheinen die gewünschten Patienten.

Mit den beiden "Pfeilen" wird die Liste aktualisiert.

![Aktualisierungs_Icon](https://github.com/elexis/elexis.github.io/assets/1553397/728683e1-6d7a-4f2e-8d93-07be9c7ec8bf)

Mit dem "Drucker-Symbol" kann eine Liste mit den Patienten im Rechnungs-Vorschlag gedruckt werden.

![Drucker-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/e6fe02c2-b3eb-4f48-99f5-382d8c415a62)

Mit dem "grünen Minus" kann die gesamte Liste gelöscht werden.

![Rechnungs_Vorschlag_Liste_löschen_Icon](https://github.com/elexis/elexis.github.io/assets/1553397/7f2bfe31-51be-4c34-9365-2cd931216e99)

Mit dem "Rechnung erstellen Icon" (1) werden die Rechnungen auf Fehler geprüft und bei Korrektheit in die Rechnungsliste verschoben. 

![Rechnung_erstellen_Icon](https://github.com/elexis/elexis.github.io/assets/1553397/ab666679-c10a-4edf-b07f-aad3a704f28e)

Bei Fehlern erscheint eine Fehlermeldung (2)

![Fehlerhafte_Falldefinition](https://github.com/elexis/elexis.github.io/assets/1553397/83f524c1-c3c7-4ac5-9b7f-3e1c1e9e4374)

## Rechnungsliste

In dieser View sehen Sie alle erstellten Rechnungen. 

**Rechnungsstatus**

In der Rechnungsliste kann der Status (1) ausgewählt werden.

![Rechnungsliste_Status](https://github.com/elexis/elexis.github.io/assets/1553397/23dc9338-b6db-493e-a018-01c8dab59980)

* **Alle**
: Zeigt alle Rechnungen egal welchen Status sie haben.
* **Offen**
: Unmittelbar nach dem Erstellen.
* **Offen und gedruckt**
: Die Rechnung wurde mindestens einmal ausgegeben (über den Drucker oder eine andere Exportmethode). Ab diesem Zeitpunkt beginnt die Zahlungsfrist zu laufen. (Elexis kann allerdings nicht feststellen, ob beispielsweise der Drucker die Rechnung nicht korrekt ausgedruckt hat, oder ob sie nicht abgeschickt wurde. Deshalb liegt in diesem Punkt eine potentielle Fehlerquelle).
* **Teilweise bezahlt**
: Es ist (mindestens) eine Zahlung eingebucht, welche aber nicht den ganzen Rechnungsbetrag abdeckt.
* **Bezahlt**
: Der Rechnungsbetrag wurde (in einer oder mehreren Buchungen) vollständig bezahlt.
* **Zuviel bezahlt**
: Auch das kommt vor.
* **Zahlungserinnerung**
: Die Zahlungserinnerung wurde erstellt, aber noch nicht ausgedruckt.
* **ZE gedruckt**
: Die Zahlungserinnerung wurde ausgedruckt.
* **2. Mahnung, 2. M. gedruckt, 3. Mahnung, 3. M. gedruckt**
: Wie bei der Zahlungserinnerung.
* **In Betreibung**
: Genau das.
* **Teilverlust**
: Ein Teil des Rechnungsbetrages wird abgeschrieben (Im Gegensatz zu Teilweise bezahlt rechnen Sie hier nicht mehr mit einer weiteren Zahlung)
* **Totalverlust**
: Der Rechnungsbetrag wird komplett abgeschrieben.
* **Storniert**
: Eine einmal erstellte Rechnung kann nicht mehr gelöscht werden. Das muss so sein, weil sonst die Situation möglich wäre, dass jemand eine nicht mehr existierende Rechnung reklamiert, oder dass Rückfragen zu einer inexistenten Rechnung kämen. Wenn eine Rechnung aus irgendeinem Grund ungültig ist (Fehler, Erlassen des Betrags etc.), dann muss sie stattdessen storniert werden. Stornieren hat in allen praktischen Belangen denselben Effekt wie löschen, ausser, dass die Rechnungsnummer vergeben bleibt und dass die Rechnung später wieder betrachtet werden kann.
* **Fehlerhaft**
: Wenn ein Rechnungsausgabemodul feststellt, dass eine Rechnung fehlerhaft ist (beispielsweise könnte das TrustX-Modul monieren, dass nicht alle EAN-Nummern angegeben sind), dann erhält die betreffende Rechnung den Status fehlerhaft und kann so korrigiert werden.
* **zu drucken**
: Diese Einstellung findet alle Rechnungen, die offen, aber noch nicht gedruckt sind (also auch ungedruckte Mahnungen etc.)
* **ausstehend**
: Zusammenfassung aller "offen und gedruckt", "ZE gedruckt", "2.Mahnung gedruckt", "3. Mahnung gedruckt", "Teilweise bezahlt" und "In Betreibung". Also alle Rechnungen, von denen noch Zahlungen erwartet werden.
* **Mahnstopp**
: Genau das.
* **abgeschrieben**
: Abgeschriebene Rechnungen.
* **zurückgewiesen**
: Hier finden Sie Rechnungen die von z.B. Medidata zurückgewiesen wurden.

* Die Rechnungsliste kann nach bestimmten Kriterien selektiert werden. Um die Liste mit den geänderten Optionen neu einzulesen, klicken Sie jeweils auf das "Aktualisierungs-Icon" ![Reset-Knopf](https://github.com/elexis/elexis.github.io/assets/1553397/4ad3dbf0-cce7-4e2c-8041-f5bb4a3d2b36)
. Um die Rechnungen mit einem bestimmten Status anzuzeigen, wählen Sie diesen Status in der Combox links oben aus (1).

* Um nur die Rechnungen eines bestimmten Patienten anzuzeigen, klicken Sie auf die blaue Schrift Patient. Es öffnet sich die bekannte Kontaktauswahl-Dialogbox. Wählen Sie dort einen Patienten aus und klicken Sie ok, oder klicken Sie auf Abbrechen, um wieder alle Patienten anzuzeigen.

* Unter Abrechnungssytem können Sie die Rechnungen nach dem gewünschten System filtern (2).

* Um nur eine bestimmte Rechnungsnummer auszuwählen, geben Sie diese Nummer im Feld Rn-Nummer ein und drücken die Eingabetaste oder klicken ‘neu einlesen’.

* Um Rechnungen mit einem bestimmten Betrag zu suchen (z.B. um eine unklare Zahlung zuzuordnen), geben Sie den Betrag ein und drücken die Eingabetaste.

![Rechnungsliste_Abrechnungssystem](https://github.com/elexis/elexis.github.io/assets/1553397/d87bedfd-57f5-4337-b22e-e0ac4dcc2fb3)

Wenn Sie auf das "Filter-Symbol"
![Filter-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/38eb082c-f9ed-43f7-a5c0-b5191451ae54)
klicken, erhalten Sie weitere Darstellungsoptionen.

* Die Felder Betrag von/bis dienen dazu, Rechnungen mit einem bestimmten Betrag auszufiltern. Sie können auch nur eins der beiden Felder eingeben, damit wird das Andere zur offenen Grenze.
* Die Felder Rechnungsdatum von und Rechnungsdatum bis dienen dazu, nur Rechnungen auszuwählen, welche zwischen diesen Daten erstellt wurden.
* Im Unterschied dazu dienen die Felder Statusdatum von/bis dazu, Rechnungen auszufiltern, deren letzte Statusänderung zwischen den genannten Daten lag. Auch hier können Sie jeweils nur eins der beiden Daten eingeben und das Andere offen lassen.

Wenn Sie den Dialog mit OK verlassen, wird die Liste anhand Ihrer Kriterien neu eingelesen. Solange der Filter-Knopf eingerastet ist, sind alle folgenden Einlese-Operationen mit dem Filter UND-Verknüpft. Wenn Sie also beispielsweise Statusdatum bis 30.10.2007 gefiltert haben, und dann das Statusfeld auf "2. Mahnung gedruckt" setzen und neu einlesen, dann werden Ihnen alle Rechnungen angezeigt, welche vor dem 30.10.2007 auf den Status "2. Mahnung gedruckt" gesetzt wurden. Unten sehen Sie jeweils die Zahl der mit diesen Kriterien vorhandenen Rechnungen, sowie die Summen.

![Rechnungsliste-Filter](https://github.com/elexis/elexis.github.io/assets/1553397/4dd98422-ae84-499d-bc7c-a9f99c03514e)

Mit dem "Zauberstab-Symbol" ![Zauberstab-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/7cef5611-c054-429f-8070-a93c3ea51d6f)
können Sie einen automatischen Mahnlauf starten.

Diese wählt Rechnungen anhand der im unten rechts angezeigten Feld aus, erhöht die Mahnstufe, fügt wie gewünscht Gebühren zu und fasst diese Rechnungen als zu drucken zusammen. 


Im "Dropdown" ![Dropdown-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/53e15326-885b-436d-8cc5-bb036d82fc82)
finden Sie folgende Optionen:

* **Alle expandieren und Alle einklappen**
: Öffnet bzw. schliesst alle angezeigten Einträge.
* **Liste drucken**
: Dies druckt eine Liste aller im Moment in der Anzeige markierten Patienten bzw. Rechnungen. Hierzu muss eine System-Druckvorlage namens "Liste" vorhanden sein, die ein Platzhalter [Liste] enthält.

Mit Rechtsklick auf eine Rechnung, haben Sie folgende Möglichkeiten:

* **Ausgeben**
: Die Rechnung einzeln ausgeben (s. unten).
* **Buchung/Zahlung hinzufügen**
: Hier können Sie manuell Buchungen eingeben, z.B. wenn eine Barzahlung oder Anzahlung erfolgt ist. (Normalerweise erfolgen Buchungen via ESR automatisch).
* **Gebühr zuschlagen**
: Manuell z.B. Mahngebühr zufügen.
* **Mahnstufe erhöhen**
: Hierdurch wird die Mahnstufe jeweils um eins erhöht bis max. Dritte Mahnung.
* **Status ändern**
: Hier kann der Rechnungsstatus manuell geändert werden. Die meisten Statusänderungen erkennt Elexis automatisch. So werden z.B. beim Einlesen einer ESR-Datei von der Bank alle bezahlten Rechnungen automatisch auf bezahlt gesetzt etc. Manche Statusänderungen können aber nur manuell gemacht werden. Zum Beispiel kann Elexis den Unterschied zwischen Teilweise bezahlt und Teilverlust nicht automatisch erkennen, weil dies ja eine bewusste Entscheidung des Gläubigers ist. Dasselbe gilt für In Betreibung und Totalverlust. Von diesen Fällen abgesehen, sollten Sie aber vorsichtig sein mit manuellen Statusänderungen, da hierbei beispielsweise keine Buchungskorrekturen erfolgen.
* **Stornieren**
: Damit wird die markierte Rechnung storniert. Man hat dabei die Möglichkeit, Behandlungen wieder freizugeben (z.B. wenn die Rechnung fehlerhaft war und neu erstellt werden soll), oder blockiert zu lassen (Wenn diese Behandlungen definitiv nicht verrechnet werden sollen).

**Rechnungen ausgeben**

Mit dem „ausgewählte Rechnungen ausgeben Icon“(1) werden alle markierten Rechnungen ausgegeben. Es wird nicht die ganze Liste ausgegeben, sondern nur die markierten Rechnungen! Markieren können Sie die Rechnungen mit: Ctrl + A (alle), Ctrl + anklicken (mehrere gewünschte), Shift + anklicken (von markierter bis letzt angeklickte Rechnung).

![Rechnung_ausgeben_Icon](https://github.com/elexis/elexis.github.io/assets/1553397/ff3455bb-e666-4681-9a02-c5305a35c739)

Die möglichen Ziele der Rechnungsausgabe hängt von den installierten Abrechnungs-Plugins ab. Es kann zum Beispiel ein Drucker sein, der Tarmed-Rechnungen ausdruckt. Oder Schnittstellen zu Medidata, Ärztekasse, Curabill, ect.

![Rechnung_Ausgabeziel](https://github.com/elexis/elexis.github.io/assets/1553397/754fbc34-e809-4ce0-9124-03e637fb21fa)

## View-Rechnungskorrektur
### Rechnungskorrektur


Über das Notensymbol gelangt man in die Abrechnungsübersicht.

![Rechnung_öffnen_Icon](https://github.com/elexis/elexis.github.io/assets/1553397/f4feeb1b-d999-465b-91df-5f37581f8c39)

</br></br>

Wählen Sie in der Rechnungsliste die zu bearbeitende Rechnung aus(1).

![5_Rechnungskorrektur_2](https://github.com/elexis/elexis.github.io/assets/1553397/ce4bd65f-bad0-4bc3-8314-d06b63ee7d86)

</br></br>

Wechseln Sie in die View Rechnungskorrektur(2).

![6_Rechnungskorrektur](https://github.com/elexis/elexis.github.io/assets/1553397/5b6b7912-e57d-44c4-881e-f5aba1482e4d)

</br></br>
In den Rechnungsangaben kann man die Details der Rechnung einsehen.

![7_Rechnungsangaben_2](https://github.com/elexis/elexis.github.io/assets/1553397/5780bd27-d6ea-419f-a599-766186e4ee5c)
</br></br>

### Fallkorrektur


In den Fallangaben kann man die Abrechnungsmethode (1), die Bezeichnung (2), den Grund für die Versicherung (3), Start- und Enddatum dieses Falls (4), Rechnungsempfänger (5), Kostenträger (6), die Versicherungs- , Unfallnummer (7) und die bereits erfassten Daten (8) bearbeitet werden.

![6_Fall_2](https://github.com/elexis/elexis.github.io/assets/1553397/c68f4e07-1473-4cb8-a800-2b53070769b0)

Achtung beim Ändern der Abrechnungsmethode kann es zu Fehler in der Konsultation kommen. Nach dem Bearbeiten, Konsultation überprüfen.

![7_bezeichnung_2](https://github.com/elexis/elexis.github.io/assets/1553397/563b325c-f43f-4f99-94f4-2f75ed35b794)

Die Bezeichnung kann manuell bearbeitet werden.

![8_GrundfürVersicherung](https://github.com/elexis/elexis.github.io/assets/1553397/7c63439c-fd26-450f-8820-d9effd46966b)

Der Grund für die Versicherung kann in diesem Feld angepasst werden.

![120px-9_Start_Enddatum](https://github.com/elexis/elexis.github.io/assets/1553397/ec9998cf-044a-4031-8294-45cdcd461f4d)

Start- und Enddatum können mithilfe der Kalender Einblendung, eingetragen werden.

Mit einem Klick auf die Blau eingefärbten Rechnungsempfänger oder Kostenträger erschient die Suchfunktion der Kundenkartei.

Im Abschnitt Bezeichnung, kann der gewünschte Kontakt gesucht werden.
Dies entscheidet auch, ob eine Tier Garant oder eine Tier Payant Abrechnung erstellt wird.

![10_Rechnungsemf_Kostentr](https://github.com/elexis/elexis.github.io/assets/1553397/7eb8884e-315d-404c-8b3d-81d5bc960ea5)

TG --> Rechnungsempfänger ist der Patient, Kostenträger die Krankenkasse/ Versicherung

TP --> Die Krankenkasse/ Versicherung ist Rechnungsempfänger und Kostenträger

![11_Garant_2](https://github.com/elexis/elexis.github.io/assets/1553397/b47f1357-33ac-4bac-968c-463a8410d6fe)

Die Vericherungs-, Unfallnummer kann manuell geändert werden.

![12_Versicherungsnummer](https://github.com/elexis/elexis.github.io/assets/1553397/fb3b7c02-1d72-440f-9d62-a5f5930e7537)

Falsch erfasste Daten können mit der Funktion Daten löschen, entfernt werden.

![13_Daten_löschen_2](https://github.com/elexis/elexis.github.io/assets/1553397/3a1faf93-bec8-4153-a6e7-f9a69704c878)

### Konsultation bearbeiten

Hier können bestehende Behandlungsdiagnosen (1), Leistungen (2) und Informationen zur Konsultation bearbeitet werden.

Mit einem Rechtsklick auf die Diagnose kann eine neue Diagnose hinzugefügt werden oder eine bestehende Diagnose gelöst werden.

![14_Diagnose_3](https://github.com/elexis/elexis.github.io/assets/1553397/64d9a972-1d1b-4fed-a20c-6d161388bfff)

Die Leistungen die in der entsprechenden Konsultation gespeichert sind, können durch einen Rechtsklick bearbeitet werden.

![15_Leistungen](https://github.com/elexis/elexis.github.io/assets/1553397/444e07f2-5f00-4346-ad9b-4aeaa6cd5c53)

Hier kann die Stückzahl und der Stückpreis manuell geändert werden oder Leistungen und Artikel hinzugefügt oder entfernt werden.

Das Datum der Konsultation kann über das Kalender Icon geändert werden.![15_Kalendericon](https://github.com/elexis/elexis.github.io/assets/1553397/4d9b0a3a-f69c-46a1-9eae-849fb3ab8c07)


Der Mandant kann über das Benutzer Icon angepasst werden. ![15_mandanticon](https://github.com/elexis/elexis.github.io/assets/1553397/4e297ab2-71b1-4dc2-91d4-877060eab373)


Die Konsultation in einen anderen Fall verschieben. ![15_Fallkopierenicon](https://github.com/elexis/elexis.github.io/assets/1553397/d6ee81f5-436f-4ab4-9f0f-ca895282cad3)

### Korrektur bestätigen oder zurücksetzen


Falls während der Bearbeitung ein Fehler unterlaufen ist oder falsch Informationen eingetragen wurden, kann mit der Taste Zurücksetzen, die Informationen die vor der Bearbeitung gespeichert waren, wieder hergestellt werden.

![16_Zurücksetzen](https://github.com/elexis/elexis.github.io/assets/1553397/ddbb1a4f-08d5-469b-a57d-f727bddb339d)

Wenn Sie alle Informationen korrigiert haben, wird mit dem Befehl Rechnungskorrektur starten eine Auflistung erscheinen, mit den einzelnen Arbeitsschritten, die zur Korrektur benötigt werden, aufgelistet.

![17_Rechnungskorrektur_starten](https://github.com/elexis/elexis.github.io/assets/1553397/a5a5eee1-e55d-4b84-8274-a6c2426b3c3a)

Mit Rechnungskorrektur durchführen wird der Prozess in Gang gesetzt.


![18_Rechnungskorrekturdurchführen_2](https://github.com/elexis/elexis.github.io/assets/1553397/cc1bdee3-84d2-4fef-b94d-63be62da0022)

Nach Vollendung der Korrektur werden die Erfolgreich ausgeführten Positionen grün eingefärbt und in der Ausgabe erschient ein Auflistung, was erledigt wurde.

![19_Fertigstellen](https://github.com/elexis/elexis.github.io/assets/1553397/5c817802-5da5-433a-89b9-9cdeacc24ecf)

## Konto-View

In dieser View sehen Sie alle Kontobewegungen eines bestimmten Patienten. Rechnungen werden als negative, Zahlungen und Storno als positive Buchungen erfasst, so dass Sie einfach über mehrere Rechnungen und Zahlungen hinweg erkennen können, wo Sie finanziell mit dem betreffenden Klienten stehen.

![View-Konto](https://github.com/elexis/elexis.github.io/assets/1553397/d5be35a1-8685-48b7-8723-f933684a5bf0)

Mit dem "neue Zeile-Symbol" ![Neue_Zeile-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/138466e8-b3d1-4e1e-91be-51d21d8aa7df)
 können Sie eine manuelle Buchung eintragen.

![Manuelle_Buchung_einfügen](https://github.com/elexis/elexis.github.io/assets/1553397/e8c53c67-1405-4671-ae87-4ee77b95ed74)

## Konto-Liste

Diese Liste zeigt alle Kontobewegungen insgesamt an.

## ESR-View

Diese View wird verwendet für das Einlesen von ESR-Dateien. 

![ESR-View](https://github.com/elexis/elexis.github.io/assets/1553397/64e4b8bf-42ac-4a61-acd6-a83bc77cd50d)

Ihre Bank wird Ihnen, wenn Sie die entsprechende Vereinbarung unterzeichnet haben, ESR-Dateien zum Abholen per Internet bereitstellen. Diese ESR-Dateien enthalten die Zahlungseingänge zu Ihren Rechnungen. Elexis kann die ESR-Dateien einlesen und die bezahlten Beträge automatisch den entsprechenden Rechnungen gutschreiben.


Mit dem "Import-Symbol" ![Import-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/ff50ad84-6996-4ca4-a6ee-059aaac0b079)
werden die ESR-Dateien eingelesen.

Wenn Sie ESR-Dateien eingelesen haben, sehen Sie in dieser View eine Auflistung. Sie sehen wann die Datei eingelesen wurde, die Rechnungs-Nummer, den Betrag, den Patienten, etc.


Oben rechts können Sie den Zeitraum einstellen, falls Sie eine bestimmte Datei suchen.

## Medidata

Für das Verschicken von Rechnungen an [https://www.medidata.ch Medidata] gibt es zwei Plugins:

* Das offene, von Netzkonzept GmbH publizierte [Medidata Plugin](https://github.com/elexis/elexis-3-base/blob/master/bundles/at.medevit.ch.artikelstamm.elexis.common/whatisit.textile)
* Das proprietäre von der Medelexis At.medevit.elexis.medidata.feature.feature.group

Um Rechnungen an die Medidata verschicken zu können, muss jede Praxis von Medidata eine Lizenz bekommen.

## Curabill

Curabill ist ein Plugin für den elektronischen Austausch von Rechnungen über die Curabill Kommunikationsplattform.

Eine Anleitung für die Installation und Funktionen dieses Plugins finden Sie hier unter [https://wiki.elexis.info/At.medevit.elexis.curabill.feature.feature.group At.medevit.elexis.curabill.feature.feature.group].

# Adressen

In den Adressen sind sämtliche Kontakte gespeichert. Ein Kontakt ist jede Person oder jede Organisation, welche in irgendeiner Beziehung zu unserer Praxis steht. Das sind beispielsweise Patienten, Kollegen, Spitäler, Versicherungen, Labors, Lieferanten usw.

Es gibt verschiedene Suchfelder um nach bestimmten Kontakten zu suchen: Kürzel, Name oder Adresse. 

![Adressen_Perspektive](https://github.com/elexis/elexis.github.io/assets/1553397/b2694a46-5954-419c-b77d-b9036dd6bc40)

Mit dem "Drucker-Symbol" ![Drucker-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/2fd66785-3810-46c1-9a4d-acc33efc364c)
werden die markierten Kontakte in einer Tabelle gedruckt. Dasselbe kann auch über das "Dropdown" ![Dropdown-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/ad6faf66-e6d3-4af9-9d4e-a94220f16eec)
 gemacht werden.

Mit dem "grünen Plus" ![Grünes_Plus](https://github.com/elexis/elexis.github.io/assets/1553397/01261545-0ff4-4aad-903f-5bda51768c24)
wird ein neuer Kontakt erstellt.

## Neuen Kontakt erstellen

Um einen neuen Kontakt zu erstellen, geben Sie in die Suchfelder den Namen ein. Anschliessend klicken Sie auf das "grüne Plus" ![Grünes_Plus](https://github.com/elexis/elexis.github.io/assets/1553397/904984ac-aa93-4c6c-b120-f1805e8ca7d2)
 und ergänzen die Kontaktdaten.

**Wichtig:** In der ersten Zeile muss angegeben werden, was erfasst wird: Patient, Anwender, Labor, usw.

![Kontakt_erfassen](https://github.com/elexis/elexis.github.io/assets/1553397/99924588-654e-4dd0-a5b9-f6964a57e9d0)

## Kontakt-Detail

Ist ein Kontakt angewählt, erscheinen im unteren Teil der Perspektive die genauen Angaben, die dort auch verändert werden können. 

* In den Checkboxen der obersten Zeile können Sie den Typ des betreffenden Kontakts festlegen. Beachten Sie, dass ein Kontakt auch mehrere Typen haben kann (Beispielsweise kann jemand Anwender und auch Patient sein). Hingegen kann ein Kontakt natürlich nur entweder eine Organisation oder aber eine Person sein. Achten Sie darauf, dies und bei Personen auch das Geschlecht (m oder w) korrekt zu erfassen, da Textformatvorlagen diese Informationen auswerten, um die korrekten Formulierungen auszuwählen.


* Das Feld "Kürzel/ID" enthält bei Patienten die Patientennummer und sollte daher nicht geändert werden. Bei anderen Kontakten kann es sinnvoll sein, hier ein Kürzel zum schnellen auffinden einzusetzen. Beispielsweise könnten Krankenkassen mit der Präfix "kk" eingetragen werden. So wäre die Swica Schaffhausen als kkSwicaSH gespeichert.


* Das Feld "Externe ID" dient dazu eine im Prinzip beliebig grosse Anzahl von extern vergebenen Identifikationen (XID) festzuhalten. Durch Klick auf das blaue "Externe ID" öffnet sich ein Dialog in dem alle eingetragenen XID’s dargestellt werden. Beispiele für XID’s sind etwa EAN, BAG-Nummer, Sozialversicherungsnummer/AHV-Nummer etc.

![Adressen_extIDs](https://github.com/elexis/elexis.github.io/assets/1553397/3d34ed78-335d-4825-b07f-3422aae2106c)

* In der untersten Zeile steht die Postanschrift des betreffenden Kontakts. Dies ist die Adresse, wie sie beispielsweise im Adressfeld von Briefen oder Rechnungen oder auf Adressetiketten erscheinen soll. Mit Klick auf das blaue Wort Anschrift öffnet sich die Anschrifteingabe-Dialogbox ,wo Sie beliebigen Text eingeben können. (Klick auf den Button Postanschrift erstellt eine Standard-Anschrift aus den vorhandenen Adressangaben)

Mit dem Briefumschlag-Symbol rechts können Sie eine Adressetikette für den betreffenden Kontakt ausdrucken.

## Tel.Search

Dieses Plugin bietet die Möglichkeit direkt über Elexis auf einen Telefonbuch Service zuzugreifen und nach Personen und/oder Firmen, Adressen, etc. zu suchen.

Eine Anleitung dazu finden Sie hier unter: [https://wiki.elexis.info/At.medevit.elexis.tel.search.feature.feature.group At.medevit.elexis.tel.search.feature.feature.group]

# Archie Statistiken

In der Archie Perspektive können diverse Statistiken gemacht werden. Je nach Plugin stehen Ihnen mehr oder weniger Statistiken zur Verfügung. Im Abo Managment finden Sie die verschiedenen Plugins unter "Statistik".


In den nachfolgenden Links finden Sie zwei Plugins mit ähnlichen Statistiken zur Erklärung der Archie Perspektive:

* [https://wiki.elexis.info/Ch.elexis.buchhaltung.basis.feature.feature.group https://wiki.elexis.info/Ch.elexis.buchhaltung.basis.feature.feature.group]

* [https://wiki.elexis.info/At.medevit.medelexis.buchhaltung https://wiki.elexis.info/At.medevit.medelexis.buchhaltung]

# Artikel

Alles was eingekauft, gelagert, abgegeben oder rezeptiert werden kann, ist ein Artikel. Artikel sind in Klassen organisiert, beispielsweise Artikelstamm oder MiGeL. Elexis kann jeden Artikel, den es kennt, als Lagerartikel aufnehmen. Als Lagerartikel zählen die Medikamente, die in den Eigenschaften einen Min., Max. und aktuellen Lagerbestand notiert haben.

## Artikelstamm

Der Artikelstamm erlaubt es auf einfache Art, anhand der in der Schweiz öffentlich zugänglichen Daten für Medikamente, alle zugelassenen Medikamente, MiGel und einige andere Produkte in Elexis einzubinden und verrechnen zu können.

Genaueres finden Sie unter [at.medevit.ch.artikelstamm](https://github.com/elexis/elexis-3-base/blob/master/bundles/at.medevit.ch.artikelstamm/readme.md)

## Eigenartikel

### Elexisversion 3.1

Eigenartikel sind Artikel die Sie selber erstellen können, z.B Gehstöcke.

Neue Eigenartikel können Sie in der "Artikel-Perspektive" erstellen.

![Reiter_Eigenartikel](https://github.com/elexis/elexis.github.io/assets/1553397/18f48da7-79f5-40ae-9f54-653369201fd2)

Geben Sie dafür im Reiter "Eigenartikel" einen (frei wählbaren, aber eindeutigen) Namen für diesen Artikel ein und klicken Sie anschliessend auf "Neu erstellen" am unteren Rand der Liste. Auf der rechten Seite können Sie noch die Preise, die Lagerhaltung und den Liferanten eingeben.

### Elexisversion 3.2

Ab Elexisversion 3.2 sieht die Erfassung der Eigenartikel etwas anders aus.

![Reiter_Eigenartikel_3 2](https://github.com/elexis/elexis.github.io/assets/1553397/eee9d6a2-6dd6-4b08-8d90-7ddc8b3a174b)

In der Artikel Perspektive im Reiter "Eigenartikel" können mit dem "grünen Plus" ![Grünes_Plus](https://github.com/elexis/elexis.github.io/assets/1553397/f46055dd-3065-436a-b789-27cfe6a64f61)
 die Artikel erfasst werden. Im Feld Namen können Sie einen Namen eingeben. Neu kann der Produkt-Typ definiert werden. Zudem kann ein ATC Code hinterlegt werden. Im mittleren Teil können Sie wieder die Angaben zum Produkt ausfüllen. Im unteren Teil können Sie den Artikel einem Lager zuweisen (ab 3.2 sind Mehrfachlager möglich), Standardmässig ist das Standardlager ausgewählt.

### Elexisversion 3.4

Mit Version 3.4 wurden die Eigenartikel konzeptionell aufgetrennt. Es gibt nun, analog zum Artikelstamm, Artikel sowie Produkte. Was ist der Unterschied?

**Produkt** 
Ein Produkt ist die Definition eines Artikels. Bspw. Dafalgan 200 mg. Ein Produkt kann in der Medikations-Historie bzw. der Fixmedikation verwendet werden. Man kann als Produkt
beispielsweise auch einen ausländischen Artikel erfassen (siehe weitere Ausführung in Artikel).

**Artikel**
Ein Artikel ist eine real erhältliche Einheit eines Produktes  mit einer Packungsgröße, einer Anzahl Einheiten etc. Zum Beispiel sind die Packungen Dafalgan 200mg 50Stk. Tabletten oder Dafalgan 200mg 25Stk. Tabletten Artikel. 
Artikel als solche sind für einen Schweizer Patienten in einer Apotheke oder über den Arzt erhältlich. Für ein Produkt können also mehrere Artikel existieren. Ein einfaches Beispiel sind hierbei Packungen mit gleichem Inhalt, aber unterschiedlicher beinhalteter Stückzahl. 
Ein Artikel kann ohne ein zugehöriges definitiertes Produkt nicht existieren. Für das o.a. Beispiel mit dem ausländischen Artikel wäre kein Artikel im System anzulegen, da dieses zwar als Produkt referenziert, aber nicht als Artikel verschrieben werden kann (diese konkrete Packung ist ja in der Schweiz nicht erhältlich).

**Bearbeiten von Eigenartikeln**

Eigenartikel können in der Ansicht Artikel/Eigenartikel angelegt,bearbeitet sowie gelöscht werden. 

Bitte beachten Sie, dass dieses Anlegen nun aus zwei Stufen besteht. Um einen Artikel zu erzeugen muss zuerst ein Produkt angelegt werden, welches diesen Artikel definiert.

Auf dieser Ansicht gibt es zwei grundsätzliche Modi die Eigenartikel darzustellen. Entweder nur die ''Artikel'' oder die ''Artikel und Produkte''. Nur die Artikel anzuzeigen macht bspw. bei der Verrechnung Sinn,
da ausschliesslich Artikel verrechnet werden können. Zudem können auch bei der Fixmedikation Artikel (wie bisher) verwendet werden. Es ist also nicht zwingend notwendig im laufenden Betrieb Produkte zu berücksichtigen,
für die Bearbeitung der Eigenartikel sind diese jedoch notwendig.

![EigenartikelKonfiguration](https://github.com/elexis/elexis.github.io/assets/1553397/99de836f-ac63-4c04-b2d5-1f708010867d)]

**ACHTUNG** Wenn Sie auf die Ansicht "Nur Artikel" wechseln, werden alle Einträge, welche nur aus einem Produkt bestehen NICHT angezeigt. Ebenso ist es in dieser Ansicht nicht möglich die Produkte bzw. Artikel zu bearbeiten.

**Wie erzeuge ich einen gültigen verrechenbaren Eigenartikel?**
* Erzeugen Sie ein Produkt (grüner Plus-Knopf)
** Benennen Sie dieses Produkt. Bspw. ''Omas-Hühnersuppe''
** Definieren Sie den Produkt-Typ; in diesem Fall ''Magistralrezeptur''
** Setzen Sie, falls vorhanden, einen ATC Code
* Erzeugen Sie einen Artikel zu diesem Produkt (grüner Knopf - Artikel hinzufügen)
** Setzen Sie einen Verkaufspreis bspw. ''1000''
** Füllen Sie ggf. die anderen zugehörigen Felder ebenfalls aus bspw. Messgrößeneinheit ''Teller'' sowie Stück pro Packung ''1''

Sie können nun den Artikel ''Omas-Hühnersuppe 1 Teller'' als Eigenartikel verrechnen, oder als Medikation verschreiben. Zudem können sie das Produkt ''Omas-Hühnersuppe'' als Medikation verschreiben.

**Verrechnen von Eigenartikeln**

Das Verrechnen von Eigenartikeln läuft wie gewohnt (ist also über Drag-and-Drop oder Doppelklick möglich), wenn als View-Option die "Nur Artikel" Sicht gewählt wurde. 
Wird die Produkt-inkludierende Sicht gewählt muss berücksichtigt werden, dass Produkte keinen Preis haben, und dadurch NICHT in die Verrechnung gezogen werden können.

![EigenartikelArtikelVerrechnen](https://github.com/elexis/elexis.github.io/assets/1553397/4ebd855b-c3d5-4f35-9093-f3f918dedea4)

**Verschreiben von Eigenartikeln**

Die Verschreibung von Eigenartikeln ist an sich unverändert. Es ist sowohl möglich Produkte als auch Artikel zu verschreiben.

## MiGel

Die Mittel- und Gegenständeliste (MiGeL) regelt die Mittel und Gegenstände, die von der obligatorischen Krankenpflegeversicherung (OKP) übernommen werden; dabei handelt es sich um Mittel und Gegenstände, die von den Versicherten selbst oder einer nichtberuflich an der Untersuchung oder Behandlung mitwirkenden Person angewendet werden.

Die Medelexis konvertier von Zeit zu Zeit die Excel Migel-Daten in das von Elexis beherrschte CSV-Format. Siehe https://medelexis.ch/wp-content/uploads/MiGeL2018v2.csv und der Kommentar dazu unter https://medelexis.ch/?p=1445

Die MiGel-Liste kann in der Perspektive "Artikel" im Dropdown ![Dropdown-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/37ec9208-f32c-4de1-a47d-e842029ca43a)
 importiert werden. Dafür benötigen Sie aber die Liste als CSV-Datei.

### Benötigte Anpassungen der vom BAG gelieferten Excel Date

Dieser Schritt ist ''NICHT notwendigt'', wenn man mit einer von Medelexis gelieferten Datei arbeitet.

Das BAG publiziert unter https://www.bag.admin.ch/bag/de/home/themen/versicherungen/krankenversicherung/krankenversicherung-leistungen-tarife/Mittel-und-Gegenstaendeliste.html die Mittel- & Geräteliste.

Dort kann man eine Excel-Liste runterladen. Elexis beherrscht jedoch nur den Import einer CSV-Datei, mit einem geänderten (alten) Kolonnenspezifikation.

Das Runterladen und konvertieren kann unter Linux kann wie folgt erledigt werden, wenn dort wget und gnumeric installiert sind

* <code>wget https://www.bag.admin.ch/dam/bag/de/dokumente/kuv-leistungen/Mittel-%20und%20Gegenst%C3%A4ndeliste/mittel-und-gegenstaendeliste-01042018-excel.xlsx.download.xlsx/Mittel%20und%20Gegenst%C3%A4ndeliste%20vom%2001.04.2018%20in%20Excel-Format%20.xlsx</code>
* <code>ssconvert -S Mittel\ und\ Gegenständeliste\ vom\ 01.04.2018\ in\ Excel-Format\ .xlsx migel_april_2018.csv</code>

Die neu generierte Datei migel_april_2018.csv.0 enthält die deutsche Fassung.
Die neu generierte Datei migel_april_2018.csv.1 enthält die französische Fassung.
Die neu generierte Datei migel_april_2018.csv.2 enthält die italienische Fassung.

Danach muss die gewünschte CSV von Hand bearbeitet werden und mit der Endung ".csv" gespeichert weren.
Die Kolonnen müssen dem erwarteten Wert "Positions Nummer,Bezeichnung,Einheit,Höchstvergütungsbetrag,Kategorie,Unterkategorie" angepasst werde.. Die ab 2018 publizieren Daten des BAG enthalten jedoch Produktegruppe,Kategorie,"1. Unterkategorie","2. Unterkategorie","3. Unterkategorie","4. Unterkategorie","5. Unterkategorie",Positions-Nr.,L,Bezeichnung,Limitation,Menge/Einheit,HVB,"Gültig ab",Revision

## Blöcke

Als weitere Arbeitserleichterung erlaubt Elexis auch, mehrere Leistungscodes, aus ganz unterschiedlichen Codesystemen, zu Blöcken zusammenzufassen, die dann komplett oder teilweise verrechnet werden können.

### Import
um Einlesen gehen Sie wie folgt vor:

* Speichern sie Definition der Blöcke [Tarmed_Blocks_109.txt](https://github.com/elexis/elexis.github.io/files/15218481/Tarmed_Blocks_109.txt)
  in einem lokalen Verzeichnis ab
* Wechseln Sie in die Perspektive Leistungen
* öffnen Sie View ‘Codes’
* Wählen Sie im Drop-Down-Menu "Import" aus
* Wählen Sie die heruntergeladenen Datei aus
* Damit wird der Import ausgelöst
* Aktualisieren Sie die View mit einem Klick auf den blauen Pfeil
* Die neuen Blöcke (z.B. arzt_Berichte (KVG) sollten nun auftauchen

Bitte beachten Sie, dass die Blöcke jeweils (KVG) im Namen enthalten.

* Nach dem Update auf Tarmed 1.0.9 muss für die Abrechnung bei jedem Mandanten eingestellt werden, ob es sich um einen Facharzt oder um einen praktischen Arzt handelt. Gehen Sie dazu wie folgt vor: Wählen Sie in Elexis Datei => Einstellungen => Abrechnungssysteme => Tarmed-Rechnungen

![Tarmed_fachartz](https://github.com/elexis/elexis.github.io/assets/1553397/17aed084-92ff-4cea-9df9-d95078ad60c4)

* Prüfen Sie, ob für jedes definierte Abrechnungssystem unter Elexis Datei => Einstellungen => Abrechnungssysteme, in den Details (via Doppelclick erreichbar), die Gesetze als "Fallkonstante" angelegt sind. In dem Beispiel für das Abrechnungssystem KVG die Fallkonstante Gesetz=KVG. Für andere Systeme, z.B. UVG -> Gesetz=UVG, sollten die Konstanten ebenfalls entsprechend vergeben werden.

![Tarmed_Gesetz](https://github.com/elexis/elexis.github.io/assets/1553397/62f2b321-6c03-4d54-b540-90ed3f761c14)

### Verwendung

Solche Blöcke können nebst vordefinierten Leistungscodes aller installierten Codesysteme auch selbstdefinierte Elemente enthalten. 


Beispiel:

**"k15"** ist ein Beispiel für einen Block, der üblicherweise als Ganzes verrechnet wird. Dies kann man machen, indem man den Block mit der Maus ins Verrechnungs-Fenster der Konsultation zieht oder wenn man im Konsultationstext den Namen des Blocks, gefolgt von der Makroauslösetaste eingibt. (weiteres zu Makros unter: [https://wiki.elexis.info/Arbeiten_mit_Elexis#neue_Konsultation_er.C3.B6ffnen Konsultation eröffnen])

**"Notfallzuschläge"** wäre ein Beispiel für einen Block, der eher als Zusammenfassung ähnlicher Elemente (als Zeitersparnis beim Heraussuchen) gedacht ist, welche meist einzeln verrechnet werden. Hier zieht man einfach die einzelnen Unterelemente aus dem Block ins Verrechnungs-Fenster.

![Blöcke](https://github.com/elexis/elexis.github.io/assets/1553397/0266349c-f82f-4d33-8c5b-171f70dc80d9)

### neuen Block erstellen

Einen neuen Block können Sie in der Perspektive "Leistungen" erstellen.

Geben Sie dafür in der View "Codes" im Reiter "Blöcke" einen (frei wählbaren, aber eindeutigen) Namen für diesen Block ein und klicken Sie anschliessend auf das "grüne Plus" ![Grünes_Plus](https://github.com/elexis/elexis.github.io/assets/1553397/e894089c-36fb-4bed-8c41-740c8b8b55d1)
. Um Leistungen hinzuzufügen, wählen Sie unten rechts die Art der Leistung und anschliessend die gewünschten Leistungen aus. Sie können entweder vordefinierte Leistungen aus einem der installierten Codesysteme durch Drag&Drop hinzufügen, oder Sie können auch eigene Leistungen definieren. Hier müssen Sie auch Kosten und Preis in Rappen/Cents, sowie die für die Leistung budgetierte Zeit in Minuten angeben. 

Im oberen Teil sehen Sie den Name und können dem Block ein Makro geben oder ihn einem Mandanten zuweisen.

## Favoriten

Es wurde ein neues Code-System "Favoriten" eingeführt:

![Favoriten-Reiter](https://github.com/elexis/elexis.github.io/assets/1553397/209dd656-de33-44d3-a932-41daa63129d6)

Hier ist es möglich Favoriten aus verschiedenen Bereichen zu bündeln, also bswp. Medikamente, Tarmed-Blöcke, Laborblöcke etc. 
Somit sind die häufigst gebrauchten Elemente alle an einem Ort.

Das Hinzufügen als globaler Favorit ist mit Rechtsklick auf das Element und dann "Favorisieren" möglich.
Im Reiter Favoriten können mit Rechtsklick "De Favorisieren" Artikel wieder entfernt werden.

## ATC Code

Neu können Medikamente im Artikelstamm über die ATC-Gruppen selektioniert werden (ab Elexisversion 3.1).

Weitere Informationen zu den ATC-Gruppen finden Sie hier: [https://de.wikipedia.org/wiki/Anatomisch-Therapeutisch-Chemisches_Klassifikationssystem Anatomisch-Therapeutisch-Chemisches_Klassifikationssystem]


Mit Rechtsklick auf einen Artikel mit einem ATC-Code, kann nach der ATC-Gruppe gefiltert werden.

Beim Filtern nach ATC-Codes werden hinter den Gruppeneinträgen die Anzahl der darin enthaltenen Medikamente angezeigt. In den Einstellungen kann eingerichtet werden, ob die ATC Gruppen ohne Artikel angezeigt werden sollen oder nicht.

![ATC_Gruppenselektion](https://github.com/elexis/elexis.github.io/assets/1553397/48fcab9a-8cce-4d9e-9660-8f3c5809a4ab)

# Befunde

Einbindung textorientierter, datierter Befundserien (z.B. Gewicht, BZ, Quick, Röntgenbefunde etc.). 

## Einstellung

Wenn das Plugin installiert ist, finden Sie im Menu Datei-Einstellungen eine Rubrik "Befunde". Diese wird anfangs leer sein. Um einen neuen Befundparameter hinzuzufügen, klicken Sie auf Hinzufügen. Sie werden nach dem Namen dieses Parameters gefragt, wir wählen BD. 

![Einstellung_Befunde](https://github.com/elexis/elexis.github.io/assets/1553397/3ca62f80-1748-4b3e-83f3-46750220c72c)

Danach erscheint eine Karteikarte mit diesem Parameter, die wir jetzt noch mit den einzutragenden Datenspalten versehen müssen. Klicken Sie nach jeder Zeile auf Apply. Wenn ein Feld mehrzeilig sein soll, klicken Sie die entsprechende Checkbox an.

Werte können auch errechnet statt direkt eingegeben werden. Geben Sie hierzu einfach einen Ausdruck der Form Resultat=Formel ein, wobei Sie sich mit Fx auf andere Felder derselben Seite beziehen können. Im Beispiel links errechnen wir den BMI aus den eingegebenen Werten für Grösse und Gewicht. Das Resultat wird allerdings standardmässig auf 9 Stellen genau ausgegeben, deswegen runden wir es hier auf eine Stelle. 

![Befunde7](https://github.com/elexis/elexis.github.io/assets/1553397/d7ebfe83-5aaf-4dcd-b025-b1739b4f07fe)

## Verwendung

In der View "Befunde" sehen Sie nun die Eingestellten Messparameter.

![View-Befunde](https://github.com/elexis/elexis.github.io/assets/1553397/4c0c0168-7404-4857-9f0d-faeb64882dd0)

Um eine neue Messung einzugeben, klicken Sie auf das "grüne Pluszeichen" ![Neue_Zeile-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/4fcd5d1f-974f-4ba5-910f-dcc6b7ba76b1)
 rechts oben. 

Sie sehen jetzt, Ihre bei der Konfiguration angegebenen Messwerte, ein- oder mehrzeilig. Mit Klick auf OK wird der neue Eintrag übernommen. 

Mit Doppelklick oder dem Bleistift-Symbol  können Sie ihn wieder öffnen. Im Fall eines berechneten Wertes können Sie die Rechnung durch Klicken auf den blauen Titel auslösen.

![Neuer_Befund_eingeben](https://github.com/elexis/elexis.github.io/assets/1553397/08fa9552-6838-43c6-8827-c077be2e1fca)

Mit dem Drucker-Symbol ![Drucker-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/8a9f27a7-328a-4963-a1b8-ed67cbc7ea6f)]] können Sie die Messwerte als Liste ausdrucken. Sie benötigen dafür aber eine Textvorlage namens Messwerte.

Mit dem roten X ![Rotes_X](https://github.com/elexis/elexis.github.io/assets/1553397/61b64187-42a7-442b-bc1e-d1810a95e88d)
 können Sie Einträge löschen.

# Bestellungen/Lager

Wann immer Sie einem Patienten einen Artikel verrechnen, wird dieser Artikel automatisch aus dem Lagerbestand ausgebucht. Sobald der Bestand eines Lagerartikels unter den von Ihnen definierten Mindestbestand fällt, weiss Elexis, dass dieser Artikel nachbestellt werden muss. 

Nebst dieser automatischen Erkennung können Sie selbstverständlich Bestellungen auch manuell erstellen und/oder ändern. Diese Funktionen sind in der Perspektive "Bestellung" erreichbar.

Die View "Lager" ermöglicht Ihnen, Ihren Lagerbestand anzuschauen, zu verändern und (ab Elexis 3.4) als CSV-Datei exportieren.

## Lager

Nachdem Sie die View "Lager" via "Fenster..Ansicht..Other" geöffnen haben, wird Ihnen angezeigt, wie viele Artikel im Lager vorhanden sind. Siehe

![Lager_1](https://github.com/elexis/elexis.github.io/assets/1553397/1f2049d6-2d8e-406e-ba75-238141c165ab)

Da das Ermitteln der exakten Lagerbeständen bei grossen Praxen und mehrjährigen Gebrauch, eine gewisse Zeit erfordert, müssen Sie das Icon zum Aktualisieren anwählen, damit Ihnen die unten stehenden Details angezeigt werden.

![Lager_2](https://github.com/elexis/elexis.github.io/assets/1553397/c56a10c7-cb84-486d-8dcd-3c3052620257)

Rechts oben finden sie via Pull-Down-Menu die Möglichkeit, die aktuell angezeigte Liste als CSV-Datei zu exportieren.

## Bestellungen

![Perspektive_Bestellung](https://github.com/elexis/elexis.github.io/assets/1553397/9202ac49-a438-4748-a530-cffed18d732e)

Links finden Sie die schon bekannten Artikelauswahlfenster für alle Artikelkategorien, für die Sie Plugins haben. Rechts ist das Feld Bestellung, welches anfangs leer ist. 


Sie haben nun folgende Möglichkeiten:

* Mit dem "neue Zeile-Symbol" ![Neue_Zeile-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/8154c06d-d0bb-4ad3-82b9-9ae162c190d0)
können Sie eine neue Bestellung erstellen. Es öffnet sich ein Fenster in dem, der Bestellung einen Namen gegeben werden kann. z.b das Datum.
* Mit Klick auf das "Zauberstab-Symbol" ![Zauberstab-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/5e18094b-1b41-4f32-933c-b5bfd8b0d009)
werden automatisch diejenigen Artikel der Bestellung zugefügt, von welchen weniger als der Mindestbestand an Lager ist. Es werden jeweils soviele bestellt, dass der für diesen Artikel definierte Höchstbestand erreicht wird. Voraussetzung für die automatische Bestellung, ist das Führen eines korrekten Lagerbestandes.
* Sie können die Bestellung erst mal abspeichern und später weiterbearbeiten mit dem "Speicher-Symbol".
* Eine früher gespeicherte Bestellung kann mit dem "Pfeil in die Box" ![Import-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/a787d5f8-e2f7-4098-a5aa-a9d518590f29)
geöffnet werden.
* Die Bestellung kann mit dem "Drucker-Symbol" ![Drucker-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/437f4d25-69c3-4c02-92d3-231535f9341e)
ausgedruckt werden. Dafür ist eine System-Textvorlage namens "Bestellung" notwendig.
* Falls Sie ein entsprechendes Plugin für Ihren Lieferanten haben, können Sie die Bestellung direkt via Internet oder Modem absenden ![Bestellübermittlungs-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/6b4e0611-d4ee-4108-ba18-14bce326b8ab).

* Ist das Plugin "Bestellung mittels IGM-Datei" vorhanden, können Sie die Bestellung über das "I mit Pfeil" ![IGM-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/aab10929-50ec-4fa7-a54a-56f6b86aedf8)
 übermitteln.
Die selben Funktionen haben Sie im Dropdown ![Dropdown-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/c54cc643-489b-4957-8ef4-323174548648)
.
* Wenn Sie die Bestellung nicht automatisch machen, können Sie aus einem der Fenster links, die Artikel in die Bestellung herüberziehen.
* Mit der rechten Maustaste auf einen Artikel, können Sie den Artikel aus der Liste entfernen oder die Zahl ändern.


Um die Lagerbestände nach Erhalt der Medikamente anzupassen, öffnen Sie die Bestellung und klicken auf das "grüne Häckchen" ![Grünes_Häckchen](https://github.com/elexis/elexis.github.io/assets/1553397/89d47188-718b-4f87-b801-5ec0abcba03e)
.

Es öffnet sich ein Fenster mit allen Artikeln der Bestellung. Wenn Sie alle Artikel erhalten haben, können Sie auf "alles markieren" und anschliessend auf "Lagerbestände anpassen" klicken. 

![Bestellung_einbuchen](https://github.com/elexis/elexis.github.io/assets/1553397/a9a402c0-f199-4b02-bce3-fa3a627fc38c)

## Plugins für Bestellungen

In Elexis gibt es diverse Plugins für die Medikamenten-Bestellung bei den Herstellern. Hier eine Aufzählung der Plugins mit Wiki-Seite wenn vorhanden:
(sind die Plugins installiert finden Sie unter ''Datei - Einstellung - Datenaustausch'' oder mit dem Pluginnamen die Einstellungsseite für die Bestellung.)


* Bestellung zur Rose
* Bestellung PharmaPool
* Bestellung mittels IGM Datei
* Disposan Bestellung
:[https://wiki.elexis.info/At.medevit.elexis.disposan.feature.feature.group https://wiki.elexis.info/At.medevit.elexis.disposan.feature.feature.group]
* Galexis Bestellung
:[https://wiki.elexis.info/Ch.medelexis.galexis.feature.feature.group https://wiki.elexis.info/Ch.medelexis.galexis.feature.feature.group]
* Mepha Direktbestellung
:[https://wiki.elexis.info/At.medevit.elexis.mepha.orders.feature.feature.group https://wiki.elexis.info/At.medevit.elexis.mepha.orders.feature.feature.group]

# Briefe 

Briefe können in der Perspektive "Briefe" erstellt werden.

## Einstellung Textverarbeitungssystem

Für das Erstellen von Briefen, Rezepten, Zeugnissen etc. muss Elexis auf ein Textprogramm zugreifen können. Zb. Word, OpenOffice, etc.

Im Abo Managment müssen Sie zuerst das gewünschte Plugin installieren. Unter "Dokumentenverwaltung" finden Sie die verschiedenen Textprogramme.


Nach dem Sie das Plugin installiert haben, finden Sie in den Einstellungen unter ''Textverarbeitung'' die zur Verfügung stehenden Programme. 

![Einstellung-Textverarbeitung](https://github.com/elexis/elexis.github.io/assets/1553397/a7e52221-5e97-42b7-bfd8-207b19d12dd8)

Wählen Sie das bevorzugte an. In den Untereinstellungen von Textverarbeitung finden Sie die Einstellungen für die einzelnen Programme. z.B. für das Word müssen keine weiteren Einstellungen vorgenommen werden, jedoch wenn Sie OpenOffice verwenden muss dieses noch mit dem Elexis verknüpft werden.

![Einstellung-OpenOffice](https://github.com/elexis/elexis.github.io/assets/1553397/9f555bbf-cbbd-4535-a32d-f187477c5e16)

Unter ''OpenOffice'' müssen Sie als erstes das Programm verknüpfen, klicken Sie dazu auf "Define". Es wird dann automatisch nach einem OpenOffice gesucht. Wenn es dann gefunden wurde, klicken Sie es im unteren Teil des Fensters an. Sie gelangen dann zum vorherigen Fenster zurück, wo Sie das Ganze nur noch mit ''Apply und Ok'' bestätigen müssen.

Nach einem Neustart von Elexis sollte das Textprogramm dann zur Verfügung stehen.

## Vorlagen

In Elexis erstellte Dokumente basieren immer auf bestimmten Vorlagen. Eine Vorlage enthält einerseits das Aussehen des Dokuments (Briefkopf etc.), andererseits bestimmte Platzhalter, in die beim Erstellen des Dokuments dann die entsprechenden Patientendaten eingefügt werden. Eine Vorlage ist einfach ein mit OpenOffice/Word/etc. erstelltes Dokument mit dem gewünschten Aussehen. 


Es gibt zwei Typen von Vorlagen:

* Systemvorlagen
::sind Vorlagen, die für bestimmte Programmfunktionen benötigt werden. So kann beispielsweise ein Rezept nur auf der Basis einer Systemvorlage namens Rezept gedruckt werden. Systemvorlagen müssen einen bestimmten Namen haben (eben z.B. Rezept), und meistens an einer Stelle einen speziellen Platzhalter enthalten, der angibt, wo der Inhalt eingefügt werden soll.

* Benutzervorlagen
::sind Vorlagen, die beliebig erstellt und benannt werden können, und die beliebige Felder (oder gar keine) enthalten können. Benutzervorlagen können beispielsweise für Konsiliarberichte, Zuweisungen etc. erstellt werden.

### Systemvorlagen

Auf unserer Homepage finden Sie, von uns gestaltete Vorlagen zu allen Systemvorlagen. Sie können diese herunterladen, verändern und bei Ihnen importieren. Somit müssen Sie nicht die nötigen Platzhalter dafür suchen.

Vorlagen Word: [https://medelexis.ch/index.php?id=153 https://medelexis.ch/index.php?id=153]

Vorlagen OpenOffice: [https://medelexis.ch/index.php?id=154 https://medelexis.ch/index.php?id=154]


Folgende Systemvorlagen werden im Basis-System genutzt (Plugins können ggf. auch eigene Systemvorlagen definieren): 

* Rezept
:Ein Rezept, meist auf A5 oder A6 gedruckt. Die Gestaltung erfolgt nach eigene Geschmack bzw. gemäss gesetzlichen Vorgaben, falls vorhanden. An der Stelle, wo später die Medikamente eingefügt werden soll, muss ein Platzhalter [Rezeptzeilen] stehen.
* AUF-Zeugnis
:Ein Arbeitsunfähigkeitszeugnis, ebenfalls gemäss örtlichem Usus frei gestaltbar. Die Eckdaten können mit den Platzhaltern [AUF.von], [AUF.bis], [AUF.Prozent], [AUF.Grund] und [AUF.Zusatz] eingetragen werden.
* Laborblatt
:Dies dient zum Ausdrucken der im System vorhandenen Laborwerte. Das Blatt ist frei gestaltbar, an einer Stelle muss der Platzhalter [Laborwerte] stehen.
* Einnahmeliste
:Eine Medikamentenliste für den Patienten. Frei gestaltbar, an einer Stelle muss der Platzhalter [Medikamentenliste] stehen.
* Bestellung
:Eine Bestellung zur Übermittlung per Brief, Fax oder Mail. Frei gestaltbar, an einer Stelle muss der Platzhalter [Bestellung] stehen.
*AgendaListe
:Ein Ausdruck der Agenda eines Bereiches für einen Tage. Frei gestaltbar, an einer Stelle muss der Platzhalter [Termine] stehen
*Abrechnungsliste
:Eine Liste aller in einem bestimmten Zeitraum erfolgten Abrechnungen. Frei gestaltbar, an einer Stelle muss der Platzhalter [Liste] stehen.
*Terminkarte
:Eine Liste der Termine eines Patienten. Frei gestaltbar, an einer Stelle muss der Platzhalter [Termine] stehen.
* Tarmedrechnung_EZ
:(Alle Tarmedrechnung_xx Vorlagen sind vom Arzttarife-Schweiz-Plugin beigesteuert) Rechnung mit Einzahlungsschein, meist der beim Patienten verbleibende Teil. Muss auf einem A4-Blatt sein. Die oberen zwei Drittel sind frei gestaltbar, an einer Stelle muss der Platzhalter [Leistungen] stehen. Das untere Drittel muss frei bleiben, dort wird der Einzahlungsschein gedruckt.
*Tarmedrechnung_M1
:Erste Mahnung mit Einzahlungsschein. Gestaltung s. Tarmedrechnung_EZ.
*Tarmedrechnung_M2
:Zweite Mahnung.
*Tarmedrechnung_M3
:Dritte Mahnung.
* Tarmedrechnung_S1
:Erste Seite des Tarmed-Formulars. Die Gestaltung ist fix vorgegeben, nur die persönlichen Daten können geändert werden (Dabei darf das Layout nicht verschoben werden).
* Tarmedrechnung_S2
:Folgeseite des Tarmed-Formulars. Die Gestaltung ist ebenfalls fix vorgegeben.

### Benutzervorlagen

Benutzervorlagen können beliebig erstellt und benannt werden. 

Sie finden auf unserer Homepage auch Benutzervorlagen. Z.B Überweisungsschreiben. Den Link finden Sie unter Systemvorlagen.

### Platzhalter

Platzhalter werden als gewöhnlicher, in eckige Klammern gesetzter Text der Form [Datentyp.Feld] eingetragen, wie z.B. [Patient.Vorname].
In der View "Platzhalter" finden Sie einen Grossteil der vorhandenen Platzhalter. 

![View-Platzhalter](https://github.com/elexis/elexis.github.io/assets/1553397/ff65a10d-6718-4d13-8ed4-40ff919f0e80)

Wenn Sie ein Dokument erstellen, können Sie die Platzhalter einfach per Drag&Drop hinüberziehen. '''Wichtig:''' Der Platzhalter muss mit den Klammern gleich formatiert sein. Wenn z.B. die letzte Klammer ''']''' '''fett''' geschrieben ist und der Rest nicht, funktioniert der Platzhalter nicht und wird dadurch nicht ausgefüllt.

## Briefauswahl-View

In der View "Briefauswahl" sehen Sie alle erstellten Dokumente eines Patienten. Zu unterst können Sie die Dokumente sortieren.

![View-Briefauswahl](https://github.com/elexis/elexis.github.io/assets/1553397/5fe98185-e1e8-4c4f-b68a-a24b70a2b89d)

Mit dem "grünen Plus-Symbol" ![Neues_Dokument-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/647e9b2c-472e-498d-98e2-e18c8606685c)
 können Sie einen neuen Brief erstellen. Es öffnet sich ein Fenster mit allen Vorlagen. Mit Doppelklick können Sie die gewünschte Vorlage auswählen.

![Brief_erstellen](https://github.com/elexis/elexis.github.io/assets/1553397/4f05f7ec-88b6-4e8c-a159-74e47c79a1ab)

Nach dem Auswählen der Vorlage öffnet sich der Brief. Je nach Vorlage müssen Sie noch Änderungen vornehmen. Mit dem "Drucker-Symbol"
![Drucker-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/b92ac25d-e4be-4f48-9b72-fc80d08629c8)
können Sie den Brief drucken.

Mit dem "Umbenennen-Symbol" ![Dokument_umbenennen-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/94cddc9b-9882-481d-b898-9d4598bc654e)
 können Sie den Name des Briefes ändern.

Mit dem "Löschen-Symbol" ![Dokument_löschen-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/20e7263a-713a-4511-a8f7-42dd0494f3d6)
 wird das Dokument gelöscht.

Im "Dropdown" ![Dropdown-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/51e827da-0f2f-4b44-a421-b70449dc4dff)
] finden Sie die selben Funktionen.

## Briefe-View

In der Briefe-View wird der Brief angezeigt und kann auch verändert werden (Darstellung des Textprogramms).

Im "Dropdown" ![Dropdown-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/9d9af7bc-5a01-4105-9830-810adf6844a7)
 haben Sie verschiedene Möglichkeiten

* ![Grünes_Plus](https://github.com/elexis/elexis.github.io/assets/1553397/a54ed620-a88c-47b1-b992-69874c6eedf9)
 Neues Dokument
:Es wird ein leeres Dokument zum bearbeiten geöffnet.
* Brief öffnen
:Sämtliche Dokumente des Patienten werden aufgelistet und können mit einem Doppelklick geöffnet und angesehen werden.
* Vorlage öffnen
:Öffnet eine Auswahl aller Benutzervorlagen. Mit Doppelklick wird die gewünschte Vorlage geöffnet.
* Systemvorlage öffnen
:Öffnet eine Auswahl aller Systemvorlagen. (Systemvorlagen werden aus den entsprechenden Views erstellt z.B. AUF oder Rezept)
* Als Vorlage speichern
:Wenn Sie ein neues Dokument als Vorlage erstellt haben, können Sie über Vorlage speichern einen Namen vergeben und das Dokument so abspeichern.
* Dokument importieren
:Haben Sie Dokumentvorlagen ausserhalb des Elexis erstellt oder heruntergeladen können Sie sie darüber in Elexis importieren.
* Dokument exportieren
:Die Vorlagen können Sie auch exportieren.

## Textvorlagen Management

Das neue Textvorlagenmanagement ermöglicht eine übersichtlichere Darstellung der vorhandenen und vom System benötigten Vorlagen. (ab Elexisversion 3.1.)

![Vorlagenmgmt](https://github.com/elexis/elexis.github.io/assets/1553397/e8140d5c-4d19-4df5-b6c7-1d5831a416fb)

In einer späteren Version wird der automatische Bezug von Medelexis-Vorlagen möglich sein.

Im Vorlagen-Management ist in der ersten Spalte durch ein rotes Ausrufezeichen "!" gekennzeichnet, welche benötigten Systemvorlagen fehlen. Sind die Systemvorlagen vorhanden, erhalten sie ein blaues Zeichen. Vorlagen ohne Zeichen sind Benutzervorlagen. In der zweiten Spalte sehen Sie die Namen der Vorlagen. Weiter ist der Dokumenttyp und für welchen Mandanten die Vorlage ist, ersichtlich. In der Spalte der Adressabfrage kann eingestellt werden, ob beim Öffnen eines Briefes ein Fenster für die Kontaktauswahl für den Absender erscheinen soll. Unter Drucker und Schacht können Druckereinstellungen direkt pro Vorlage vorgenommen werden. Für die Vorlage können Drucker und Schacht eingerichtet werden. In der letzten Spalte wird beschrieben für was die Vorlage genutzt wird.


Oben rechts können mit dem "Import-Symbol" ![Import-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/ef65f74d-a586-4155-aaf6-a9fbdbc2771a)
 neue Vorlagen importiert werden.

# ICPC

ICPC-2, die '''I'''nternational '''C'''lassification of '''P'''rimary '''C'''are ist ein Codierungswerkzeug für die Bedürfnisse der Grundversorger und versucht deren Tätigkeit besser abzubilden, als dies mit Codierungssystemen wie ICD-10 möglich ist.


Eine genaue Anleitung zu ICPC finden Sie hier: [https://wiki.elexis.info/Ch.elexis.icpc.feature.feature.group https://wiki.elexis.info/Ch.elexis.icpc.feature.feature.group]

Diese Anleitung stammt von einer älteren Elexisversion. Der Unterschied zu den neueren Elexisversionen sind vor allem die Symbole. z.b das grüne Plus war früher ein roter Stern. Ansonsten können Sie die Anleitung problemlos verwenden.

# Notizen

Dieses Plugin dient dazu, beliebige nicht-patientenbezogene Informationen und Dokumente abzulegen. Diese können nach beliebigen Kriterien strukturiert und mit Stichwörtern versehen werden. Ausserdem können, falls in Elexis ein Scanservice vorhanden ist, Dokumente direkt eingescannt werden. 


Eine genaue Anleitung zu den Notizen finden Sie hier: [https://wiki.elexis.info/Ch.elexis.notes.feature.feature.group https://wiki.elexis.info/Ch.elexis.notes.feature.feature.group]

Diese Anleitung stammt von einer älteren Elexisversion. Der Unterschied zu den neueren Elexisversionen sind vor allem die Symbole. z.b das grüne Plus war früher ein roter Stern. Ansonsten können Sie die Anleitung problemlos verwenden.

# Verschiedene Views

## Patienten

In der Patienten-View befinden sich alle erfassten Patienten.

Ein Patient kann nach verschiedenen Kriterie gesucht werden. Nach der PatientenNr, dem Namen, dem Vornamen oder dem Geburtsdatum.

* Bei Namen und Vornamen gilt:
** Wenn Sie mindestens zwei Buchstaben eingeben, erscheinen in der Liste nur noch diejenigen Einträge, die mit diesen Buchstaben ''beginnen''.
** Wenn Sie das Zeichen % und mindestens zwei weitere Buchstaben eingeben, dann erscheinen in der Liste diejenigen Einträge, die diese Zeichenfolge ''enthalten''.
* Beim Geburtsdatum gilt:
** Wenn Sie mindestens 3 aufeinanderfolgende Ziffern eingeben, dann wird die Zahl als Jahreszahl interpretiert und es werden diejenigen Patienten ausgewählt, die das entsprechende ''Geburtsjahr'' haben.
** Wenn Sie zwei Ziffern, gefolgt von einem Punkt und ggf. weitere 2 Ziffern eingeben, dann werden diejenigen Patienten angezeigt, die den entsprechenden ''Geburtstag'' und ggf. ''Geburtsmonat'' haben. Beachten Sie bitte, dass Sie Tag und Monat zweistellig eingeben müssen, also z.B. 04.05. und nicht etwa 4.5.


In den Einstellungen unter ''Anwender - Ansicht'' können die anzuzeigenden Suchfelder eingerichtet werden. Mit Klick auf die Beschriftung der Suchfelder, wird die ganze Liste danach sortiert.

### Patient erfassen

Geben Sie die Patientendaten in die Suchfelder ein und klicken Sie anschliessend auf das grüne Plus. Im nachfolgenden Feld können Sie die Patientendaten ergänzen.

![Patientendaten-erfassen](https://github.com/elexis/elexis.github.io/assets/1553397/5ddc3bf7-e803-475f-818f-7977e40916f0)

Alternativ können sie auch alle Patientendaten erst nach dem Klick auf das grüne Plus eingeben.

Je mehr Angaben erfasst werden, desto besser, es muss aber nicht zwingend alles ausgefüllt werden.

![Patientendaten-erfassen](https://github.com/elexis/elexis.github.io/assets/1553397/9959da68-b9c4-4754-920f-1439ce2f7ceb)

### Filter

Mit der Taste Filter ![Filter-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/56dea3f6-742a-46de-8ef3-1bcb827d4eff)
 öffnen und schliessen Sie eine Filterbox, in der Sie bestimmte Kriterien eingeben können, nach denen die Liste gefiltert wird.

![Patienten_Filter](https://github.com/elexis/elexis.github.io/assets/1553397/a592a9df-5d6a-49b3-abcb-1e72acfa89a0)

Sie können den Filter auf verschiedene Weise beeinflussen:

* Nach Klick auf "Feld…" öffnet sich eine Dialogbox. Sie können hier beliebige Datenbankfelder abfragen. 
::Hierbei bedeutet "=": Der Ausdruck muss genau so sein, inklusive Gross/Kleinschrift.
::"LIKE": Der Ausdruck muss so anfangen, Gross/Klein ist egal.
::"REGEXP": Der Ausdruck soll als regulärer Ausdruck interpretiert werden. Eine Erläuterung dieses Konzepts würde hier aber zu weit führen.
*Nach Klick auf "Sticker" öffnet sich eine Dialogbox, die alle im System definierten Sticker enthält. Sie können ein oder durch mehrfachen Aufruf auch mehrere auswählen.


Die Filterbedingungen werden strikt von oben nach unten abgearbeitet. Also der als zweites eingegebene Filterausdruck wird überhaupt nur dann ausgewertet, wenn der erste passiert wurde. Um eine Filterbedingung wieder zu entfernen, können Sie sie rechts anklicken und "entfernen" klicken. Um alle zu entfernen, klicken Sie auf "leeren". Mit Klick auf das Filter-Zeichen können Sie die Filter wieder schliessen.

### Rechtsklick Menü


* **Sticker…**
:Sie können dem Patienten so einen Sticker zuweisen oder entfernen. (Weiteres zu Sticker finden Sie hier: [https://wiki.elexis.info/Doc_de#Sticker https://wiki.elexis.info/Doc_de#Sticker])
* **Patient löschen**
:Damit löschen Sie einen Patienten. Ein Patient kann aber nur gelöscht werden, wenn er keinen Fall und keine Konsultationen hat.
* **KG exportieren**
:Falls ein Export-Plugin installiert ist, wird die KG des aktuell markierten Patienten über dieses Plugin exportiert. Falls mehrere Export-Plugins definiert sind, erscheint zunächst eine Dialogbox, mit der sie das gewünschte Ziel bzw. Format auswählen können.
* **Patienten-Etikette mit Barcode drucken**
:Öffnet ein Fenster um Etiketten mit Barcode zu drucken.
* **GeräteDatenTräger (GDT)**
:Ist das GDT-Plugin installiert können darüber Aufträge an EKG, Röntgen, etc übermittelt werden.
* **Eigenschaften**
:In diesem Fenster können Adresse und Patientendaten kontrolliert und geändert werden.

### Patient mit Covercard erfassen

Mit der Covercard können Sie anhand der Krankenkasse Patienten erfassen.

Klicken Sie dafür auf das Covercard-Symbol.

![Covercard-Symbol](https://github.com/elexis/elexis.github.io/assets/1553397/81a65c95-a097-4a43-b508-04d5e41df27f)

Es öffnet sich der Dialog "Import von externen Daten", bitte setzen Sie nun die Covercard in den Leser ein. Die Abfrage erfolgt automatisch.

![Import_von_externen_Daten](https://github.com/elexis/elexis.github.io/assets/1553397/d8995736-c7f0-48d8-a8af-301cf26c5674)

Bitte beachten Sie, dass der HIN Client für die Abfrage eingeschaltet und aktiv sein muss.

Die Patientendaten werden anhand des Namens, des Vornamens und des Geburtsdatums abgeglichen.

Ist der Patient bereits erfasst, öffnet sich ein Fenster wo der Patient ausgewählt werden kann.

### Einstellungen Covercard

In den Einstellungen unter ''Datenaustausch - Covercard'' können Sie Server-Adresse/Name und Server-Port eingeben.


### Patientendaten ändern

Um die eingetragenen Patientendaten zu ändern, kann mit Doppelklick auf den Patient, das Detailfenster geöffnet werden. Unter ''Adresse und Details'' können die Angaben angepasst werden.

![PatEigenschaften_Adresse](https://github.com/elexis/elexis.github.io/assets/1553397/654a298c-c38f-41e2-ba9c-f1086dcce7a6)

Als Alternative kann die Patienten Detail-View verwendet werden.

## Patienten Detail

Im Patienten Detail sind alle Angaben des Patienten ersichtlich. Neben Namen und Adresse werden auch die Diagnosen, persönliche Anamnese, Allergien, Fixmedikation und weiteres angezeigt. Um Änderungen vornehmen zukönnen, muss als erstes der Blattschutz aufgehoben werden.

![Patientendetail_Blattschutz](https://github.com/elexis/elexis.github.io/assets/1553397/717a8da4-7092-4d12-8dec-faed9c30f537)

Anschliessend können alle nötigen Felder bearbeitet werden.

Die Zeile '''Anschrift''' zeigt die Postanschrift des Patienten an. Diese kann durch Klick auf den blauen Text "Anschrift" geändert werden. 

Die darunterstehenden Felder sind alle aufklappbar: Standardmässig ist nur der Titel sichtbar, durch Klick darauf öffnet sich das Feld. 


* Das Feld '''Zusatzadressen''' dient dazu, Kontakte, die in irgendeiner Beziehung zum Patienten stehen, zu erfassen. Beispielsweise Angehörige, Ämter, weitere Ärzte etc. Klick auf "Hinzu" öffnet eine Kontaktauswahl-Box, aus der die gewünschte Person oder Organisation ausgewählt werden kann. Danach erscheint eine Eingabebox, in der die Beziehung des eben ausgewählten Kontakts zum Patienten beschrieben werden kann.
* Die Felder '''Diagnose, Persönliche Anamnese, Allergien, Risiken''' und '''Bemerkungen''' können direkt beschrieben werden und werden wie gewohnt sofort beim Verlassen gespeichert.
* Das Feld '''Fixmedikation''' entspricht der View Fixmedikation.

## Fälle

Jede Konsultation braucht einen Fall.
Ein Fall sammelt alle Konsultationen, die mit einem gemeinsamen Abrechnungssystem erfasst werden. Ein Fall wird normalerweise nur geschlossen, wenn die Krankenkasse sich geändert hat. Ausnahme sind Fälle bei Unfall.

Die View "Fälle" listet alle für den aktuell selektierten Patienten existierenden Fälle auf.

* Das Symbol links von der Fallbezeichnung gibt an, ob alle für die Verrechnung des Falles notwendigen Daten vorhanden sind: Wenn es grün ist, ist die Rechnungserstellung möglich, wenn es rot ist, fehlen noch eine oder mehrere Angaben. Welche Angaben mindestens notwendig sind, hängt vom Abrechnungssystem ab. So ist für Fälle, die nach dem KVG abgerechnet werden, die Angabe eines Rechnungsempfängers, eines Versicherers und der Versichertennummer notwendig. Bei Fällen, die nach UVG abgerechnet werden, muss eine Fallnummer vorhanden sein. Bei Privatrechnungen wird mindestens ein Rechnungsempfänger anzugeben sein. (Welche Angaben notwendig sind, kann in den Einstellungen eingerichtet werden. Beschreibung weiter unten.)
* Klick auf das "Filtersymbol" ![Filter-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/ea263399-bcf7-4ed4-88d4-27efa93b533c)
 in der Titelzeile der View führt dazu, dass nur noch diejenigen Konsultationen in der Konsultationsliste angezeigt werden, welche zum gerade ausgewählten Fall gehören. Wenn ein anderer Fall angeklickt wird, wird die Liste erneut gefiltert. Erneuter Klick auf das Filter-Symbol schaltet den Filter wieder aus.
* Rechtsklick auf einen Fall öffnet dessen Kontextmenü. Dieses enthält die folgenden Punkte:
:* **Fall löschen**
::Dies ist nur möglich, wenn Sie die dazu notwendigen Rechte haben, und wenn zu diesem Fall keine Konsultationen mehr existieren.
:* **Fall bearbeiten**
::Dies öffnet eine weitere View, in der Details zum aktuell ausgewählten Fall eingegeben werden können. (Weitere Details unter "Fall ändern" weiter unten)

:* **Fall wieder öffnen**
::Damit kann man einen bereits geschlossenen Fall wieder öffnen.
:* **Rechnung erstellen**
::Hiermit lässt sich über alle unverrechneten Konsultationen des aktuellen Falls und des aktuellen Mandanten (je nach Berechtigung auch mehrere Mandanten) eine Rechnung erstellen. Dies ist eine Abkürzung des normalen Wegs der Rechnungserstellung und eignet sich vor allem für Sofortrechnungen einzelner Konsultationen oder Leistungen.

### Fall eröffnen

Um einen neuen Fall zu eröffnen, klicken Sie in der Fälle-View auf das grüne Plus.

![Fall_eröffnen](https://github.com/elexis/elexis.github.io/assets/1553397/57d7db5c-c716-402b-b57a-76e9c53ee901)

Es öffnet sich die View "Fall".

Wählen Sie als erstes das Abrechnungssystem aus (1). Der Fall kann frei beschriftet werden und der Grund für die Versicherung kann im Dropdown ausgewählt werden. Als Startdatum wird üblicherweise das Datum der ersten Konsultation, oder bei Unfällen, das Unfalldatum gesetzt. Enddatum wird erst ausgefüllt, wenn der Fall geschlossen wird. Der Fall wird dann als "Geschlossen" markiert. Zu einem Geschlossenen Fall, können keine weiteren Konsultationen mehr erstellt werden. Ein Fall wird in der Regel nur abgeschlossen, wenn es ein Unfall war, der abgeschlossen ist, oder wenn der Patient den Versicherer wechselt und die Abrechnungsdaten darum ändern.
Weiter kann der Rechnungsempfänger (2), der Kostenträger und die Versicherungsnummer (3) eingetragen werden und ob eine Kopie an den Patienten geschickt werden soll. Je nach Abrechnungssystem sind unterschiedliche Felder vorhanden.

Spätestens zur Rechnungsstellung müssen Rechnungsempfänger, Kostenträger und Versicherungsnummer eingetragen sein. Sind alle notwendigen Daten eines Falls vorhanden, wird er in der Fälle-View mit einem grünen Punkt angezeigt. Rot bedeutet irgendetwas fehlt noch oder ist falsch.

Sobald einmal eine Kons als Rechnung ausgegeben wurde, kann der Fall nicht mehr verändert werden.

![Neuer_Fall](https://github.com/elexis/elexis.github.io/assets/1553397/57b427f8-c938-4b18-8984-15f14c2af923)

Blau unterstrichene Schriftzüge öffnen die Adressauswahl.
Mit Ok wird der Fall bestätigt.

### Fall ändern

Ein Doppelklick auf einen Fall öffnet dessen Details in der View "Fall". Änderungen können solange gemacht werden, bis eine Rechnung erstellt wurde. Anschliessend können nur noch fakultative Felder geändert werden.

![View_Fall](https://github.com/elexis/elexis.github.io/assets/1553397/5c53af2a-3b2d-48a3-9eb4-9731e8734661)

### Einstellungen Fälle

In den Einstellungen unter ''Fälle'' können diverse Standards gesetz werden.
Unter ''Abrechnungssysteme'' werden die erfassten Abrechnungsgesetze angezeigt. Es können weitere Gesetze hinzugefügt oder gelöscht werden. Mit Doppelklick auf ein Gesetz kann unter anderem eingestellt werden, welche Felder in der View "Fall" ausgefüllt werden können. 

Wenn Sie neue Felder hinzufügen, achten Sie sich auf die Rechtschreibung. Ist zum Beispiel Versicherungsnummer falsch geschrieben, wird auf den Rechnungen dieses Abrechnungssystem die Versicherungsnummer nicht ausgefüllt.

![Abrechnungssystem](https://github.com/elexis/elexis.github.io/assets/1553397/5ff7db90-502b-4cdd-9017-47e37803fe59)
![Abrechnungssystem_definieren](https://github.com/elexis/elexis.github.io/assets/1553397/6f3bfaa4-5c2d-4553-8277-434bf28a9d34)

### Fälle und Kons

Diese View listet Fälle und dazugehörige Konsultationen (Nur Titel ohne Texte) auf.

Wenn im oberen Bereich ein Fall angeklickt wird, werden im unteren Bereich die zu diesem Fall gehörenden Konsultationen angezeigt. Wenn eine Konsultation angeklickt wird, wird diese Konsultation in der Konsultations-View angezeigt.


Um einen neuen Fall zu erstellen, geben Sie einen Titel für diesen Fall ein und klicken dann auf ''neuer Fall''. Um eine neue Konsultation einzugeben, wählen Sie den dazugehörigen Fall aus und klicken auf ''Neue Konsultation''.


Sie werden festgestellt haben, dass diese View und die vorher besprochene Fälle-View bis zu einem gewissen Punkt gleich sind. Sie können getrennte Views für Fälle und Konsultationen bevorzugen, oder eine View in der beides enthalten ist. In der Regel werden Sie nicht beide Konzepte anwenden, sondern dasjenige, welches Ihnen besser gefällt – Elexis lässt Ihnen die Wahl.

## Konsultation


### neue Konsultation eröffnen

Um eine neue Konsultation zu öffnen, gehen Sie über das grüne Plus (1).
Das Datum von heute wird angezeigt (2) und der aktuelle Fall (3).

In dem grossen Feld kann nun der Konsultationstext eingegeben werden (4). 

![Kons_eröffnen](https://github.com/elexis/elexis.github.io/assets/1553397/e78f7135-5372-47a7-908b-8d72e93a2e28)

Wenn in der Konsultation immer ein gleich bleibendes Schema benutz wird, kann ein Makro dazu verwendet werden. 
Beispiel: Damit ein Arzt nicht immer zuerst 

_Objektiv:_

_Subjektiv:_

_Beurteilung:_

_Procedere:_

schreiben muss kann er ein Makro setzt. Dafür muss er einmalig den gewünschten Text aufschreiben, markieren und mit der rechten Maustaste ''als Makro'' auswählen. Das Makro sollte mit einem kurzen einfachen Namen beschriftet werden. Hier zB. osbp. Wird nun eine neuen Kons eröffnet kann der Arzt nur osbp in das Konsfeld eingeben und anschliessend $ drücken und schon sollte sein ganzer Text erscheinen. 


Es können auch einige einfache Textauszeichnungen gemacht werden: Ein Wort am Anfang einer Zeile, welches von einem Doppelpunkt gefolgt ist, wird fett gedruckt. Ebenso ein Wort zwischen zwei *. Ein Wort zwischen zwei / wird kursiv geschrieben.

![Kons_Rechtemausmenü](https://github.com/elexis/elexis.github.io/assets/1553397/29bac9b4-f848-4be5-a814-d88052aac3ac)

Im Rechtsklickmenü der Kons kann auch direkt ein Labor verordnet, ein Bild eingefügt, eine Notiz gemacht oder ein Begriff in Wikipedia gesucht werden. 


Weitere Funktionen stehen im Menü, welches durch das Symbol ![Dropdown-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/f6ffd2bd-a4b9-450b-9e4a-f21c8b011e39)
 gekennzeichnet ist, zur Verfügung.

![Dropdown_Kons_View](https://github.com/elexis/elexis.github.io/assets/1553397/432528cf-e902-4b9d-96b4-4fc7d96da82b)

* Sobald eine Kons verändert wird, wird eine neue Revision erstellt. Mit ''nächste und vorherige Version'' kann zwischen den einzelnen Revisionen gewechselt werden. Somit kann nachvollzogen werden, was vor der letzten Änderung in der Kons stand.

* Mit ''Konsultation löschen'' kann die gesammte Kons gelöscht werden.

* Ist die Kons nicht von heute kann über ''Datum...'' der richtige Tag gewählt werden.

* Über die Funktion "Sticker" können Sie Ihre erfassten Sticker hinzufügen. (Weiteres zu Sticker finden Sie hier: [https://wiki.elexis.info/Doc_de#Sticker https://wiki.elexis.info/Doc_de#Sticker])

### Verrechnung

Die Verrechnung erfolgt entweder über ein Tastaturmakro oder per Maus. Durch Klicken auf Verrechnung öffnet sich die Leistungen-Ansicht.

In dieser Ansicht finden Sie alle Leistungscodes, die verrechnet werden können. Diese werden einerseits von Plugins beigesteuert (z.B. Elexis-Arzttarife-Schweiz), andererseits durch von Ihnen selbst definierte Leistungsblöcke.


Am unteren Rand des Fensters sehen Sie für jedes installierte Leistungscodesystem einen Reiter. Dieses Fenster erscheint jeweils dann, wenn Sie vom Konsultationsfenster aus Verrechnung anklicken. Der Aufbau ist für jedes Leistungscodesystem gleich: Im obersten Teilfenster stehen die von Ihnen am häufigsten angewendeten Codes dieses Leistungssystems, sind dadurch also im raschen Zugriff ohne suchen. Die Liste wird laufend aktualisiert, und je häufiger Sie einen bestimmten Code verwenden, desto weiter oben erscheint er beim nächsten Öffnen des Fensters.

Im mittleren Teil erscheinen die bei diesem Patienten bisher am häufigsten verwendeten Codes, welche nach demselben Prinzip sortiert sind. 

Im untersten Teilfenster schliesslich steht das gesamte Leistungscodesystem in der vorgegebenen Systematik zur Verfügung. 


Um eine Leistung zu verrechnen, können Sie sie aus irgendeinem der drei Abschnitte ins Verrechnungs-Fenster ziehen, oder auch per Doppelklick anwählen. Manche Plugins können auch einen Optifier(Optimizer/Verifier) beinhalten, welcher Fehler erkennt bzw. Korrekturen anbringen kann. So wird etwa das Tarmed-Plugin einerseits z.B. die doppelte Verrechnung des Codes 00.0010 Konsultation erste 5 Minuten mit einer Fehlermeldung verweigern (Verifier), und andererseits wird es, wenn Sie den Code 00.0030 Konsultation letzte 5 Minuten abrechnen, automatisch auch den Code 00. 0010 dazunehmen, da 00.0030 ja immer mit 00.0010 kombiniert wird (Optimizer). Bei Artikeln, welche bei Direktabgabe auch von diesem Fenster aus verrechnet werden können, wird bei Verrechnung jeweils automatisch auch der Lagerbestand entsprechend nachgeführt.

### Diagnose eintragen

Das Eintragen einer Diagnose funktioniert genau gleich wie das Verrechnen. Klicken Sie auf ''Behandlungsdiagnosen''. 
Es erscheint ein Fenster mit verschiedenen Reitern. Je nachdem welche Diagnosen Sie verwenden, stehen Ihnen die Reiter zur Verfügung. Sie können zwischen ICD-10, TI-Code (Tessiner-Code), ICPC und Eigendiagnosen wählen. 

Haben Sie die gewünschte Diagnose gefunden können Sie diese mit Doppelklick oder Drap&Drop in das Konsfenster ziehen.

## Konsultationen/Verlauf

In der View "Konsultationen" (ab Version 3.2 heisst die View "Verlauf") sind alle bisherigen Konsultationen des aktuell selektierten Patienten, unabhängig vom jeweiligen Fall, aufgelistet. Zu jeder Konsultation wird der Text ohne Formatierungen angezeigt. Das Anwählen eines Konsdatums, öffnet die Kons in der Konsultations-View.


In dieser Liste sehen Sie auch gleich den Status der Kons ob sie bereits abgerechnet ist, bezahlt oder ob eine Mahnung verschickt wurde.

![View-Konsultationen](https://github.com/elexis/elexis.github.io/assets/1553397/6d7a92b5-c124-4e22-9d88-4d32fa7fa869)

Klick auf das Filter-Symbol ![Filter-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/12b302c4-2657-4500-95b0-e08d4f4acf7f)
 rechts oben öffnet den Filter-Dialog. Hier können Sie bestimmte Kriterien eingeben, nach denen die angezeigten Konsultationen gefiltert werden sollen (d.h. es werden nur noch diejenigen Konsultationen angezeigt, die den Filterbedingungen entsprechen). Im oberen Feld können Sie angeben, ob nur Konsultationen eines bestimmten Falls oder aller Fälle angezeigt werden sollen. Im unteren Feld können Sie Suchbegriffe eingeben, welche im Konsultationstext vorkommen müssen. Mehrere Suchbegriffe können mit AND, OR, NOT, AND NOT und OR NOT miteinander verknüpft werden. Ganz unten können Sie schliesslich noch angeben, ob Gross/Kleinschreibung beachtet werden soll, oder ob Suchbegriffe als reguläre Ausdrücke betrachtet werden sollen.

![Konsultations-Filter](https://github.com/elexis/elexis.github.io/assets/1553397/d2e8cec4-58a8-4c91-8374-0c91caab15c7)

## Kons nach Datum/ Heute

Die View "Kons nach Datum oder Heute" dient dazu, Konsultationen eines bestimmten Zeitraums darzustellen.

![Heute](https://github.com/elexis/elexis.github.io/assets/1553397/163e4de5-c534-4228-80ee-b4617a65297a)

* Sie gibt einen Überblick über Verrechnung und verrechnete Zeit jeder Konsultation einzeln und der Summe davon.
* Durch anklicken der entsprechenden Checkbox können Sie angeben, ob offene oder abgerechnete Konsultationen (oder beides) angezeigt werden sollen.
* Zudem kann auch nach dem Abrechnungssystem gefilter werden.
* In den Datumsfeldern können Sie Start- und Enddatum des gewünschten Zeitraums angeben. Nach jeder Änderung müssen Sie auf den "Aktualisierungs"-Knopf ![Reset-Knopf](https://github.com/elexis/elexis.github.io/assets/1553397/0565d7c2-dce3-4abb-b648-9ff618ec3f2f)
 klicken, damit die Liste neu gezählt wird.
* Im unteren Abschnitt der View sehen Sie die Gesamtzahl der Konsultationen im gewählten Zeitraum, sowie die (vom Abrechnungssystem her vorgegebene) verrechnete Zeit und den verrechneten Betrag.
* Im Feld darunter sehen Sie dieselben Angaben für die aktuell markierte Konsultation.
Sie können diese View also auch verwenden, um Abends kurz die Konsultationen des Tages durchzugehen um unverrechnete oder falsch verrechnete zu korrigieren. 
* Ausserdem erlaubt diese View einfache statistische Funktionen: Wenn Sie die Taste "Filter" ![Filter-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/0a47a06e-016e-4ca0-aba3-f8647b748e27)
 klicken, öffnet sich im oberen Teil der View eine Filterbox. Sie können aus einem Verrechnungsfenster diejenigen Positionen in diese Box ziehen, die Sie zählen wollen. Beim nächsten Einlesen zählt die View dann nur noch solche Konsultationen, bei denen eine der gewünschten Leistungen verrechnet wurde und listet dann (beim Ausdrucken), die Leistungen und Gesamtbeträge separat auf.
*Im "Dropdow-Menü" ![Dropdown-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/fc010d63-d59b-4996-8786-9246406c2180)
 finden Sie die Option "Liste drucken". Dadurch öffnet sich ein Fenster mit einer Tabelle, welche die angezeigten Konsultationen auflistet und ausdrucken lässt.
* Für detailliertere Statistiken können Sie ebenfalls im Dropdown-Menü die Option "Statistik" auswählen. Dies liefert eine Datei im CSV- Format, die mit anderen Programmen wie OpenOffice.org calc oder Microsoft Excel eingelesen und statistisch aufbereitet werden kann. Diese Datei enthält alle abgerechneten Positionen mit Häufigkeit, Kosten und Umsatz.

## Rezept

In der "Rezept"-View haben Sie alle, bisher ausgestellten Rezepte, auf einen Blick.

### Rezept erstellen

Über das "grüne +" ![Grünes_Plus](https://github.com/elexis/elexis.github.io/assets/1553397/bd09cd2a-b7c7-41b4-8843-11fd88b7d63a)
 wird ein neues Datum in der Liste notiert.

Die Medikamente können mit Klick auf das "neue Zeile-Icon" ![Neue_Zeile-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/2fe2f2a4-6550-4cf1-84cd-621dc3a6df5f)
 im Artikelstamm gesucht und mit Doppelklick oder Drag&Drop hinzugefügt werden.

![View_Rezepte](https://github.com/elexis/elexis.github.io/assets/1553397/4564b3a4-b211-4527-beaf-2fe616e95e4d)

Um das Rezept zu drucken, muss es über das Datum markiert werden und dann das Drucker-Symbol ![Drucker-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/635a2f9e-783e-4eaf-a3fa-6be3fee1cbfb)
 angewählt werden. Voraussetzung für das Drucken des Rezeptes, ist eine Textvorlage mit dem Namen "Rezept".

Es öffnet sich das Rezept um nochmals alles zu kontrollieren. Erneutes Auswählen des Drucker-Symbols, druckt das Rezept.

### Rezept ändern/löschen

Um das Rezept zu ändern, kann eifach das Datum erneut angewählt werden und die Anpassungen an den Medis vorgenommen werden.

Soll es nochmals gedruckt werden, erscheint eine Rückfrage: ''"Wollen Sie dieses Rezept wirklich neu erstellen? Das bereits erstellte Rezept wird dann überschrieben"''. Mit Klick auf neu erstellen wird das Rezept zum drucken, geöffnet.


Mit dem "roten X" ![Rotes_X](https://github.com/elexis/elexis.github.io/assets/1553397/81197784-fe54-4e65-b4c0-6a8fdc27d4e6)
 kann das Rezept gelöscht werden.

### Plugins für Rezeptübermittlung

Es gibt folgende Plugins für die direkte Rezeptübermittlung mit Wiki-Seite:

* Rezept zur Rose
:[https://wiki.elexis.info/Ch.elexis.rezept.zurrose.feature.feature.group https://wiki.elexis.info/Ch.elexis.rezept.zurrose.feature.feature.group]

* Rezeptübermittlung an Pharmapool
:[https://wiki.elexis.info/Com.actavis.medidirect.feature.feature.group https://wiki.elexis.info/Com.actavis.medidirect.feature.feature.group]

## AUF

In der View "AUF" werden alle bisher ausgestellten Arbeitsunfähigkeitszeugnisse dargestellt.

### neues AUF erstellen

Um ein neues AUF zu erstellen, klicken Sie auf das grüne Plus. ![Grünes_Plus](https://github.com/elexis/elexis.github.io/assets/1553397/45e11428-df34-4a7b-9804-f5473f4b72c8)

Es öffnet sich ein Fenster mit zwei Kalendern. Der linke Kalender für das Start- und der rechte für das Enddatum der AUF. Unter den Kalendern können Prozentsatz, Grund der AUF und zusätzliche Angaben eingegeben werden.

Mit ok wird das Zeugnis erstellt.

![AUF_ausfüllen](https://github.com/elexis/elexis.github.io/assets/1553397/1fc82b24-449f-432d-bd6d-aceccc8ec6cb)

Um das Arbeitsunfähigkeitszeugnis drucken zu können, klicken Sie auf das Druckersymbol ![Drucker-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/499644f2-1162-465c-b659-c996dd8d8a8d). 
Für das Ausdrucken der AUF wird eine Textvorlage namens "AUF-Zeugnis" benötigt.

Es öffnet sich das AUF um alle ausgefüllten Angaben nochmals kontrollieren zu können. Ist alles korrekt, kann das AUF mit erneutem Klicken auf den Drucker, ausgedruckt werden.

### AUF ändern/ löschen

Änderungen können durch Doppelklick auf das gewünschte AUF vorgenommen werden.

Um ein AUF löschen zu können, muss dieses markiert und anschliessend mit dem "roten X" ![Rotes_X](https://github.com/elexis/elexis.github.io/assets/1553397/cdbe9418-532d-40b5-86f5-18cd1a4c81df)
 gelöscht werden.

## Labor

In der Labor-View werden sowohl interne als auch externe Laborbefunde, sowohl automatisch eingelesene als auch manuell eigegebene Befunde in derselben Sicht angezeigt.

![View-Labor-Resultate](https://github.com/elexis/elexis.github.io/assets/1553397/b4fbad25-012a-46a8-a1ba-fdf86ac65fe4)

Je nach Geräteanbindungen und Plugins erscheinen oben in der Leiste mehr oder weniger Symbole.

* Mit dem "Aktualisierungs-Symbol" ![Reset-Knopf](https://github.com/elexis/elexis.github.io/assets/1553397/3ecedc55-f958-4562-9d15-61c75a1ed9ed)
 kann das Laborblatt aktualisiert werden.
* Das "grüne Plus" ![Grünes_Plus](https://github.com/elexis/elexis.github.io/assets/1553397/0d594394-141a-4a67-b06a-85a56d2068a3)
 öffnet eine neue Spalte.
* Mit dem "neue Zeile-Symbol" ![Neue_Zeile-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/de76e82f-638e-469f-a651-31416148de35)
 kann eine neue Verordnung erstellt werden.
* Mit den blauen Pfeilen nach links und rechts können die Spalten verschoben werden, um weitere Spalten anzuzeigen.
* Mit den Pfeilen nach oben und unten können die einzelnen Geräte-Gruppen angezeigt oder eingeklappt werden.
* Um ein Laborblatt auszudrucken, klicken Sie auf das "Drucker-Symbol" ![Drucker-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/bd8365cb-6f1e-4c70-9636-7166bddb5a29)
 rechts oben. Voraussetzung ist eine Textvorlage namens Laborblatt mit dem Platzhalter [Laborwerte].
* Für den Import verwenden Sie das "Import-Symbol" ![Import-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/5eac82f5-3613-4b95-9c71-80611d6762f2)
.
* Im "Dropdown" ![Dropdown-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/0c002416-c481-4c6b-92ac-09b902344d46)
 kann zusätzlich noch das Laborblatt als XML exportiert werden ![Export-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/01a87b3d-54dc-484b-98e1-79eb339eac71).

* Wenn ein Laborparameter numerisch ist, und der eingegebene Wert ausserhalb des Referenzbereichs ist, wird der Wert in rot angezeigt. Sie können diese Anzeige auch manuell ein- und ausschalten, indem Sie den Wert mit der rechten Maustaste anklicken und das Häkchen vor pathologisch setzen oder löschen.
* Im Rechtsklickmenü können Sie auch den Wert editieren oder ganz löschen.

### Verordnungen

In den Verordnungen sehen Sie alle offenen und erledigten Verordnungen und wie die Werte übermittelt wurden, durch manuelle Eingabe oder Import.
(Ab Elexisversion 3.2 werden die erledigten Verordnungen nicht mehr automatisch angezeigt um die Performence zu verbessern. Sie können aber manuell angezeigt werden.)

![View-Labor-Verordnungen](https://github.com/elexis/elexis.github.io/assets/1553397/a31d4028-bed0-45f2-9741-cdf9b371bf4b)

Um eine neue Verordnung zu erstellen, klicken Sie auf das "neue Zeile-Symbol" ![Neue_Zeile-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/75099ade-e098-424f-8202-45c3443abebf). Es öffnet sich ein Fenster mit allen Geräten und den dazugehörigen Laborparametern. 

![Labor-verordnen](https://github.com/elexis/elexis.github.io/assets/1553397/e7d1d9c0-d0a2-4ad8-9c84-1e6b3a7d5d59)

* Sie können die Parameter einzeln anwählen oder alle auf einmal wenn Sie den Gerätenamen anklicken.
* Weiter können Sie die verantwortliche Person auswählen.
* Wenn gewünscht, kann die Verordnung gedruckt werden.

Mit ok werden die Parameter der Liste hinzugefügt. Um einen Wert manuell einzugeben, gehen Sie in das Feld "Wert" des gewünschten Parameters, klicken Sie ''Enter'', geben Sie das Resultat ein und bestätigen Sie es wieder mit ''Enter''. Die Verordnung wird dann automatisch zu den ''Erledigten'' verschoben.

Mit Rechtsklick können Sie die Verordnung entfernen.

### Geräteanbindungen

Im Elexis können diverse verschiedene Laborgeräte angeschlossen werden. In der nachfolgenden Liste finden Sie die Geräte und die dazugehörigen Wiki-Seiten (wenn vorhanden):

* ABX Micros:
:[https://wiki.elexis.info/Ch.elexis.connect.abxmicros.feature.feature.group https://wiki.elexis.info/Ch.elexis.connect.abxmicros.feature.feature.group]

* ABX Micros Emi:
:[https://wiki.elexis.info/ABX_Micros_Emi https://wiki.elexis.info/ABX_Micros_Emi]

* Afinion:
:[https://wiki.elexis.info/Ch.elexis.connect.afinion https://wiki.elexis.info/Ch.elexis.connect.afinion]

* Cobas und Coagu Check:
:[https://wiki.elexis.info/Ch.elexis.connect.rochebaseunit.feature.feature.group https://wiki.elexis.info/Ch.elexis.connect.rochebaseunit.feature.feature.group]

* Fuji Drichem:
:[https://wiki.elexis.info/Ch.elexis.connect.fuji.drichem3500.feature.feature.group https://wiki.elexis.info/Ch.elexis.connect.fuji.drichem3500.feature.feature.group]

* Mythic:
:[https://wiki.elexis.info/Ch.elexis.connect.mythic.feature.feature.group https://wiki.elexis.info/Ch.elexis.connect.mythic.feature.feature.group]

* Reflotron:
:[https://wiki.elexis.info/Ch.elexis.connect.reflotron.v2.feature.feature.group https://wiki.elexis.info/Ch.elexis.connect.reflotron.v2.feature.feature.group]

* Swelab:
:[https://wiki.elexis.info/Ch.elexis.connect.swelab.feature.feature.group https://wiki.elexis.info/Ch.elexis.connect.swelab.feature.feature.group]

* Sysmex:
:[https://wiki.elexis.info/Ch.elexis.connect.sysmex.feature.feature.group https://wiki.elexis.info/Ch.elexis.connect.sysmex.feature.feature.group]

* Urilux:
:[https://wiki.elexis.info/Ch.elexis.connect.urilux.feature.feature.group https://wiki.elexis.info/Ch.elexis.connect.urilux.feature.feature.group]

* Urisys:
:[https://wiki.elexis.info/At.medevit.elexis.connect.urisys1100.feature.feature.group https://wiki.elexis.info/At.medevit.elexis.connect.urisys1100.feature.feature.group]

### Labor Import

Elexis kann Laborwerte selbstverständlich auch automatisch einlesen. Hierfür dient das Dropdown ![Dropdown-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/05018753-38bd-400d-b741-20a7b4a08e72).

Klicken Sie auf Import und wählen Sie in der dann erscheinenden Dialogbox die Quelle für die einzulesenden Laborwerte aus. Was für Quellen hier angeboten werden, hängt von den vorhandenen Laborimport-Plugins ab. In Frage kommen Laborgeräte und verschiedene externe Labors. 

Hier eine Auflistung der Laboranbindungen in Elexis mit den dazugehörigen Wiki-Seiten (wenn vorhanden):

* Analytica: 
:[https://wiki.elexis.info/Ch.elexis.laborimport.analytica.feature.feature.group https://wiki.elexis.info/Ch.elexis.laborimport.analytica.feature.feature.group]
* Badena: 
:[https://wiki.elexis.info/Ch.elexis.laborimport.badena.feature.feature.group https://wiki.elexis.info/Ch.elexis.laborimport.badena.feature.feature.group]
* Bioanalytica
* Günter:
:[https://wiki.elexis.info/Ch.elexis.laborimport.guentert.feature.feature.group https://wiki.elexis.info/Ch.elexis.laborimport.guentert.feature.feature.group]
* Krech:
:[https://wiki.elexis.info/Ch.elexis.laborimport_krech.feature.feature.group https://wiki.elexis.info/Ch.elexis.laborimport_krech.feature.feature.group]
* Laptop
* LG1
* Logolab:
:[https://wiki.elexis.info/Ch.elexis.laborimport.logolab.feature.feature.group https://wiki.elexis.info/Ch.elexis.laborimport.logolab.feature.feature.group]
* MCL:
:[https://wiki.elexis.info/At.medevit.elexis.laborimport.MCL.feature.feature.group https://wiki.elexis.info/At.medevit.elexis.laborimport.MCL.feature.feature.group]
* Medica:
:[https://wiki.elexis.info/Ch.elexis.laborimport.medica.feature.feature.group https://wiki.elexis.info/Ch.elexis.laborimport.medica.feature.feature.group]
* Medics:
:[https://wiki.elexis.info/Ch.elexis.laborimport.medics.v2.feature.feature.group https://wiki.elexis.info/Ch.elexis.laborimport.medics.v2.feature.feature.group]
* Risch
* Risch Bern
* Rothen
* Team W
* Unilabs
:[https://wiki.elexis.info/Ch.elexis.laborimport_unilabs.feature.feature.group https://wiki.elexis.info/Ch.elexis.laborimport_unilabs.feature.feature.group]
* Unilabs Mittelland:
:[https://wiki.elexis.info/Ch.elexis.laborimport_unilabs_mittelland.feature.feature.group https://wiki.elexis.info/Ch.elexis.laborimport_unilabs_mittelland.feature.feature.group]
* Viollier

## Labor (Roche)

Die Funktionen des Laborblatt Roche sind im Prizip gleich wie das normale Laborblatt. Die Darstellung ist etwas anders und einzelne Funktionen fallen weg oder sind zusätzlich vorhanden.

![View-Labor-Roche](https://github.com/elexis/elexis.github.io/assets/1553397/65fd910e-d1b3-435f-a684-52470802aee9)

Je nach Geräteanbindungen und Plugins erscheinen oben in der Leiste mehr oder weniger Symbole.

* Mit dem "Aktualisierungs-Symbol" ![Reset-Knopf](https://github.com/elexis/elexis.github.io/assets/1553397/d95977bd-7f70-42d1-930c-84b023c98a0d)
 kann das Laborblatt aktualisiert werden.
* Mit dem "neue Zeile-Symbol" ![Neue_Zeile-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/030ed2f3-3c6a-4554-b5ae-126cfc3d3eb8)
 kann eine neue Verordnung erstellt werden.
* Mit dem "PDF-Symbol" ![PDF-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/7ede2bbb-91ca-4170-b755-47897125ea17)
 können Sie das Laborblatt als PDF erstellen und anschliessen drucken oder ablegen.
* Mit dem "CSV-Symbol" ![CSV-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/4fca6d45-ab21-4b37-a471-86ae0c7cbbdf)] kann eine CSV-Datei der Laborwerte erstellt werden.
* Um ein Laborblatt auszudrucken, erstellen Sie ein PDF.

* Mit den Datumsfeldern können Sie den Zeitraum, der anzuzeigenden Werte angeben.
* Mit dem "Filter-Symbol" ![Filter-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/5bec1cf9-533a-49b9-94e8-f4e6be9389f4)
 können Sie nach verschiedenen Daten filtern.
* Mit den blauen Pfeilen nach links und rechts können die Spalten verschoben werden, um weitere Spalten anzuzeigen.
* Mit den Pfeilen nach oben und unten können die einzelnen Geräte-Gruppen angezeigt oder eingeklappt werden.
* Das "grüne Plus" ![Grünes_Plus](https://github.com/elexis/elexis.github.io/assets/1553397/b89bade7-b878-494a-b5d9-f8282f62d0b5)
 öffnet eine neue Spalte.
* Für den Import verwenden Sie das "Import-Symbol" ![Import-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/7092d60b-caa4-422d-abb1-f8f8b7a61903).

* Wenn ein Laborparameter numerisch ist, und der eingegebene Wert ausserhalb des Referenzbereichs ist, wird der Wert in rot angezeigt. Sie können diese Anzeige auch manuell ein- und ausschalten, indem Sie den Wert mit der rechten Maustaste anklicken und das Häkchen vor pathologisch setzen oder löschen.
* Im Rechtsklickmenü können Sie auch den Wert editieren oder ganz löschen.
* Und nach einzelnen Daten filtern.

### Verordnung

Die Verodnung funktioniert genau gleich wie im normalen Laborblatt.

### Einstellungen

In den Einstellungen unter ''Laborwerte - Roche Laborblatt'' können Sie diverse Funktionen einstellen.

## Labor neu

Diese View dient dazu, alle Laborwerte anzuzeigen, welche noch nicht als gesehen markiert worden sind, und erlaubt es auch gleich, sie als gesehen zu markieren.

![Labneu1](https://github.com/elexis/elexis.github.io/assets/1553397/04ed2fc9-6346-486f-baf3-095de675c2ad)

* Werte ausserhalb des Referenzbereichs werden rot dargestellt. 
* Man kann gesehene Werte mit einem Häkchen in der Checkbox links markieren. Nach einiger Zeit werden diese dann aus der Liste entfernt (Solange sie noch nicht entfernt sind, kann man die Markierung mit einem erneuten Klick wieder löschen). 
* Mit dem Männchen werden alle Resultate des ausgewählten Patienten als gesehen markiert.
* Mit dem Häckchen werden alle Patientenresultate als gesehen markiert.
* Werte die älter als 96 Stunden sind, werden automatisch aus der Liste entfernt. 
* Wenn man einen Eintrag markiert wird das Laborblatt des betreffenden Patienten aktiviert (sofern eine Labor-View geöffnet ist).

## Medikationsliste


Die Medikationsliste zeigt die aktuelle Medikation des Patienten mit Fixmedikation, Reservemedikation und Symptomatika (Grippemittel etc). Symptomatika  werden 30 Tage nach Verordnung automatisch aus der Liste entfernt. <br />
Die 'Historie' umfasst alle dem Patienten je abgegebenen/rezeptierten Medikamente.

Die Medikationsliste ist ein separates Plugin und ab Elexisversion 3.1 erhältlich.

Eine genaue Anleitung finden Sie separat unter: [https://wiki.elexis.info/Medikamentenliste Medikamentenliste]

## Fixmedikationsliste

In der Fixmedikationsliste sind alle Fix- und Dauermedikationen eines Patienten ersichtlich.

![View-Fixmedikation](https://github.com/elexis/elexis.github.io/assets/1553397/69dbc7e6-d7f0-4556-b4e5-50775a10ede2)

* Sie können Medikamente aus dem Artikel-Fenster oder aus einem Rezept in diese View ziehen oder auch Artikel aus der Fixmedikation in ein Rezept.
* Mit Klick auf "Hinzu..." öffnen Sie die Artikel-View.
* Mit Klick auf "Liste..." erstellen Sie eine Einnahmeliste für den Patienten. Dazu muss eine Textvorlage namens Einnahmeliste existieren, und diese muss an einer Stelle den Platzhalter [Medikamentenliste] enthalten.
* Mit Klick auf "Rezept..." erstellen Sie ein Rezept mit der Dauermedikation. Hierzu muss ebenfalls eine Textvorlage namens Rezept existieren, welche an einer Stelle den Platzhalter [Rezeptzeilen] enthält. 
* Um die Fixmedikation in die Zwischenablage zu speichern klicken Sie auf das "Kopier-Symbol" ![Kopier-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/9d334210-0c3c-4560-8521-e64788d5a948).
* Mit dem "Pillen-Symbol" ![Medikamenteninteraktions-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/8cbb2cf8-95bb-4837-9c1e-508ff93e3878)
 (nur vorhanden wenn Plugin abonniert) können Sie die Medikationen auf Interaktionen testen. (Mehr zum Plugin hier: [https://wiki.elexis.info/At.medevit.elexis.epha.interactions https://wiki.elexis.info/At.medevit.elexis.epha.interactions])
* Mit dem "Swissmedic-Symbol" ![Swissmedic-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/6e3fdf5a-5c1d-4a00-a4df-067db08f0807)
 (nur vorhanden wenn Plugin abonniert) gelangen Sie auf die Swissmedic-Seite. (Mehr zu Swissmedic hier: [https://wiki.elexis.info/At.medevit.elexis.swissmedic https://wiki.elexis.info/At.medevit.elexis.swissmedic] oder hier: [https://wiki.elexis.info/At.medevit.elexis.decision.feature.feature.group https://wiki.elexis.info/At.medevit.elexis.decision.feature.feature.group])

## Impfliste (F.Marty)

Mit dem Impfplan-Plugin können Impfungen eines Patienten eingetragen und nachgetragen werden. Die Darstellung der Impfliste orientiert sich dabei am schweizerischen Impfplan 2013 und kann bei Bedarf ausgedruckt werden.

Eine genaue Anleitung zu der Impfliste von F. Marty finden Sie im nachfolgenden Link: [https://wiki.elexis.info/At.medevit.elexis.impfplan.feature.feature.group https://wiki.elexis.info/At.medevit.elexis.impfplan.feature.feature.group]

## Impfplan (G.Weirich)
Dieses Plugin erfasst Impfungen, erinnert an Impfungen und lässt Impfdaten ausdrucken.

**Konfiguration**
Sie finden die Einstellungsseite unter “Klinische Hilfsmittel/Impfplan”. Diese Maske dient dazu, alle Impfungen, welche 
bei Ihnen in Gebrauch sind, zu definieren.

![Impfplan-1](https://github.com/elexis/elexis.github.io/assets/1553397/f690466a-3663-4a72-8e12-c159456b6548)

Mit “Hinzu” können Sie eine Impfung erfassen (Dasselbe Fenster öffnet sich auch, wenn Sie auf eine bereits erfasste Impfung doppelklicken):

![Impfplan-2](https://github.com/elexis/elexis.github.io/assets/1553397/a52f7faf-1b27-4e4c-9e86-fd34ef898076)

Unter “Name” geben Sie den Namen der Impfung ein. Der Name kann von Ihnen frei gewählt werden, dient aber dem System dazu, gleichartige 
Impfungen zu erkennen. Wenn Sie also Encepur™ und FSME-Immun™ beide mit dem Namen “FSME” bezeichnen, dann weiss das System, dass beide 
Impfstoffe dieselbe Impfung betreffen und wird nicht beide vorschlagen. Unter “empfohlenes Alter” geben Sie ein Alter in Wochen, Monaten oder 
Jahren an, für das Sie die Impfung empfehlen. Wenn eine Impfung nicht zu den von Ihnen empfohlenen gehört, lassen Sie dieses Feld leer oder 
geben 0 ein. Wenn es für alle Altersgruppen empfohlen sein soll, geben Sie 0- ein. Die Abstände bezeichnen jeweils immer den Abstand zur vorherigen Injektion.

### Zeitbezeichnungen
Beim Alter und bei den Impfabständen können folgende Kennzeichnungen verwendet werden:

Zeichen | Bedeutung
-- | --
5y- | Ab 5 Jahren
5y-20y | 5-20 Jahre
5m | 5 Monate
5w | 5 Wochen
-5y | bis 5 Jahren
30d-90d | 30-90 Tage

| Anzahl    | Rabatt | Total | 
| -------- | ------- | ----- |
| 1. Arzt  | 0%      | 100%  |
| 2. Arzt  | 30%      | 170%  |
| 3. Arzt  | 40%      | 230%  |
| 4. Arzt  | 40%      | 270%  |
| 5. Arzt  | 50%      | 280%  |
| ab 5. Arzt  | 50%      | 330%  |


<p>Wenn keine Suffix gesetzt wird, wird y angenommen. 5y-10y ist also 
dasselbe wie 5-10. Statt y wird auch j und a als Jahr interpretiert, 
statt w wird auch s als Woche interpretiert.
</p>
<h2><span class="mw-headline" id="Bedienung">Bedienung</span></h2>
<p>Sie finden die Impfplan-View unter “Impfplan”. Im oberen Teil stehen 
die Impfungen, die der aktuell ausgewählte Patient hatte, im unteren 
Teil diejenigen, die empfohlen sind. Rechts oben finden Sie zwei Buttons
 zum Hinzufügen einer Impfung und zum Ausdrucken des Impfplans.
</p>
<div class="thumb tnone"><div class="thumbinner" style="width:580px;"><a href="file:///home/debenath/websites/Elexis.info.wiki/wiki.elexis.info/Datei_Impfplan-4.html" class="image"><img alt="Impfplan-4.png" src="file:///home/debenath/websites/Elexis.info.wiki/wiki.elexis.info/images/4/40/Impfplan-4.png" width="578" height="541" class="thumbimage" data-file-width="578" data-file-height="541"></a>  <div class="thumbcaption"></div></div></div>
<p>Wenn Sie eine neue Impfung hinzufügen wollen, erscheint folgende 
Dialogbox mit allen in “Einstellungen” definierten Impfungen. Wählen Sie
 im oben Teil die gewählte Impfung aus und geben Sie darunter ein Datum 
ein (Sie können mit Klick auf das Dreieckssymbol auch einen Kalender 
aufklappen). Wenn Sie das Datum nicht genau wissen, weil Sie z.B. eine 
Impfanamnese aus der Erinnerung des Patienten erstellen, klicken Sie 
auch das Feld “Datum nur ungefähr” an. Das System weiss dadurch z.B. in 
obigem Beispiel, dass eine Tetanus-Grundimmunisierung irgendwann um 1970
 durchgeführt worden ist, und wird darum keine solche mehr vorschlagen. 
Wenn Sie früher stattgefundne Impfungen dagegen nicht eintragen, würde 
das System immer wieder auf die fehlende Grundimmunisierung hinweisen.
</p>
<div class="thumb tnone"><div class="thumbinner" style="width:537px;"><a href="file:///home/debenath/websites/Elexis.info.wiki/wiki.elexis.info/Datei_Impfplan-3.html" class="image"><img alt="Impfplan-3.png" src="file:///home/debenath/websites/Elexis.info.wiki/wiki.elexis.info/images/4/42/Impfplan-3.png" width="535" height="291" class="thumbimage" data-file-width="535" data-file-height="291"></a>  <div class="thumbcaption"></div></div></div>
<h3><span class="mw-headline" id="Impfliste_ausdrucken">Impfliste ausdrucken</span></h3>
<p>Sie können die Impfliste und die Impfempfehlungen auch ausdrucken. 
Hierfür können Sie eine beliebig gestaltete Systemvorlage verwenden, die
 den Namen “Impfplan” tragen muss und die Platzhalter [Impfungen] und 
[Vorschlag] enthalten kann. Weitere Platzhalter können natürlich wie 
üblich ebenfalls eingesetzt werden.
</p>
<div class="thumb tnone"><div class="thumbinner" style="width:796px;"><a href="file:///home/debenath/websites/Elexis.info.wiki/wiki.elexis.info/Datei_Impfplan-5.html" class="image"><img alt="Impfplan-5.png" src="file:///home/debenath/websites/Elexis.info.wiki/wiki.elexis.info/images/f/fc/Impfplan-5.png" width="794" height="674" class="thumbimage" data-file-width="794" data-file-height="674"></a></div></div>

## Omnivore
Das _Omnivore_ dient dazu, beliebige Dokumente und Dateien einem Patienten zuzuordnen. _Omnivore direct_ ist eine Weiterentwicklung des Omnivore-Plugins.

# Perzentilen V2
In der Perspektive _Perzentilen_ können Sie Daten erfassen wie Gewicht, Grösse, etc. Sie können ein echeckliste ausfüllen und Sie sehen die Perzentilenkurven der Patienten.

### Erfassung
In der View _Perzentilen V2 Erfassung_ sehen Sie das Alter des Patienten. Weiter können Sie die Grösse der Mutter und des Vaters des Kindes eintragen. 

![Perzentilen_Erfassung](https://github.com/elexis/elexis.github.io/assets/1553397/fcda938a-f61c-4d20-9c8d-4999d892b968)

Mit dem _grünen Plus_ ![Grünes_Plus](https://github.com/elexis/elexis.github.io/assets/1553397/11ee98d5-0db2-4de3-b36e-388ab159de50)] können Sie neue Messwerte eintragen, die dann unten in der Liste aufgeführt werden.

![Neue_Perzentilendaten](https://github.com/elexis/elexis.github.io/assets/1553397/e2ad7ebc-566a-4638-80cb-da4c4df59633)

### Checkliste
![Perzentilen_Checkliste](https://github.com/elexis/elexis.github.io/assets/1553397/78e1d673-6a90-4bb7-bf24-22f2fd1be6a9)

In der View _Perzentilen V2 Checkliste_ können Sie mit dem _grünen Plus_ ![Grünes_Plus](https://github.com/elexis/elexis.github.io/assets/1553397/e9e48d65-8da2-4bc4-80d9-d0456a9120f8)
 eine neue Checkliste eröffnen. Mit dieser Liste haben sie eine To Do-Liste mit Sachen die Sie noch machen müssen.

Mit Klick auf eine Zeile können Sie die Pendenz erfolgreich abhacken. Mit einem weiteren Klick wird der Punkt als nicht bestanden markiert. Mit der rechten Maustaste können Sie noch eine Bemerkung hinzufügen, z.B. wie die Pendenz ausgeführt wurde: hat noch Mühe mit..., etc.

Weiter können Sie im Rechtsklick-Menü:

* die Bemerkung löschen
* die Zuordnung zu Konsultationen löschen
* und die ganze Fragebogen/Checkliste löschen

Im _Dropdown_ ![Dropdown-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/7e42d988-dd41-4971-9ff3-4fcc5ed096bf)] können Sie auch noch eine CSV-Datei importieren.

### Perzentilenkurven
Auf der rechten Seite sehen Sie die Perzentilen-Kurven anhand der eingetragenen Messwerten.

![Perzentilen-Kurven](https://github.com/elexis/elexis.github.io/assets/1553397/87326d29-f146-4961-b3ae-d9b84e0c360a)

Mit den _Männchen-Symbolen_ oben rechts können Sie die Kurven für 0-60 Monate oder 1-18 Jahre anzeigen lassen.

Um die Grafiken zu drucken klicken Sie auf das _Drucker-Symbol_ ![Drucker-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/2044551f-c6f0-43bd-aa83-66dd826a63d9). Mit dem Symbol daneben können Sie die Grafik auch als png-Datei exportieren.

# Reminder/Pendenzen
Die Nutzung ist sehr vielfältig:
Zum Beispiel: zu erledigende Terminaufgebote, Erinnerungen an ein Telefonat, wichtige Hinweise bei der Terminvergabe (immer 30min einschreiben), usw.
Aber auch Erinnerungen die keinen Zusammenhang mit einem Patienten haben.

In den Pendenzen können diverse Erinnerungen in der KG des Patienten eingerichtet werden. Die Art der Erinnerung kann selbst definiert werden. Von sehr aufdringlich, wie ein Popup nach dem Einloggen, bis zu Erinnerungen die nur ersichtlich sind beim Öffnen der KG des betroffenen Patienten.

Diese Anleitung finden Sie auch separat unter: [https://wiki.elexis.info/Pendenzen_im_Elexis Pendenzen im Elexis]

## Elexisversion 3.0.25 und 3.1

Diese Anleitung bezieht sich auf die Darstellung der Pendenzen, die es in **3.0.25** und **3.1** gibt.

Die Anleitung für 3.2 finden Sie unter [https://wiki.elexis.info/Arbeiten_mit_Elexis#Elexisversion_3.2 Elexisversion 3.2].

### Einstellungen zu den Pendenzen
_Datei => Einstellungen => Anwender => Pendenzen_

![Pendenzgruppen_3 1](https://github.com/elexis/elexis.github.io/assets/1553397/112a6fce-4077-4035-b615-b20d28858f5f)

Die Pendenzen können in drei Gruppen eingeteilt werden. (1)

* Geplant

* Fällig

* Überfällig   

Mit Doppelklick auf die jeweilige Gruppe, können Farben hinterlegt werden. Die Pendenzen werden dann je nach Status in diesen Farben angezeigt.

![Pendenzen_Farbe_ändern](https://github.com/elexis/elexis.github.io/assets/1553397/9c094452-9fec-472c-a086-e7d983675b01)

Das Häckchen bei ''"Patienten-Wechsel bezogene Reminder immer anzeigen"'' führt dazu, dass Popup-Meldungen auch angezeigt werden, wenn die "Pendenzen-View" geschlossen ist.

Es kann zudem gewählt werden, wie die Pendenz angezeigt wird. Zur Auswahl stehen:

* Name

* Vorname

* Patienten Nummer

Mit den Pfeilen (2) können die Label hinzugefügt oder entfernt werden.

* Name:

![Pendenz_Name](https://github.com/elexis/elexis.github.io/assets/1553397/3babd5ab-55b6-43ae-a603-035a648d8fd3)

* Name, Vorname, PatientNr.:

![Pendenz_Name_Vorname_Nr](https://github.com/elexis/elexis.github.io/assets/1553397/6fb73fb3-2cd2-4db3-b319-b85ddb186ce2)

### Neue Pendenz erstellen
Zuerst muss die View Pendenzen geöffnet werden. Über das „View-öffnen-Icon". ![View-öffnen_Icon](https://github.com/elexis/elexis.github.io/assets/1553397/6e0d97d3-d205-4087-91b4-d57c85fde0a7) Entweder bei (1) den Namen der View eingeben oder durch die gewünschten Ordner klicken.

![Show_View_Pendenzen](https://github.com/elexis/elexis.github.io/assets/1553397/6f11447b-ca5b-4eed-a314-54595b09d032)

In der View neue Pendenz eröffnen mit dem grünen Plus

![Neue_Pendenz_eröffnen_3 1](https://github.com/elexis/elexis.github.io/assets/1553397/b21d62ab-f165-44de-beda-5595ac8ad8fa)

![Pendenzen-erstellen-3 1](https://github.com/elexis/elexis.github.io/assets/1553397/a5f82a9f-8cdc-41be-bc1f-c82510d3e412)

(1) Im Textfeld wird die Beschreibung eingetragen

(2) Bei der "Aktion der Fälligkeit" kann eingerichtet werden wie die Pendenz angezeigt werden soll:
* Anzeigen nur beim Patienten = Die Pendenz wird nur in der KG des Patienten angezeigt
* Immer in Pendenzen eintragen = Pendenz wird in der Pendenzenliste aller Patienten angezeigt
* Popup beim Auswählen des Patienten = wird der Patient angewählt, erscheint ein Fenster mit der Erinnerung
* Popup beim Einloggen = Nach dem Einloggen im Elexis erscheint ein Fenster mit der Erinnerung 
(3) Status definieren

Je nach Status werden die in den Einstellungen gewählten Farben angezeigt.

(4) Zuständigkeit auswählen
* Die Pendenz wird nur bei dem Zuständigen angezeigt. z.B. Ist sie der MPA zugewiesen, sieht kein Arzt die Pendenz in seiner Liste.

(5) Kein Patientenbezug
* Es können auch Erinnerungen für die Ärzte und MPAs eingetragen werden die nichts mit einem Patienten zu tun haben. Dafür muss nur das Häckchen bei "Kein Patientenbezug" gesetzt werden. z.B. Briefkasten leeren. 

Mit „OK“ wird die Pendenz gespeichert.

### Pendenz öffnen
In der View „Pendenzen“ kann die gewünschte Pendenz mit Doppelklick geöffnet und verändert werden.

![Pendenz_öffnen_3 1](https://github.com/elexis/elexis.github.io/assets/1553397/c32414a0-54d1-4c7d-ac21-62c9a272b549)

### Darstellung Pendenzen
![Darstellung_Pendenzen_ändern_3 1](https://github.com/elexis/elexis.github.io/assets/1553397/ddca6f92-b90a-4e2b-b821-251753eec0fd)

Über das „Dropdown-Symbol“ ![Dropdown-Icon](https://github.com/elexis/elexis.github.io/assets/1553397/96bb7567-9561-4ded-ab0b-2e52254aea8b), kann die Darstellung geändert werden.

Durch anwählen von _Nur fällige_, _Von mir erstellte_ und _Fremde_ werden die Pendenzen entsprechend angezeigt.

### Patient aktivieren
Mit Klick auf das „grüne Männchen“ 

![Patient_aktivieren](https://github.com/elexis/elexis.github.io/assets/1553397/44737b85-aacb-49f9-931a-2ee7ad7896f2)

über „rechter Mausklick“ in der Pendenzübersicht (1),wird der angewählte Patient aktiviert. Das heisst man befindet sich danach in dessen KG.

![Patient_aktivieren_Symbol](https://github.com/elexis/elexis.github.io/assets/1553397/4cb5a60c-dccf-4c43-8f52-d2a6e33f0b0d)

## Elexisversion 3.2
Diese Anleitung bezieht sich auf die Darstellung der Pendenzen, die es ab der Version _3.2.0_ gibt.
### Einstellungen zu den Pendenzen
_Datei => Einstellungen => Anwender => Pendenzen_

![Pendenzgruppen](https://github.com/elexis/elexis.github.io/assets/1553397/cd150100-c5b1-4f2e-a852-e780e692ef5c)

Die Pendenzen können in vier Gruppen eingeteilt werden. (1)

* Offen                                                   

* In Bearbeitung

* Fällig

* Überfällig

Die restlichen Einstellungen sind gleich wie unter Pendenzen 3.0.25 und 3.1

### Neue Pendenz erstellen
Zuerst muss die View Pendenzen geöffnet werden. Über das „View-öffnen“ Icon. ![View-öffnen](https://github.com/elexis/elexis.github.io/assets/1553397/f901ff7b-90c7-4cb9-8f24-72c2589d83bd) Entweder bei (1) den Namen der View eingeben oder durch die gewünschten Ordner klicken.

![Show_View_Pendenzen](https://github.com/elexis/elexis.github.io/assets/1553397/01e641ff-f773-4b83-ae8d-1bf880a31a45)

In der View neue Pendenz eröffnen mit dem grünen Plus

![Neue_Pendenz_eröffnen](https://github.com/elexis/elexis.github.io/assets/1553397/94607197-f78b-432a-9189-93aba6f1ea85)

![Pendenz_erstellen](https://github.com/elexis/elexis.github.io/assets/1553397/48ae8b0e-62e2-4b53-a623-3b11184bbc99)

![Anzeige_Pendenz_auswählen](https://github.com/elexis/elexis.github.io/assets/1553397/841a420c-4b3b-4d6e-84b2-6277bc802ee3)

(1)	Im Betreff wird eine Kurzbeschreibung gemacht, im Feld darunter dann die genaue Beschreibung.
(2)	Auswählen wann die Pendenz angezeigt werden soll.
* Anzeigen nur beim Patienten = Die Pendenz wird nur in der KG des Patienten angezeigt
* Immer in Pendenzen eintragen = Pendenz wird in der Pendenzenliste aller Patienten angezeigt
* Popup beim Auswählen des Patienten = wird der Patient angewählt, erscheint ein Fenster mit der Erinnerung
* Popup beim Einloggen = Nach dem Einloggen im Elexis erscheint ein Fenster mit der Erinnerung
(3)	Status definieren
* Je nach Status werden die, in den Einstellungen gewählten Farben angezeigt.
(4)	Dringlichkeit wählen. Die verschiedenen Dringlichkeitsstufen sortieren die Pendenzen nach Dringlichkeit und verändern wie folgt die Schrift der Pendenz:
* Niedrig -> hellgrau
* Normal -> normal
* Hoch -> fett

![Pendenz_Dringlichkeit](https://github.com/elexis/elexis.github.io/assets/1553397/36ee8be6-e5c3-43fb-84f1-fab6a2429263)

![Pendenz_Typ_auswählen](https://github.com/elexis/elexis.github.io/assets/1553397/7ae1942a-48e9-4816-a500-a698bffcc59c)

(5)	Pendenz-Typ einstellen
Mit den verschiedenen Pendenz-Typen können die Pendenzen mit Symbolen ergänzt werden.

![Pendenz-Typ_Icons](https://github.com/elexis/elexis.github.io/assets/1553397/df027165-509b-42f6-90bf-20bf174f5772)

(6)	Zuständigkeit auswählen
Die Pendenz wird nur bei dem Zuständigen angezeigt. z.B. Ist sie der MPA zugewiesen, sieht kein Arzt die Pendenz in seiner Liste.
(7)	Kein Patientenbezug

Es können auch Erinnerungen für die Ärzte und MPAs eingetragen werden die nichts mit einem Patienten zu tun haben. Dafür muss nur das Häckchen bei "Kein Patientenbezug" gesetzt werden. z.B. Briefkasten leeren.

Mit „OK“ wird die Pendenz gespeichert.
### Pendenz öffnen
In der View „Pendenzen“ kann die gewünschte Pendenz mit Doppelklick geöffnet und verändert werden.

![Pendenz_öffnen](https://github.com/elexis/elexis.github.io/assets/1553397/df8882fd-b0df-4ac2-bb6a-9874ef9661da)

## Darstellung der Pendenzen

![Darstellung_Pendenzen_ändern](https://github.com/elexis/elexis.github.io/assets/1553397/e9ff40e2-9cfd-4a04-8681-a26ec6881beb)

![Darstellung_Pendenzen_ändern_Symbol](https://github.com/elexis/elexis.github.io/assets/1553397/cbc54846-2914-4df4-ac09-3d2739c3a218)

Über das „Dreieck-Symbol“ oder „rechte Mausklick“ in den Pendenzen, kann die Darstellung geändert werden. Standardmässig werden alle Pendenzen angezeigt, durch anwählen der Pendenz-Typen (Symbole) werden sie ausgeblendet. 

Nur fällige, Von mir erstellte und Fremde werden angezeigt sobald sie angewählt sind (genau umgekehrt).
(1)	Zum Beispiel Erinnerungen an Terminvereinbarungen sollen nicht angezeigt werden.

### Patient aktivieren
Mit Klick auf das „grüne Männchen“ ![Patient_aktivieren_Symbol](https://github.com/elexis/elexis.github.io/assets/1553397/139a8eac-3627-4120-9048-38dbc54b295e)
 oder „rechter Mausklick“ in der Pendenzübersicht (1), wird der angewählte Patient aktiviert. 

Das heisst man befindet sich danach in dessen KG.

![Patient_aktivieren](https://github.com/elexis/elexis.github.io/assets/1553397/d455c283-3787-426d-9590-53264c01dd00)

# Datenbankverbindung neu einrichten
Im Elexis können Sie über _Datei - Verbindung_  eine neue Datenbank hinzufügen.
Wenn das aus bestimmten Gründen nicht geht oder Sie die Verbindung komplett löschen wollen, folgen Sie der untenstehenden Anleitung.
## Windows
Gehen Sie an den Rechner an dem die Datenbankverbindung neu eingerichtet werden soll. Ist der Rechner nicht vor Ort muss per Teamviewer darauf zugegriffen werden.
Öffnen Sie „Windows ausführen“ indem Sie die Windows-Taste und R drücken und geben Sie ''regedit'' ein.

![Windows_ausführen_regedit](https://github.com/elexis/elexis.github.io/assets/1553397/3561bf71-5655-40c8-a04f-e31ead3ee096)

![Regedit_Verbindung](https://github.com/elexis/elexis.github.io/assets/1553397/5caeba54-96e6-417c-92ac-e0b01f559600)

Die Verbindung wird in der Registry unter dem laufenden User gespeichert, daher:  ''HKEY_CURRENT_USER => Software => JavaSoft => Prefs => ch => elexis'', dort dann den ganzen Ordner "verbindung" löschen.

Anschliessend Elexis starten und die Verbindung wiederherstellen:

MySQL
* Datenbank: elexis
* User: elexisuser
* PW: elexis
## Mac
Reset Elexis Preferences on OS X

1.	Clean /Users/home/elexis/localCfg*

2.	Remove /Users/home/Library/Preferences/ch.elexis.*

3.	Remove /Users/home/Library/Preferences/ch.medelexis.*

4.	Reboot, there seems to be a cache issue ([http://nethack.ch/2014/03/30/quick-tip-flush-os-x-mavericks-plist-file-cache/ http://nethack.ch/2014/03/30/quick-tip-flush-os-x-mavericks-plist-file-cache/] resp. [https://apple.stackexchange.com/questions/129489/how-do-i-delete-java-application-preferences https://apple.stackexchange.com/questions/129489/how-do-i-delete-java-application-preferences])