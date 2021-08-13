# Deutschsprachige Dokumentation

* [Allgemeines zu dem Werkzeug][1]
  * [Was ist Sinn und Zweck dieses Werkzeugs?][1_1]
  * [Welche Voraussetzungen werden benötigt?][1_4]
  * [Wie erfolgt die Zuordnung der Bestellnummern zu den Bauteilen im Schaltplan?][1_2]
  * [Allgemeine Hinweise zur Notation][1_3]
* [Anwendung][4]
  * [Ausführen einer mitgelieferten Beispielstückliste][4_1]
  * [Ausführen mit mitgeliefertem KiCAD-Projekt][4_2]
  * [Eigene csv-Stückliste mit eigenen Bestellnummerndateien][4_3]
* [Die Benutzeroberfläche][5]
  * [Bedienelemente][5_1]
  * [Bedeutung der Farben][5_2]
  * [gruppierte / nicht gruppierte Anzeige][5_3]
* [Aufbau der Bestellnummerndatei][2]
  * [Bedingung an den Dateinamen][2_1]
  * [Grundstruktur][2_2]
  * [Der Definitionsbereich][2_3]
  * [Der Listenbereich][2_4]
  * [zulässige Einheitenprefixe][2_4b]
  * [Mehrere Bestellnummern für ein Stücklistenbauteil][2_5]
  * [Mehr als eine Textdatei pro Bauteilkategorie][2_6]
  * [Aufbau der Stücklistendatei][2_7]
  * [Auflösen der Abhängigkeit vom CAD-System][2_8]
  * [Symbole denen keine Bestellnummer zugeordnet werden soll][2_9]
* [Anpassung der Benutzeroberfläche][3]
  * [Standardverzeichnisse][3_1]
  * [Bauteilkategorien][3_2]
  * [Lieferanten und deren lieferantenabhängige Bestellliste][3_3]
  * [zusätzliche Attribute][3_4]
  * [Bestellnummernübersicht][3_5]

[1]:#Allgemeines-zu-dem-Werkzeug
[1_1]:#Was-ist-Sinn-und-Zweck-dieses-Werkzeugs
[1_2]:#Wie-erfolgt-die-Zuordnung-der-Bestellnummern-zu-den-Bauteilen-im-Schaltplan
[1_3]:#Allgemeine-Hinweise-zur-Notation
[1_4]:#Welche-Voraussetzungen-werden-benötigt
[2]:#Aufbau-der-Bestellnummerndatei
[2_1]:#Bedingung-an-den-Dateinamen
[2_2]:#Grundstruktur
[2_3]:#Der-Definitionsbereich
[2_4]:#Der-Listenbereich
[2_4b]:#zulässige-Einheitenprefixe
[2_5]:#Mehrere-Bestellnummern-für-ein-Stücklistenbauteil
[2_6]:#Mehr-als-eine-Textdatei-pro-Bauteilkategorie
[2_7]:#Aufbau-der-Stücklistendatei
[2_8]:#Auflösen-der-Abhängigkeit-vom-CAD-System
[2_9]:#Symbole-denen-keine-Bestellnummer-zugeordnet-werden-soll
[3]:#Anpassung-der-Benutzeroberfläche
[3_1]:#Standardverzeichnisse
[3_2]:#Bauteilkategorien
[3_3]:#Lieferanten-und-deren-lieferantenabhängige-Bestellliste
[3_4]:#zusätzliche-Attribute
[3_5]:#Bestellnummernübersicht
[4]:#Anwendung
[4_1]:#Ausführen-einer-mitgelieferten-Beispielstückliste
[4_2]:#Ausführen-mit-mitgeliefertem-KiCAD-Projekt
[4_3]:#Eigene-csv-Stückliste-mit-eigenen-Bestellnummerndateien
[5]:#Die-Benutzeroberfläche
[5_1]:#Bedienelemente
[5_2]:#Bedeutung-der-Farben
[5_3]:#gruppierte--nicht-gruppierte-Anzeige

## Allgemeines zu dem Werkzeug

### Was ist Sinn und Zweck dieses Werkzeugs?
Dieses Werkzeug ist entwickelt worden, um Bauteilen eines Schaltplans eine entsprechende (herstellerabhängige) Bestellnummer zuzuordnen. Die Bestellnummern müssen zuvor durch den Anwender in einer entsprechend formatierten Datei bereitgestellt werden.
Dieses Werkzeug durchsucht NICHT die verschiedensten Distributoren nach passenden Teilen! Diese Suche ist durch den Anwender selbst zu erledigen. Jedoch hilf das Werkzeug, bereits bekannte Bestellnummern aus vorherigen Bestellungen bzw. Projekten wiederzuverwenden.
Darüber hinaus soll es helfen, die Verwaltung von Bestellnummern von den Bauteilbibliotheken zu entkoppeln. D.h. dieses Werkzeug ist unabhängig von dem jeweiligen CAD-System, welches zur Erstellung des Schaltplans verwendet wurde.
Um zu beurteilen, ob dieses Werkzeug dem Anwender von Nutzen ist, sollten folgende Fragen beantwortet werden:
* Hat man sich schon mal folgende Frage gestellt: „Bauteil xy habe ich doch schon mal verwendet, wo hatte ich das nur bestellt?“
* Ich möchte nicht jedes Mal wieder die Bestellnummern von Bauteilen suchen, die ich sehr häufig verwende!
* Hat man sich beim Löten der Platine schon mal die Frage gestellt: „Welche Bestellnummer hatte doch gleich dieses Bauteil?“

Wenn man mind. eine der zuvor genannten Fragen mit „Ja“ beantworten kann, dann könnte dieses Werkzeug eine Hilfe sein.

