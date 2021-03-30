# Deutschsprachige Dokumentation

* Allgemeines zu dem Werkzeug
  * Was ist Sinn und Zweck dieses Werkzeugs?
  * Wie erfolgt die Zuordnung der Bestellnummern zu den Bauteilen im Schaltplan?
  * Allgemeine Hinweise zur Notation
* Die Bestellnummerndatei
* Die Stücklistendatei und ihre Abhängigkeit vom CAD-System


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

### Wie erfolgt die Zuordnung der Bestellnummern zu den Bauteilen im Schaltplan?
Aus dem Schaltplan wird eine Stückliste im csv-Format exportiert. Für die CAD-Systeme „KiCAD“ und „EAGLE“ sind entsprechende BOM_Skripte enthalten, für andere CAD-Systeme sind diese (selbst) zu entwickeln.
Für die Funktionsweise des Programms werden folgende Eigenschaften aus der Stückliste benötigt (je nach CAD-System heißen diese unterschiedlich, für Details siehe entspr. Abschnitt in der Doku):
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
Um die Auswahl möglichst weit einzuschränken, können dem Bauteil im Schaltplan weitere Informationen hinzugefügt werden. Dazu wird die „Value“-Eigenschaft entsprechend erweitert (für Details siehe Doku).
Damit die Bestellnummern jedoch richtig zugeordnet werden können, müssen auch die Bestellnummern Informationen über das entsprechende, zu dieser Bestellnummer gehörende Bauteil, enthalten. Dies wird durch entsprechend formatierte Listen erreicht.

### Allgemeine Hinweise zur Notation
Viele der in der Dokumentation verwendeten Schlüsselwörter sind veränderbar. In Summe gibt es vier Python-Dateien („definitions.py“, „settings.py“, „setup.py“, „language.py“), welche die definierten Schlüsselwörter enthalten. Der Anwender hat auf diesem Weg die Möglichkeit, diese bei Bedarf anzupassen.
Die Dateien haben folgende Bedeutung:
* definitions.py: Allgemeine Definitionen, wie bspw. für das Parsen der Dateien usw. Normalerweise sollten hier keine Anpassungen vorgenommen werden bzw. notwendig sein.
* settings.py: Hier werden grundlegende Einstellungen bezüglich des CAD-Systems, aus welchem die Stückliste exportiert wurde, getroffen.
* setup.py: Hier werden Einstellungen vorgenommen, welche die GUI und die zu erstellenden Bestelllisten betreffen.
* language.py: Enthält die den Nutzer angezeigten Strings in der entsprechenden Sprache

Im Verlauf der Dokumentation werden die Schlüsselwörter immer durch Angabe der Datei, gefolgt vom durch „/“ getrennten Variablennamen, gefolgt vom Standardwert in eckigen Klammern, referenziert.
Die Angabe „definitions.py/DBKW_COMMENT“ [„#“] bedeutet demzufolge, dass das Schlüsselwort in der Variable „DBKW_COMMENT“ in der Datei „definitions.py“ definiert ist und standardmäßig den Wert „#“ trägt.
Im Rahmen der Dokumentation werden für das Bestelllistenwerkzeug die Bezeichnungen „(Bestelllisten)Werkzeug“, „Bestelllistengenerator“ und „Programm“ synonym verwendet, je nachdem, welche Bezeichnung im jeweiligen Fall passender erscheint.