[nach oben](#deutschsprachige-dokumentation)

### Welche Voraussetzungen werden benötigt?
Dieses Programm ist eine Python3-Anwendung. Um es zu verwenden, muss [Python3](https://www.python.org/) installiert sein.
Darüber hinaus wird `python3-pyqt5` für die grafische Benutzeroberfläche benötigt.

Nachdem beides installiert wurde, muss nur die `main.py `ausgeführt werden.

[nach oben](#deutschsprachige-dokumentation)

### Wie erfolgt die Zuordnung der Bestellnummern zu den Bauteilen im Schaltplan?
Aus dem Schaltplan wird eine Stückliste im csv-Format exportiert. Für die CAD-Systeme „KiCAD“ und „EAGLE“ sind entsprechende BOM_Skripte enthalten, für andere CAD-Systeme sind diese (selbst) zu entwickeln.
Für die Funktionsweise des Programms werden folgende Eigenschaften aus der Stückliste benötigt (je nach CAD-System heißen diese unterschiedlich, für Details siehe [Auflösen der Abhängigkeit vom CAD-System][2_8]):
* „Ref“: Referenz bzw. Name des Bauteils im Schaltplan. Bsp.:
  * R101
  * C58
  * U3
* „Value“: Wert des Bauteils bzw. Typ-Bezeichner, abhängig von der Art des Bauteils. Bsp.:
  * Widerstand (R), Kondensator (C), Spule (L): 1k8, 10n, 18u
  * andere Bauteile (z.B. IC‘s): ADA4610, LM358
* „Package“: Gehäuse bzw. Footprint des Bauteils. Bsp.:
  * 0603
  * SOIC8

Auf Basis dieser drei Angaben des Stücklistenbauteils wird nun versucht, aus einer Liste mit bekannten Bestellnummern alle passenden Einträge zu finden, welche zu dem Stücklistenbauteil passen. Wird in der Liste mit den Bestellnummern mehr als ein Eintrag gefunden, so kann der Anwender nachher zwischen diesen auswählen.
Um die Auswahl möglichst weit einzuschränken, können dem Bauteil im Schaltplan weitere Informationen hinzugefügt werden. Dazu wird die „Value“-Eigenschaft entsprechend erweitert (für Details siehe [Aufbau der Bestellnummerndatei][2]).
Damit die Bestellnummern jedoch richtig zugeordnet werden können, müssen auch die Bestellnummern Informationen über das entsprechende, zu dieser Bestellnummer gehörende Bauteil, enthalten. Dies wird durch entsprechend formatierte Listen erreicht.

[nach oben](#deutschsprachige-dokumentation)

### Allgemeine Hinweise zur Notation
Viele der in der Dokumentation verwendeten Schlüsselwörter sind veränderbar. In Summe gibt es vier Python-Dateien (`definitions.py`, `settings.py`, `setup.py`, `language.py`), welche die definierten Schlüsselwörter enthalten. Der Anwender hat auf diesem Weg die Möglichkeit, diese bei Bedarf anzupassen.
Die Dateien haben folgende Bedeutung:
* `definitions.py`: Allgemeine Definitionen, wie bspw. für das Parsen der Dateien usw. Normalerweise sollten hier keine Anpassungen vorgenommen werden bzw. notwendig sein.
* `settings.py`: Hier werden grundlegende Einstellungen bezüglich des CAD-Systems, aus welchem die Stückliste exportiert wurde, getroffen.
* `setup.py`: Hier werden Einstellungen vorgenommen, welche die GUI und die zu erstellenden Bestelllisten betreffen.
* `language.py`: Enthält die den Nutzer angezeigten Strings in der entsprechenden Sprache

Im Verlauf der Dokumentation werden die Schlüsselwörter immer durch Angabe der Datei, gefolgt vom durch `/` getrennten Variablennamen, gefolgt vom Standardwert in eckigen Klammern, referenziert.
Die Angabe `definitions.py/DBKW_COMMENT [„#“]` bedeutet demzufolge, dass das Schlüsselwort in der Variable `DBKW_COMMENT` in der Datei `definitions.py` definiert ist und standardmäßig den Wert `#` trägt.
Im Rahmen der Dokumentation werden für das Bestelllistenwerkzeug die Bezeichnungen „(Bestelllisten)Werkzeug“, „Bestelllistengenerator“ und „Programm“ synonym verwendet, je nachdem, welche Bezeichnung im jeweiligen Fall passender erscheint.

[nach oben](#deutschsprachige-dokumentation)

## Anwendung

### Ausführen einer mitgelieferten Beispielstückliste
* Start der Anwendung durch Ausführen der `main.py` mit Klick auf `Stückliste` eine der Beispielstücklisten aus dem mitgelieferten Ordner `Example` auswählen
* mit Klick auf `Bestellnummern` den mitgelieferten Ordner `Partlists` auswählen, `Suche Paare` anklicken
* gelbe Zeilen anklicken, um unterschiedliche Vorschläge anzeigen zu lassen
* `generiere Bestelllisten` anklicken
* Ordner `Examples` öffnen, dort befinden sich dann die erstellten Bestelllisten

[nach oben](#deutschsprachige-dokumentation)

### Ausführen mit mitgeliefertem KiCAD-Projekt
* das Beispielprojekt im Ordner `Example/FT232_UART_USB` mit KiCAD öffnen
* den Schaltplan des Projektes öffnen
* in Eeschema die Schaltfläche `BOM` anklicken
* mit Klick auf `+` das mitgelieferte BOM-Skript `bom_partlist_csv.py` aus dem Ordner `BOM-Scripts` hinzufügen
* das hinzugefügte Skript auswählen, in der Befehlszeile „%O“ durch „%O.csv“ ersetzen, damit das Dateiformat auf csv festgelegt wird
* `Generate` anklicken
* im Ordner `Example/FT232_UART_USB` befindet sich nun die csv-Datei
* weiter wie unter [Ausführen einer mitgelieferten Beispielstückliste][4_1] beschrieben

[nach oben](#deutschsprachige-dokumentation)

### Eigene csv-Stückliste mit eigenen Bestellnummerndateien
* Bestellnummerndateien anlegen (mitgelieferte Dateien können als Vorlage genutzt werden)
* Stückliste aus Schaltplan erzeugen (für KiCAD siehe „Ausführen mit mitgeliefertem KiCAD-Projekt“)
* nun weiter wie unter [Ausführen einer mitgelieferten Beispielstückliste][4_1]

[nach oben](#deutschsprachige-dokumentation)

## Die Benutzeroberfläche

### Bedienelemente
Schaltfläche **Stückliste**: Auswahl der zu verwendenden Stückliste im csv-Format. Für die Systeme KiCAD und EAGLE befinden sich im Ordner `BOM_Scripts` die Skripte, um die Stückliste im erforderlichen Format zu exportieren.

Schaltfläche **Bestellnummern**: Auswahl des Ordners, in welchem die Bestellnummerndateien liegen.

Auswahlliste CAD-System: Aus dieser Liste wird das CAD-System gewählt, von welchem die csv-Stückliste exportiert wurde. In dieser Liste tauchen alle in `settings.py` definierten Systeme auf. Anhand dieser Auswahl erfolgt die unter [Auflösen der Abhängigkeit vom CAD-System][2_8] beschriebene notwendige Anpassung an das CAD-System, mit welchem der Schaltplan erstellt wurde.

Checkbox **Bauteile gruppieren**: Je nach Zustand der Checkbox wird entweder jedes Stücklistenbauteil in einer eigenen Zeile dargestellt (nicht angehakt) oder aber es werden gleiche Stücklistenteile als Gruppe (angehakt – gruppiert) dargestellt. Siehe [gruppierte / nicht gruppierte Anzeige][5_3]!

Schaltfläche **generiere Bestelllisten**: Erstellt anhand der getroffenen Auswahl die lieferantenspezifischen Bestelllisten.

Schaltfläche **gleiche Zuordnung zusammenfassen**: Ein Klick auf diese Schaltfläche fast Gruppen gleicher Stücklistenbauteile (`Value` & `Package`) und gleicher zugeordneter Bauteile zusammen, sofern es zusammenfassbare Gruppen gibt. Siehe [gruppierte / nicht gruppierte Anzeige][5_3]

Schaltfläche **Suche Paare**: Nachdem die Stückliste und der Ordner mit den Bestellnummern gewählt wurde, wird nach Drücken dieser Schaltfläche nach passenden Paaren gesucht. 

Schaltfläche **Schließen**: Beendet die Anwendung

[nach oben](#deutschsprachige-dokumentation)

### Bedeutung der Farben
* grüne Zeile: Es wurde nur exakt ein zum Stücklistenbauteil passendes Teil in den Bestellnummerndateien gefunden.
* gelbe Zeile: Es wurden mehrere zu dem Stücklistenbauteil passende Teile in den Bestellnummerndateien gefunden. Klicken auf den gelben Bereich öffnet eine Liste mit allen gefundenen Teilen.
* rotes Attribut: Hinweis, dass die Auswahl des Attributes für ein Teil der Gruppe vom angezeigten Zustand abweicht. Einzeltteildarstellung (Haken bei Bauteile gruppieren entfernen) wählen, um die Attribute der einzelnen Teile anzuzeigen

[nach oben](#deutschsprachige-dokumentation)

### gruppierte / nicht gruppierte Anzeige
In der nicht gruppierten Darstellung (kein Haken gesetzt) wird jedes Stücklistenteil mit dem entsprechend zugeordneten Bauteil aus den Bestellnummerndateien in einer eigenen Zeile dargestellt. In dieser Darstellung kann die Zuordnung zu jedem Stücklistenteil angepasst werden. 
In der gruppierten Darstellungen (Haken gesetzt) werden gleiche Teile zusammengefasst. „Gleiche Teile“ im Sinne der Gruppierung sind Stücklistenbauteile mit gleichem Wert in den Eigenschaften „Bauteilwert“ `Value` und „Gehäuse“ `Package`, sowie dem gleichen zugeordneten Bauteil aus den Bestellnummerndateien. Werden Änderungen in dieser Darstellungsform vorgenommen, so gelten diese für alle Teile der Gruppe. 
Das reine Umschalten zwischen gruppierter und nicht gruppierter Darstellung beeinflusst die Attribute bzw. Bauteilzuordnungen nicht.
Wird für ein einzelnes Teil, welches zuvor in der gruppierten Darstellung einer Gruppe angehörte, in der Einzelteildarstellung das zugeordnete, zu bestellende Teil angepasst, sodass es von den anderen Teilen der Gruppe abweicht, so wird dieses Teil beim erneuten Gruppieren aus der vorherigen Gruppe ausgruppiert, und in eine eigene oder andere passende Gruppe verschoben.
Wird in der Einzelteildarstellung jedoch nur ein Attribut geändert (Checkbox) so führt dies nicht zur Ausgruppierung.
Durch mehrfaches Anpassen der Zuordnungen und daraus resultierendem Ausgruppieren gefolgt von weiteren Zuordnungsänderungen kann es dazu kommen, dass es mehrere Gruppen gleicher Stücklistenbauteile und gleich zugeordneter Bauteile aus den Bestellnummerndateien gibt. Mit der Schaltfläche „gleiche Zuordnungen zusammenfassen“ können diese Gruppen wieder vereinigt werden.
Ein Beispiel soll der Verdeutlichung dienen:
In der Stückliste gibt es fünf gleiche Widerstände R1 – R5. Die Paarsuche liefert aus den Bestellnummerndateien die beiden passenden Teile T1 und T2. Standardmäßig würde somit den Teilen R1 – R5 der Gruppe die Bestellnummer T1 zugeordnet. Nun entscheidet sich der Nutzer in der Einzelteilzuordnung, die vorgegebene Zuordnung T1 für R5 auf T2 zu ändern. Wählt der Nutzer nun wieder die gruppierte Darstellung, so sieht er zwei Gruppen, nämlich R1 – R4 mit der Zuordnung T1 sowie die zweite „Gruppe“ bestehend aus R5 mit der Zuordnung T2. Zu späterer Zeit entscheidet sich der Nutzer nun, auch der Gruppe R1-R4 das Teil T2 zuzuweisen. Somit haben nun beide Gruppen die gleiche Zuweisung. Durch einen Klick auf die Schaltfläche „gleiche Zuordnungen zusammenfassen“ würden diese beiden Gruppen nun wieder zu einer Gruppe R1 – R5 mit der Zuweisung T2 zusammengefasst werden.

[nach oben](#deutschsprachige-dokumentation)

## Aufbau der Bestellnummerndatei

### Bedingung an den Dateinamen
Damit eine Textdatei als Liste mit Bestellnummern vom Bestelllisten-Werkzeug erkannt und korrekt interpretiert wird, muss es zwei Bedingungen den Dateinamen betreffend erfüllen.
Um die Datei überhaupt für die Auswertung zu berücksichtigen, muss sie das Schlüsselwort `definitions.py/DBKW_DATABASEFILE [„partlist“]` im Dateinamen enthalten. Alle Dateien, die dieses Schlüsselwort enthalten, werden vom Programm berücksichtigt, alle anderen nicht.
Die zweite Bedingung ist ein zweites Schlüsselwort, welches im Dateinamen enthalten sein kann (aber nicht muss!). In der Datei `setup.py` kann der Anwender verschiedene Kategorien von Bauteilen definieren, wie bspw. Widerstände, Kondensatoren usw. Für jede Kategorie gibt es ein Schlüsselwort (Variable `setup.py/<Kategorie>/keyword_database_file`), welches die Zugehörigkeit der Textdatei zu der jeweiligen Kategorie kennzeichnet. Für die Bauteilkategorie `Widerstände` lautet dieses Schlüsselwort standardmäßig `resistor`. Eine Textdatei mit Bestellnummern, welche bspw. den Dateinamen `partlist_resistor_0603.txt` trägt, würde also der Bauteilkategorie Widerstände zugeordnet.
Enthält eine Textdatei keines der für die Kategorien definierten Schlüsselwörter, so wird diese automatisch der Kategorie `Others` zugeordnet.

[nach oben](#deutschsprachige-dokumentation)

### Grundstruktur
Innerhalb der Textdatei gibt es zwei Bereiche. Einerseits den Definitionsbereich, in dem die Bauteileigenschaften allgemeingültig definiert werden und andererseits den eigentlichen Listenbereich.
Der Definitionsbereich wird durch zwei Schlüsselwörter abgegrenzt. Eingeleitet wird der Definitionsbereich mit dem Schlüsselwort `definitions.py/DBKW_DEFINE_PROPERTIES [„DEFINE_PROPERTIES“]`. Beendet wird er mit dem Schlüsselwort `definitions.py/DBKW_DEFINE_END [„ENDDEFINE“]`.
Wo sich der Definitionsbereich innerhalb der Textdatei befindet, ist grundsätzlich egal, es empfiehlt sich aber, diesen am Beginn der Datei zu platzieren.
Kommentarzeilen müssen mit dem Schlüsselwort `definitions.py/DBKW_COMMENT [„#“]` eingeleitet werden und können an jeder Stelle innerhalb der Textdatei stehen.
Der Bereich, welcher letztendlich die Auflistung der Bestellnummern enthält, ist nicht weiter gekennzeichnet. Im Prinzip zählt alles, was nicht zum Definitionsbereich gehört, zum Listenbereich.
Der Listenbereich dient letztendlich der Definition von Bauteilen (diese Bauteile sind nicht zu verwechseln mit den Bauteilen der Stückliste!). Alle so definierten Bauteile zusammen bilden quasi eine Art Datenbank. Aus dieser so gewonnenen „Datenbank“ werden später die Teile gesucht, welche zu den Bauteilen der Stückliste passen.
Die Beschreibung der (Datenbank)Bauteile erfolgt anhand der im Definitionsbereich definierten Eigenschaften.
Für den Listenbereich gibt es zwei zwei mögliche Eintragungen. Entweder, es wird einer Eigenschaft ein konkreter Wert zugewiesen, der für alle nachfolgenden Teile gilt (Gruppierung) oder es wird ein Teil definiert.
Ob es sich um eine Zuweisung einer Eigenschaft oder die Definition eines Bauteils handelt, hängt vom gewählten Trennzeichen ab. Die Verwendung von `definitions.py/DBKW_SEPARATOR_PROPERTY [„:“]` kennzeichnet eine Eigenschaftszuweisung, das Trennzeichen `definitions.py/DBKW_SEPARATOR_ELEMENT [„;“]` hingegen bedeutet eine Teiledefinition. Beabsichtigt der Nutzer die Anpassung der Zeichen, so hat er dafür Sorge zu tragen, dass die beiden Trennzeichen unterscheidbar sind!

[nach oben](#deutschsprachige-dokumentation)

### Der Definitionsbereich
Im Definitionsbereich werden die Eigenschaften der (Datenbank)Bauteile innerhalb der Textdatei erstmals allgemein definiert. Nur Eigenschaften, welche innerhalb dieses Definitionsbereiches stehen, dürfen im späteren Verlauf der Textdatei genutzt werden, andernfalls kommt es zu einer Fehlermeldung.
Die Definition einer Eigenschaft besteht aus folgenden Komponenten:
1. Name der Eigenschaft
2. Typ der Eigenschaft (Erläuterung folgt weiter unten)
3. Symbol innerhalb der „Value“-Eigenschaft des Stücklistenbauteils
4. Standardwert der Eigenschaft

Eine korrekte Definition beinhaltet entweder nur die Punkte 1 & 2 oder aber alle 4! Dabei darf keine der Komponenten leer bleiben. Getrennt werden die Komponenten mit dem Schlüsselwort `definitions.py/DBKW_SEPARATOR_PROPERTY [„:“]`.
Am Ende der Definitionssektion befindet sich ein Eintrag, der die Reihenfolge der Eigenschaften definiert, welche später in jeder Zeile des Listenbereichs für die Teiledefinition verwendet werden.
In dieser Zeile sollten nur diejenigen Eigenschaften stehen, welche nur für ein Teil gelten. Bspw. wird jede Bestellnummer nur einmal vergeben. Andere Eigenschaften, wie bspw. der Lieferant, der Gehäusetyp o.Ä., sollten **NICHT** in dieser Zeile angegeben werden, da ansonsten jeder Eintrag im Listenbereich immer die Angabe dieser redundanten Eigenschaften erfordert. Somit ließen sich Bauteile nicht gruppieren. Die Eigenschaften werden durch das Trennzeichen `definitions.py/DBKW_SEPARATOR_ELEMENT [„;“]` getrennt.

An dieser Stelle ein Beispiel, um die Nachvollziehbarkeit zu unterstützen. Es handelt sich um die standardmäßige Definition für Widerstände:
```
# define PROPERTIES
DEFINE_PROPERTIES
VALUE:UNIT
PACKAGE:SUBSTRING
ORDNUM:STRING
DISTRIBUTOR:STRING
POWER:NUMBER_MIN:W:0.125
TOLERANCE:NUMBER_MAX:%:10
MANNUM:STRING
COMMENT:STRING
# entry properties
VALUE;ORDNUM;COMMENT
ENDDEFINE
```
In dem Beispiel ist folgendes zu erkennen:
* der Abschnitt beginnt mit einem Kommentar
* Beginn und Abschluss des Definitionsbereichs durch entspr. Schlüsselwort
* es werden folgende Eigenschaften definiert:
  * VALUE → Bauteilwert
  * PACKAGE → Gehäuseformat
  * ORDNUM → Bestellnummer
  * DISTRIBUTOR → Lieferant, für welchen die Bestellnummer gilt
  * POWER → Verlustleistung des Widerstandes, Symbol: W, Standardwert: 0.125(W)
  * TOLERANCE → Bauteiltoleranz, Symbol: %, Standardwert: 10(%)
  * MANNUM → Herstellernummer, Herstellerbezeichnung des Bauteils
  * COMMENT → Kommentar zum Bauteil, z.B. Mindestbestellmenge o.Ä.
* ein Eintrag zur Definition eines Datenbankbauteils besteht aus den Eigenschaften
  * VALUE
  * ORDNUM
  * COMMENT


##### Die Eigenschaftstypen (Punkt 2 der Eigenschaftsdefinition)
Jeder Eigenschaft muss bei deren Definition ein Typ zugewiesen werden. Anhand dieses Typs wird festgelegt, wie diese Eigenschaft durch das Programm zu verwerten ist. Folgende Typen sind möglich:

**STRING**: Die Eigenschaft wird als einfache Zeichenkette interpretiert. Wird eine als String definierte Eigenschaft zweier Teile verglichen, so muss der **GESAMTE** String identisch sein, damit die Eigenschaft als identisch gilt. Dieser Typ bietet sich bei allen Eigenschaften an, welche letztendlich eine Beschreibung repräsentieren.

**SUBSTRING**: Im Prinzip identisch zu STRING, nur mit der Ausnahme, dass es bei einem Vergleich dieser Eigenschaft zweier Bauteile genügt, wenn der String im Vergleichstring enthalten ist. Er muss nicht notwendigerweise identisch sein. Ein Beispiel hierfür sei die Eigenschaft `PACKAGE`. In KiCAD bspw. lautet die Gehäusebibliothek (Footprint) für Widerstände `Resistor_SMD:R_0603_1608Metric`. Damit nun nicht jedes Mal die gesamte Bibliotheksbezeichnung abgeschrieben werden muss, wird `PACKAGE` als Substring definiert und im Listenbereich lediglich `PACKAGE:0603` angegeben. Da `0603` ein Teilstring der KiCAD-Bibliothek ist, gelingt die Zuordnung dennoch.

**NUMBER_MAX**: Die Eigenschaft wird als Zahl interpretiert, Werte kleiner oder gleich der Zahl sind passend. Beim Vergleich des Stücklistenbauteils mit dem Datenbankbauteil wird der Wert des Stücklistenbauteils als Maximalwert angenommen. D.h. alle Werte kleiner oder gleich dem Wert des Stücklistenbauteils erfüllen die Vergleichsbedingung. Ein Beispiel hierfür sei die Bauteiltoleranz. Es dürfen ausschließlich Ziffern und die englische Notation verwendet werden.

**NUMBER_EQUAL**: Die Eigenschaft wird als Zahl interpretiert und der Wert muss bei Vergleichen exakt übereinstimmen. Ein Beispiel hierfür sei der Widerstandswert oder der Kapazitätswert. Es dürfen ausschließlich Ziffern und die englische Notation verwendet werden.

**NUMBER_MIN**: Die Eigenschaft wird als Zahl interpretiert, Werte größer oder gleich gelten als passend. Beim Vergleich des Stücklistenbauteils mit dem Datenbankbauteil wird der Wert des Stücklistenbauteils als Minimum angenommen. Alle Werte größer oder gleich dem Wert des Stücklistenbauteils erfüllen die Vergleichsbedingung. Ein Beispiel hierfür sei die Verlustleistung von Widerständen oder die Spannungsfestigkeit von Kondensatoren. Es dürfen ausschließlich Ziffern und die englische Notation verwendet werden.

**UNIT**: Die Eigenschaft wird als Zahl interpretiert. Im Unterschied zum NUMBER_MIN/EQUAL/MAX werden hier die Einheitsprefixe (z.B. k, µ, M)  berücksichtigt. Dieser Typ sollte nur für die Eigenschaft „VALUE“ genutzt werden, sofern diese einen Wert symbolisiert (z.B. 1k8, 10n).
Die verwendbaren Einheitenprefixe sind unter `definitions.py/UNIT_PREFIX` definiert und können bei Bedarf entsprechend erweitert werden. Bei Vergleichen verhält sich dieser Typ wie „NUMBER_EQUAL“.

##### Das „Value“-Symbol und der Standardwert (Punkte 3 & 4 der Definition)
Grundsätzlich wird davon ausgegangen, dass die Eigenschaft `VALUE` (Bauteilwert) in der Stückliste entweder eine konkrete Typbezeichnung enthält (z.B. bei IC‘s) oder aber den numerischen Bauteilwert beschreibt (z.B. Widerstandswert 1k8). Allerdings sind oftmals noch weitere Eigenschaften bei der Auswahl des richtigen Bauteils zu berücksichtigen. Bei Widerständen bspw. wären die Verlustleistung oder die Toleranz solche Eigenschaften.
Der Standardwert definiert nun den Wert der Eigenschaft, der angenommen wird, wenn die Stückliste keine weiteren Informationen enthält. Gemäß obigen Beispiel würde dies bedeuten, dass Widerstände grundsätzlich mindestens (NUMBER_MIN) 0.125W Verlustleistung aushalten müssen und dabei maximal (NUMBER_MAX) 10% Toleranz haben dürfen. Nun kann es für einzelne Teile aber notwendig sein, diese Grenzen anzupassen. Wird im Schaltplan bspw. ein Widerstand benötigt, der nur 1% Toleranz anstelle der standardmäßigen 10% aufweisen darf, so kann diese Information in die Value-Eigenschaft des Stücklistenbauteils aufgenommen werden. Das Symbol, welches diese Information codiert ist eben jenes, welches bei der Eigenschaftsdefinition als Punkt 3 angegeben werden muss. Die Zusatzinformation wird im Schaltplan unter Verwendung des Trennzeichens `definitions.py/BOMKW_SEPARATOR_VALUE [„/“]` an den `VALUE`-Wert angehangen.
Ein Beispiel:
Wird dem Widerstand im Schaltplan der Wert `1k8` zugeordnet, so sucht das Programm nach allen Widerständen, welche max. 10% Toleranz aufweisen und mind. 0.125W Verlustleistung abhalten. Ein Bauteilwert von `1k8/1%/0.5W` hingegen würde nur Widerstände erlauben, welche mind. 0.5W Verlustleistung bei maximal 1% Toleranz erlauben.
Zusammenfassend lässt sich festhalten: Das Symbol einer Eigenschaft definiert jene Zeichenkette, nach welcher der Bauteilwert durchsucht wird, um den entspr. Standardwert der Eigenschaft anzupassen.

[nach oben](#deutschsprachige-dokumentation)

### Der Listenbereich
Im Listenbereich werden die Bauteile der Datenbank definiert. Wie bereits erwähnt, gibt es zwei Mögliche Arten von Einträgen. Dem Hinterlegen von Eigenschaften mit konkreten Werten, die für alle nachfolgende Teiledefinitionen gelten, sowie eben jene Teiledefinitionen.
Durch die Trennung von Eigenschaft und Teiledefinition lassen sich so Bauteile gruppieren, sodass nicht jeder Eintrag alle Eigenschaften enthalten muss. Ein Beispiel aus einer Teiledatei für kondensatoren soll der Veranschaulichung dienen:
```
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Farnell
DISTRIBUTOR:Farnell
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
DIELECTRIC:X7R
TOLERANCE:10
PACKAGE:0603

VOLTAGE:16
1u;1650837;C0603C105K4RACTU;KEMET 10+

VOLTAGE:25
330n;2627440;MC0603B334K250CT;MULTICOMP PRO 10+

VOLTAGE:50
10n;2581043;C0603C103M5RACTU;KEMET 10+
56n;1865538;C0603C563K5RACTU;KEMET 10+
100n;2581046;C0603C104M5RACTU;KEMET 10+
```

* die ersten 9 Zeilen haben folgende Bedeutung:
  * alle nachfolgend definierten Datenbankbauteile haben den Lieferanten „Farnell“
  * alle nachfolgend definierten Datenbankbauteile haben ein Dielektrikum vom Typ „X7R“
  * alle nachfolgend definierten Datenbankbauteile haben eine Gehäuseform vom Typ „0603“
  * alle nachfolgend definierten Datenbankbauteile haben eine Spannungsfestigkeit von 16V
* in Zeile 10 folgt nun die Definition des ersten Datenbankbauteils (hier ein Kondensator)
  * Kapazität: 1u
  * Bestellnummer: 1620837
  * Herstellerbezeichnung: C0603C105K4RACTU
  * Kommentar: KEMET 10+ (→ Hersteller Kemet, Mindestmenge 10 St.)
* Zeile 12 ändert die Eigenschaft der Spannungsfestigkeit aller nachfolgenden Teile auf 25V
* in Zeile 13 folgt die Definition des zweiten Teils
  * Kapazität: 330n
  * Bestellnummer: 2627440
  * Herstellerbezeichnung: MC0603B334K250CT
  * Kommentar: MULTICOMP PRO 10+
* usw.

Die Eigenschaften, welche durch eine Teiledefinition beeinflusst werden, wurden im Definitionsbereich in der letzten Zeile definiert!
Durch dieses kurze Beispiel werden in Summe 5 Kondensatoren unterschiedl. Spannungsfestigkeit und Kapazität definiert, ohne das dabei bestimmte Eigenschaften wie. bspw. der Lieferant, in jeder Teiledefinition enthalten sein musste.

[nach oben](#deutschsprachige-dokumentation)

### zulässige Einheitenprefixe
Nachfolgend sind alle in den Bestellnummerndateien verwendbare Prefixe aufgeführt. Wird kein Prefix benötigt, kann stattdessen das Einheitensymbol verwendet werden (z.B. 120R für einen 120Ohm-Widerstand). Das Einheitensymbol darf jedoch nicht als Ersatz für das Dezimaltrennzeichen verwendet werden, der Einheitenprefix hingegen doch! Wird ein Einheitenprefix verwendet, sollte das Einheitensmybol nicht verwendet werden.

Falsch: 4R7, 1.8kR, 1kR8
Richtig: 4.7R oder 4700m (Milliohm), 1.8k oder 1k8

Bei der Suche nach passenden Bauteilen werden aus der Zeichenkette, welche den Bauteilwert representiert (z.B. 120R), alle Zeichen entfernt, die werder eine der Ziffern 0-9, ein (Dezimal)Punkt oder eine der aufgeführten zulässigen Einheitenprefixe sind. D.h. der Bauteilwert 47R wird genauso wie 4R7 als 47 interpretiert! Deshalb sollte das Einheitensymbol nicht als Dezimaltrennzeichen verwendet werden. Der Widerstandswert 1k8 hingegen wird, da k als Prefix definiert ist, korrekt ausgewertet.

Einheitenprefix und dessen Faktor
* P   - peta    - 1.000.000.000.000.000
* T   - tera    - 1.000.000.000.000
* G   - giga    - 1.000.000.000
* M   - mega    - 1.000.000
* Meg - mega    - 1.000.000
* k   - kilo    - 1.000
* h   - hekto   - 100
* da  - deka    - 10
* d   - dezi    - 1/10
* c   - centi   - 1/100
* m   - milli   - 1/1.000
* µ   - micro   - 1/1.000.000
* u   - micro   - 1/1.000.000
* n   - nano    - 1/1.000.000.000
* p   - pico    - 1/1.000.000.000.000
* f   - femto   - 1/1.000.000.000.000.000
[nach oben](#deutschsprachige-dokumentation)

### Mehrere Bestellnummern für ein Stücklistenbauteil
Gelegentlich kann es notwendig sein, dass zu einem Teil im Schaltplan bzw. der Stückliste mehrere Komponenten bestellt werden müssen. Darunter fallen bspw. Steckverbinder, wo oftmals das Gegenstück zum Platinenbauteil benötigt wird oder aber Komponenten, zu denen zusätzlich Montagematerial benötigt wird, wie es bspw. bei an Gehäuse befestigten Komponenten der Fall sein kann.
In einem Solchen Fall enthält die Zeile der Teildefinition alle notwendigen Bestellnummern, die mit Hilfe des Trennzeichens `definitions.py/DBKW_SEPARATOR_ORDNUM [„&“]` verknüpft werden. Bei der Herstellernummer widerum wird lediglich immer nur das Teil angegeben, welches auf die Platine gelötet wird, da für den fertiger nur die Bauteile von Interesse sind, welche auf die Platine gelötet werden.
Als Beispiel hierfür diene eine Stecker-Buchse-Kombination:
```
PSS_254_8G;PSS 254/8G & PSK 254/8W;22272081;PSK Stecker gerade + Buchse
```
Hinweis: An dieser Stelle muss unterschieden werden, für welchen Zweck das Bestelllistenwerkzeug genutzt werden soll. Geht es um die Erstellung einer Bestellliste für eine selbst zu lötende Platine, so sind die Bestellnummer(n) und der Lieferant entscheidend. Soll hingegen eine Platine inkl. Bestückung bei einem Lieferanten geordert werden, so interessiert in diesem Fall die Herstellernummer. Für den Fertiger sind nur die zu montierenden Bauteile und deren Herstellerbezeichnung von Interesse, nicht die Bestellnummer und der Lieferant, da die meisten Fertiger eigene Lieferanten haben. Aus diesem Grund wird auch immer nur eine Herstellernummer angegeben!

[nach oben](#deutschsprachige-dokumentation)

### Mehr als eine Textdatei pro Bauteilkategorie
Grundsätzlich können (je Bauteilkategorie) beliebig viele Dateien angelegt werden. Die Zuordnung zur entsprechenden Bauteilkategorie erfolgt anhand der Schlüsselwörter im Dateinamen (siehe oben). D.h. es könnte bspw. eine Datei `partlist_capacitor_cerco.txt` mit ausschließlich Keramikkondensatoren und eine Datei `partlist_capacitor_tantal.txt` mit ausschließlich Tantalkondensatoren geben, wenn dies dem Nutzer sinnvoll erscheint.
Es müssen jedoch folgende Dinge bedacht werden:
Erstens benötigt jede Datei den entsprechenden Definitionsbereich. Werden innerhalb des Definitionsbereichs (logischerweise) gleiche Eigenschaften verwendet, müssen diesen auch die gleichen Symbole und Standardwerte zugewiesen werden. Andernfalls kommt es zu einer Fehlermeldung.
Zweitens wird für die Datenbankbauteile die Vereinigungsmenge der Bauteileigenschaften bestimmt. D.h. bevor die Datenbank gefüllt wird, werden zuerst die Definitionssektionen aller Dateien der Bauteilkategorie gelesen und alle darin enthaltenen Eigenschaften gesammelt.
Ein Beispiel:
In Datei `partlist_capacitor_1.txt` werden die Eigenschaften `Prop1`, `Prop2` und `Prop3` definiert, in Datei `partlist_capacitor_2.txt` hingegen `Prop1`, `Prop2` und `Prop4`. Alle Kondensatoren der Datenbank haben dann die Eigenschaften `Prop1`, `Prop2`, `Prop3` und `Prop4`.
Ein Zusammenfassen der Eigenschaften über Bauteilkategorien hinweg geschieht nicht. D.h. die Angaben im Definitionsbereich einer Kondensator-Datei `partlist_capacitor_cerco.txt` haben keinen Einfluss auf die Eigenschaften bspw. der Widerstände.

[nach oben](#deutschsprachige-dokumentation)

## Die Stücklistendatei und die Abhängigkeit vom CAD-System
Die Stücklistendatei (BOM) dient als Schnittstelle zwischen dem CAD-System, mit welchem der Schaltplan erstellt wurde und dem Bestelllistengenerator. Die Stückliste ist im csv-Format bereitzustellen.

[nach oben](#deutschsprachige-dokumentation)

### Aufbau der Stücklistendatei
Für das Programm sind zwei Bereiche der Stückliste entscheidend:
* der Abschnitt, in welchem die Namen Bauteileigenschaften definiert sind (Header)
* der Abschnitt, in dem die Stücklistenbauteile definiert sind

Beide Bereiche werden durch entsprechende Schlüsselwörter eingeleitet und beendet. Alles, was außerhalb dieser beiden Bereiche steht, wird ignoriert.
Der erste Bereich mit den Eigenschaftsnamen (Header) wird mit dem Schlüsselwort `definitions.py/BOMKW_DEFINE_PROPERTIES [„DEFINE_PROPERTIES“]` eingeleitet und mit dem Schlüsselwort `definitions.py/BOMKW_DEFINE_END [„EDDEFINE“]` beendet. Für den zweiten Bereich mit den Bauteildefinitionen verhält es sich äquivalent, nur dass der Bereich das Einleitungsschlüsselwort `definitions.py/BOMKW_DEFINE_DATA [„DEFINE_DATA“]` besitzt.
An dieser Stelle ein Beispiel, welches aus einem KiCAD-Schaltplan mit Hilfe des mitgelieferten BOM-Skripts erzeugt wurde:
```
"DEFINE_PROPERTIES"
"Ref";"Qnty";"Value";"Cmp name";"Footprint";"Description";"Vendor"
"ENDDEFINE"
"DEFINE_DATA"
"J101,J103";"2";"PSS_254_8G";"Conn_01x08";"Connector_Molex:Molex_KK-254_AE-6410-08A_1x08_P2.54mm_Vertical";"Generic connector, single row, 01x08, script generated (kicad-library-utils/schlib/autogen/connector/)";""
"J102";"1";"MKDS-1,5-2";"Conn_01x02";"TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-2_1x02_P5.00mm_Horizontal";"Generic connector, single row, 01x02, script generated (kicad-library-utils/schlib/autogen/connector/)";""
"J104";"1";"PSS_254_4G";"Conn_01x04";"Connector_Molex:Molex_KK-254_AE-6410-04A_1x04_P2.54mm_Vertical";"Generic connector, single row, 01x04, script generated (kicad-library-utils/schlib/autogen/connector/)";""
"J105,J106,J107,J108,J109,J110,J111,J112,J113";"9";"PinHeader_01x02";"Conn_01x02";"Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical";"Generic connector, single row, 01x02, script generated (kicad-library-utils/schlib/autogen/connector/)";""
"ENDDEFINE"
```
Die Trennzeichen der csv-Datei sind ebenfalls in Variablen definiert. Das Trennzeichen `definitions.py/BOMKW_DELIMITER [„;“]` dient der Trennung der Spalten, wohingegen das Trennzeichen `definitions.py/BOMKW_SEPARATOR_ELEMENT [„,“]` zur Trennung mehrerer Referenzen innerhalb der Referenzspalte (siehe erste Zeile: `J101,J103`) dient.

[nach oben](#deutschsprachige-dokumentation)

### Auflösen der Abhängigkeit vom CAD-System
Die Namen der Eigenschaften sind üblicherweise abhängig vom verwendeten CAD-System. In KiCAD bspw. wird die Gehäuseeigenschaft „Footprint“ genannt, wohingegen EAGLE den Namen „Package“ verwendet. Auf der anderen Seite nutzt KiCAD „Ref“ für die Referenzeigenschaft (=Bauteilname im Schaltplan), EAGLE stattdessen „Part“.
Innerhalb des Programms müssen jedoch einheitliche Namen verwendet werden. Um diesen Konflikt aufzulösen, muss das verwendete CAD-System in der Datei `settings.py` konfiguriert werden. In der Datei `settings.py` befindet sich eine Liste `SYSTEMS`, in welcher die einzelnen CAD-Systeme definiert werden. Jedes der Systeme bekommt einen eigenen Eintrag. Die Systeme KiCAD und EAGLE sind hier standardmäßig eingepflegt und können als Vorlage verwendet werden.
Unter `definitions.py/BOMKW_PART_PROPERTIES [[„ref“, „value“, „package“]]` sind die im Programm verwendeten Eigenschaftsnamen als eine Liste aufgeführt. Bei der Definition des verwendeten CAD-Systems muss der Anwender die entsprechenden Eigenschaftsnamen des CAD-Systems der Variablen `settings.py/<CAD-Name>/BOMKW_REQ_PROPERTIES` in der gleichen Reihenfolge zuordnen.
Das Programm prüft beim Einlesen der Stückliste, ob die unter dieser Variablen definierten Eigenschaften vorhanden sind und ordnet deren Werte dann den nominellen Eigenschaften aus `definitions.py/BOMKW_PART_PROPERTIES` zu.
Ein Beispiel soll dies verdeutlichen:

|Name der Eigenschaft im Programm|... in KiCAD|... in EAGLE|
|-----------|---------|---------|
|ref	    |ref      |part     |
|value      |value    |value    |
|package    |footprint|package  |

#### Wichtige Anmerkung:
Die Variable `settings.py/BOMKW_REG_PROPERTIES []` sollte leer bleiben! Die Eintragung der Eigenschaftsnamen muss unter dem jeweiligen CAD-System erfolgen! Die bereits definierten Systeme für KiCAD und EAGLE sollten das verdeutlichen.

[nach oben](#deutschsprachige-dokumentation)

### Symbole denen keine Bestellnummer zugeordnet werden soll
Es kann vorkommen, dass ein Schaltplan bzw. die Stückliste „Bauteile“ enthält, denen keine Bestellnummer zugeordnet werden kann oder soll. Darunter fallen bspw. Testpins für Oszilloskope (KiCAD-Symbol `TP`) oder Befestigungslöcher in der Platine (KiCAD-Symbol `H`).
Um diese Elemente von vornherein auszuschließen, können bestimmte Bauteilbezeichner in eine Liste zu ignorierender Symbole aufgenommen werden.
In `settings.py/REF_SYM_IGNORE []` können Bezeichner hinzugefügt werden, die unabhängig vom CAD-System ignoriert werden sollen. Unter `settings.py/<CAD-Name>/REF_SYM_IGNORE []` können dann die CAD-System abhängigen Bezeichner eingetragen werden. Für die Systemdefinition von KiCAD bspw. finden sich hier die zuvor erwähnten Bezeichner `H` und `TP`.

[nach oben](#deutschsprachige-dokumentation)

## Anpassung der Benutzeroberfläche
Die Datei `setup.py` dient der Anpassung der Benutzeroberfläche. Hier kann der Anwender Anpassungen vornehmen, um das Programm in geringem Maße an seine Anforderungen anzupassen.

[nach oben](#deutschsprachige-dokumentation)

### Standardverzeichnisse
Unter `setup.py/DEFAULT_DIRECTORY [„“]` kann der Anwender den Ordnerpfad zu seinen Listen mit den Bestellnummern angeben. Somit muss nicht erst nach jedem Programmstart der Ordner mit den Listen gewählt werden, da dies üblicherweise immer der gleiche sein wird.
In die Variable `setup.py/DEFAULT_FILE [„“]` kann ein Dateipfad auf eine csv-Datei eingetragen werden. Diese Möglichkeit wurde hauptsächlich während der Programmerstellung genutzt, kann durch den Anwender aber dahingehend umgewidmet werden, um bspw. editierte Bestellnummerndateien auf Verarbeitbarkeit zu prüfen.
Mit der Variable `setup.py/LANGUAGE [„de“]` kann die Sprache der Benutzeroberfläche festgelegt werden. Deutsch und Englisch sind vorhanden, weiter Sprachen können unter `languages.py` hinzugefügt werden.

[nach oben](#deutschsprachige-dokumentation)

### Bauteilkategorien
Die Variable `setup.py/PTI` enthält eine Liste aller Bauteilkategorien, die der Anwender unterscheiden möchte. Durch Hinzufügen/Entfernen von Einträgen in diese/aus dieser Liste kann der Anwender die Bauteilkategorisierung feingliedriger/grobgliedriger gestalten.
Die Definition einer Bauteilkategorie benötigt folgende Informationen:
* `part_type`: Programminterner Bezeichner der Kategorie, sollte der (engl.) Bezeichnung der Bauteilkategorie entsprechen (z.B. `resistor`).
* `requested_properties`: Eigenschaften, welche zwingend in **JEDER** Bestellnummerndatei enthalten sein müssen. Hier kann der Anwender alle Eigenschaften aufführen, die er für notwendig erachtet und zur Entscheidungsfindung benötigt. Alle hier eingetragenen Eigenschaften **MÜSSEN** in **JEDER** der Kategorie zugeordneten Bestellnummerndatei enthalten sein. Enthält/Enthalten eine/mehrere/alle Bestellnummerndateien zusätzliche Eigenschaften, als die hier definierten, so ist dies kein Problem (vgl. die Eigenschaft `COMMENT` in den standardmäßig enthaltenen Dateien).
* `reference_symbols`: Eine Liste an Symbolen/Bezeichnern. Die Bauteile des Schaltplans bzw. der Stückliste, die einen der in dieser Liste definierten Bezeichner (z.B. `R`) im Namen (z.B. `R101`) tragen, werden dadurch dieser Bauteilkategorie (hier Widerstand) zugeordnet. Die Liste kann mehrere Symbole enthalten.
* `keyword_database_file`: Teil des Dateinamen einer Bestellnummerndatei, damit sie als Bestellnummerndatei dieser Kategorie zählt (vgl. Abschnitt Aufbau Bestellnummern-Dateien)
* `description`: Der hier eingetragene String wird auf der Benutzeroberfläche als Kategorieüberschrift verwendet (z.B. `Widerstand`).

Neben den so definierten Kategorien gibt es eine weitere, automatisch angelegte Kategorie `Others`. Dieser Kategorie werden alle Stücklistenbauteile bzw. Bestelllistendateien zugeordnet, welche nicht zu einer vom Anwender definierten Bauteilkategorie passen.
Für jede Bauteilkategorie werden unter `requested_properties` die für diese Kategorie erforderlichen Eigenschaften eingetragen. Die für die automatisch generierte Kategorie `Others` erforderlichen Eigenschaften sind in `setup.py/PTI_REQ_PROPERTIES [[„value“, „ordNum“, „package“, „distributor“]]` definiert. Diese Eigenschaften sind das Minimum, welche auch für alle anderen Kategorien erforderlich ist. Andernfalls ist eine Zuordnung Stücklistenbauteil (`value`, `package`) ↔ Bestellnummer/Lieferant (`ordNum`, `distributor`) nicht möglich. Sollte in einer vom Anwender definierten Bauteilkategorie eine der unter `setup.py/PTI_REQ_PROPERTIES` definierten Eigenschaften fehlen, kommt es zu einer Fehlermeldung.

[nach oben](#deutschsprachige-dokumentation)

### Lieferanten und deren lieferantenabhängige Bestellliste
Die Variable `setup.py/DOC` ist eine Liste von Lieferanten, für die eine Formatierungsanweisung für die Erstellung der lieferantenspezifischen Bestellliste hinterlegt ist.
Hintergrund der Formatierungsanweisung ist, dass so für jeden Lieferanten eine entsprechend formatierte Bestellliste erzeugt wird, die direkt in den Warenkorb des Lieferanten geladen werden kann. Der Aufbau einer solchen Bestellliste unterscheidet sich von Lieferant zu Lieferant. Für jeden Lieferanten, sofern Teile von diesem benötigt werden, wird am Ende eine Bestellliste erstellt.
Wird innerhalb einer Bestellnummerndatei ein Lieferant angegeben, zu welchem **KEIN** Eintrag in der Lieferantenliste vorhanden ist, so wird die unter `default` definierte Formatierung angewendet.
Folgende Formatierungsangaben sind vorzunehmen:
    • `distributor`: Name des Lieferanten, wie er auch in den Bestellnummerndateien genutzt wird (Groß-/Kleinschreibung egal)
    • `header`: Entscheidung, ob die erste Zeile der Liste (Spalten)Überschriften (Header) enthalten soll oder nicht
    • `header_text`: Zu verwendende Spaltenüberschriften, sofern `header` auf `True` gesetzt wurde. Wird an dieser Stelle `None` angegeben, während `header` auf `True` steht, so wird als Spaltenüberschriften der Parameter `properties` verwendet. Mit `header_text` kann somit eine besser lesbare Spaltenüberschrift anstelle der Eigenschaftsnamen definiert werden.
    • `properties`: Reihenfolge der Eigenschaften, die in der Bestellliste aufgeführt werden.
        ◦ die Eigenschaft `ref` (Bauteilname) wird über die Stückliste bereitgestellt
        ◦ die Eigenschaft `qnty` (Menge) wird vom Programm bereitgestellt
        ◦ alle anderen Eigenschaften müssen über die Bestellnummerndateien bereitgestellt werden (Aufgabe des Anwenders)
    • `delimiter`: Trennzeichen zwischen den Spalten/Eigenschaften.
    • `delimiter_references`: Wenn mehrere Bauteile die gleiche Bestellnummer haben (Menge >1) werden diese in der Bestellliste zu einer Zeile zusammengefasst. Die Bauteilnamen (Referenzen) werden mit dem hier definierten Trennzeichen verknüpft.

Die lieferantenspezifische Bestellliste erhält folgenden, zusammengesetzten Namen
```
Stücklistenname_lieferant.txt
```
und wird im Ordner der Stückliste abgelegt. Vorhandene Dateien werden überschrieben!

[nach oben](#deutschsprachige-dokumentation)

### zusätzliche Attribute
In der Bedienoberfläche wir jedem Stücklistenbauteil das entsprechende Teil aus den Bestellnummerdateien gegenübergestellt. Allerdings muss es nicht zwingend erforderlich sein, alle Teile aus der Stückliste zu bestellen, da bspw. auch Restbestände vorhanden sein können.
Um dies abzubilden, können in `setup.py/GUI_ITEM_ATTRIBUTES [{„ignore“:False}]` weitere Attribute hinzugefügt und mit einem Wahr/Falsch-Wert vorbelegt werden. Auf der Benutzeroberfläche tauchen die Attribute je nach Vorbelegung als (un)markiert Checkboxen auf. Verändert der Nutzer eine der Checkboxen innerhalb einer Zeile, sodass diese im Vergleich zum Vorbelegungswert abweicht, wir der entsprechende Eintrag beim Erstellen der Bestelllisten ignoriert.
Standardmäßig enthält das Dict das Attribute `ignore` mit der Vorbelegung False. `ignore` in diesem Sinne bedeutet, dass das Bauteil von der Beschaffung ausgeschlossen werden soll, da entweder Restbestände vorhanden sind, das Teil bereits vorhanden ist bzw. wiederverwendet werden soll o.Ä. Die Vorbelegung ist `False`, was bedeutet, dass grundsätzlich ersteinmal keines der Stücklistenteile von der Beschaffung ausgeschlossen wird. Ändert der Anwender den Wert durch einen Klick auf die Checkbox, sodass dieser von der Vorbelegung abweicht, dann wird das Teil beim Bestelllistenexport übergangen. Alternativ könnte man `ignore:False` auch durch `bestellen:True` ersetzen, ohne dass sich am Ergebnis etwas ändert, da sich lediglich die Semantik der Variable ändert.

[nach oben](#deutschsprachige-dokumentation)

### Bestellnummernübersicht
Neben den lieferantenspezifischen Bestelllisten wird zusätzlich eine Datei angelegt, die für jedes Bauteil der Stückliste einen Eintrag mit den unter `setup.py/SEO` angegebenen Eigenschaften enthält. So kann sich der Anwender, bspw. durch Nutzung der Standardkonfiguration, eine Übersicht generieren lassen, bei welcher für jedes Bauteil Bestellnummer und Lieferant aufgeführt sind. Somit müssen nicht die Bestelllisten durchsucht werden, um herauszufinden, welches Stücklistenbauteil welche Bestellnummer erhalten hat.
Diese Übersicht enthält aus die Bauteile, die auf Grund der geänderten Attribute (siehe Abschnitt zuvor) nicht in die Bestelllisten exportiert wurden.

[nach oben](#deutschsprachige-dokumentation)