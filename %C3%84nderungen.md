Größeren Änderungen an der Datenbank werden in der Tabelle [[geodb changelog]] der opengeodb dokumentiert.


{| border="1" {{prettytable}}
|- class="header"
! id
! datum
! beschreibung
! autor
! version
|-
| 1
| 2003-08-21
| Abkürzungen der Bundesländer auf ISO_3166-2 geändert
| Arne Klempert
| 0.0.6
|-
| 2
| 2003-08-21
| Orte geändert / hinzugefügt: Buchen (Odenwald), Büsingen am Hochrhein, Dornhan, Eislingen/Fils, Esslingen am Neckar, Furtwangen im Schwarzwald, Hagnau am Bodensee, Kirchdorf an der Iller, Rammingen (alle BW)
| Thomas Mack
| 0.0.6
|-
| 3
| 2003-09-20
| Gemeindeschlüssel für Orte im Hochtaunuskreis hinzugefügt
| Arne Klempert
| 0.1.1
|-
| 4
| 2003-09-21
| Ortsteile für D-61462 Königstein im Taunus ergänzt: Falkenstein, Mammolshain, Schneidhain
| Arne Klempert
| 0.1.1
|-
| 5
| 2003-09-21
| Schweizer Kantone in adm0 aufgenommen
| Arne Klempert
| 0.1.1
|-
| 6
| 2003-09-24
| Bremen und Hamburg als Kreisfreie Städte benannt
| Thomas Mack
| 0.1.1
|-
| 7
| 2003-09-24
| Gemeinde Heideblick ergänzt und aktualisiert
| Thomas Mack
| 0.1.1
|-
| 8
| 2003-09-25
| Amt Märkische Schweiz (MOL) vervollständigt.
| Thomas Mack
| 0.1.1
|-
| 9
| 2003-09-27
| AGS für Orte in Sachsen hinzugefügt, ein paar Ortsnamen angepasst.
| Thomas Mack
| 0.1.1
|-
| 10
| 2003-09-28
| Ortsteile für Hamburg hinzugefügt. Dank an Eric-Sven Vesting.
| Arne Klempert
| 0.1.1
|-
| 11
| 2003-09-26
| Bei nicht relevanten Angaben Feld auf NULL gesetzt (statt "-")
| Arne Klempert
| 0.1.1
|-
| 12
| 2003-09-29
| Mülsen (Z), Hartenstein (Z), Wildenfels (Z) korrigiert und vervollständigt
| Thomas Mack
| 0.1.1
|-
| 13
| 2003-09-20
| Datenbankstruktur geändert
| Arne Klempert
| 0.1.1
|-
| 14
| 2003-10-01
| PLZen für Hamburger Ortsteile ergänzt. Dank an Eric-Sven Vesting.
| Arne Klempert
| 0.1.2
|-
| 15
| 2003-10-09
| Tabelle geodb_population hinzugefügt und erste Datensätze eingetragen
| Arne Klempert
| 0.1.2
|-
| 16
| 2003-11-11
| AUR, WTM, NI, FRI, SHG komplettiert und korrigiert soweit Daten vorhanden waren
| Thomas Mack
| 0.1.2
|-
| 17
| 2003-12-15
| Ein paar AGS hinzugefügt und wenige Fehlerbereinigungen
| Thomas Mack
| 0.1.2
|-
| 18
| 2004-02-04
| - SHK-Hartmannsdorf: falsche PLZ &lt;br />- SHG-Sachsenhagen war doppelt &lt;br />- SHG-Messenkamp und Ortsteile: falsche PLZ &lt;br />- Neu: Ortsteile von RT-Römerstein &lt;br />- Neu: Ortsteile von BC-Eberhardzell &lt;br />- Neu: Ortsteil von BC-Biberach &lt;br />- Neu: Ortsteil von BC-Bad Schussenried &lt;br />- Neu: Ortsteile von UL-Nellingen &lt;br />- Neu: Ortsteil von UL-Merklingen &lt;br />- Neu: Ortsteile von UL-Laichingen &lt;br />- Neu: Ortsteile von UL-Heroldstatt &lt;br />- Neu: Ortsteile von UL-Dornstadt &lt;br />- Neu: Ortsteile von UL-Blaubeuren &lt;br />- Neu: Ortsteile von UL-Berghülen &lt;br />- HN-Beilstein: fehlende PLZ &lt;br />- Neu: Ortsteile von GP-Geislingen an der Steige &lt;br />- Stadtkreise umbenannt in Kreisfreie Städte
| Thomas Mack
| 0.1.3
|-
| 19
| 2004-02-28
| Landkreis Mosbach ist Neckar-Odenwald-Kreis
| Thomas Mack
| 0.1.3
|-
| 20
| 2004-03-04
| Erftkreis heißt seit 1.11.2003 Rhein-Erft-Kreis
| Thomas Mack
| 0.1.3
|-
| 21
| 2004-04-04
| Die Landkreise "Kreisfreie Stadt" um den Namen der Stadt ergänzt
| Thomas Mack
| 0.1.3
|-
| 22
| 2004-04-07
| - LOS vervollständigt und korrigiert &lt;br />- DAN ergänzt &lt;br />- Verschiedene Korrekturen
| Thomas Mack
| 0.1.3
|-
| 23
| 2004-04-10
| - MOL ergänzt und korrigiert &lt;br />- OPR korrigiert &lt;br />
| Thomas Mack
| 0.1.3
|-
| 24
| 2004-04-12
| - Grundbestand A und CH hinzugefügt &lt;br />- Ortsteile Stuttgart hinzugefügt
| Thomas Mack
| 0.1.3
|-
| 25
| 2004-07-07
| PLZen korrigiert: Hamburg, Dresden, Basel, Bellinzona, Märkisch Linden
| Thomas Mack
| 0.2.*
|-
| 26
| 2004-07-25
| PLZen Herne, Hagen, Ort Arnstein (BY) ergänzt
| Thomas Mack
| 0.2.*
|-
| 27
| 2004-09-16
| Umstellung auf Unicode &lt;br />Unicode Testdaten f. CH,A und D &lt;br />Umstellung von geodb_textdata auf text_locale und is_native Flag &lt;br />Änderung der Index-Namen
| Thomas Mack
| 0.2.*
|-
| 29
| 2004-09-19
| - geodb_type_names Definition und Einträge angepasst &lt;br />- ID 32333 gehört zu 32353
| Thomas Mack
| 0.2.*
|-
| 30
| 2004-09-21
| - Landkreis Göttingen hatte falschen Typ &lt;br />- Basel liegt in Basel-Stadt &lt;br />- Wulkow bei Trebnitz: Name war falsch.
| Thomas Mack
| 0.2.*
|-
| 28
| 2004-09-18
| Änderungen und Ergänzungen: &lt;br />- geodb_locations.is_default_name als Flag eingefügt &lt;br />- Landkreis und Kreisfreie Stadt Hannover sind heute Region Hannover &lt;br />- Koordinaten CH-Speicher &lt;br />- A-Linz mit aufgenommen &lt;br />- Namensänderungen der Landkreise Saarpfalzkreis, Rhein-Kreis-Neuss, Schwalm-Eder-Kreis, Werra-Meißner-Kreis, Biberach und Neunkirchen &lt;br />- OPR in Teilen korrigiert und aktualisiert
| Thomas Mack
| 0.2.*
|-
| 31
| 2004-10-04
| - Name von Röderau korrigiert. &lt;br />- Unbekannte Werte in geodb_hierarchies durch den Wert -1 ersetzt (war: 0)
| Thomas Mack
| 0.2.*
|-
| 32
| 2004-10-08
| text_locale für die Schweizer Kantone GE, JU, NE, TI, VD korrigiert
| Thomas Mack
| 0.2.*
|-
| 33
| 2004-10-09
| - text_locale für die Schweizer Kantone BE, FR, GR (in Teilen), VS korrigiert &lt;br />- is_default_name Werte für die Schweiz korrigiert &lt;br />- Svizra (rm) eingetragen &lt;br />- CH-VS Susten Koordinaten korrigiert
| Thomas Mack
| 0.2.*
|-
| 40
| 2005-03-07
| Fehlende Ortsteile und Postleitzahlen OSL-Schipkau eingefügt
| Thomas Mack
| 0.2.2e
|-
| 39
| 2005-02-27
| Gemeindereformen SAW 2004/2005 eingetragen
| Stefan Borchert (Th. Mack)
| 0.2.2d
|-
| 38
| 2005-02-27
| D-Salzgitter vervollständigt
| Philipp Mamat (Th. Mack)
| 0.2.2c
|-
| 34
| 2004-12-14
| Liechtenstein hinzugefügt
| Thomas Mack
| 0.2.1g
|-
| 35
| 2004-01-18
| Leienkaul eingefügt
| Thomas Mack
| 0.2.2a
|-
| 36
| 2005-01-19
| Belgien neu hinzugefügt
| Andreas Mock (Th. Mack)
| 0.2.2a
|-
| 37
| 2005-01-22
| Mittelpunkte der deutschen Postleitzahlgebiete vom Arnulf Christl eingetragen
| Arnulf Christl / Mack
| 0.2.2a
|-
| 41
| 2005-03-12
| Auflösung der Regierungsbezirke Sachsen-Anhalt zum 1.1.2004 &lt;br />Ein paar AGS eingefügt
| Thomas Mack
| 0.2.2e
|-
| 42
| 2005-03-12
| Konsistenzprüfungen und Korrekturen
| Thomas Mack
| 0.2.2e
|-
| 43
| 2005-04-09
| Amtliche Gemeindeschlüssel in D korrigiert und vervollständigt
| Martin Trautmann (Th. Mack)
| 0.2.3a
|-
| 44
| 2005-04-10
| Umstrukturierungen Landkreis D-Ostholstein und ein paar fehlende Orte im Westen Deutschlands eingetragen
| Thomas Mack
| 0.2.3b
|-
| 45
| 2005-04-17
| Attribute geodb_coordinates.sin_lon / sin_lat, cos_lon und cos_lat ersatzlos gestrichen
| Thomas Mack
| 0.2.3b
|-
| 46
| 2005-06-16
| Ortsnamen von Postleitzahleinträgen für Orte mit dem Namen 'Ü%' waren falsch.
| Nils Kröger / Mack
| 0.2.3c
|-
| 47
| 2005-09-11
| - In vielen Datumseinträgen waren Tag und Monat vertauscht &lt;br />- Mehrere Einzelergänzungen und Korrekturen
| Thomas Mack / viele andere
| 0.2.3d
|-
| 48
| 2005-09-17
| Eintragung (fast) aller Änderungen in DE-Sachsen-Anhalt zwischen Juli 2004 und September 2005
| André Willing / Th. Mack
| 0.2.4a
|-
| 52
| 2006-02-05
| Neu: Einwohnerzahlen von 5675 Orten in DE
| Martin Trautmann (Th. Mack)
| 0.2.4b
|-
| 51
| 2006-02-05
| Gemeindereformen in Sachsen-Anhalt nachgetragen
| André Willing (Th. Mack)
| 0.2.4b
|}

Diese Übersicht ist nicht mehr aktuell. Auch das changelog wird derzeit nicht mehr weitergepflegt. Mit Sprung auf Version 0.2.5 gibt es eine Wiki-Oberfläche zum Bearbeiten der Daten. Entsprechend werden alle Änderungen über [http://fa-technik.adfc.de/code/opengeodb.pl?action=changes opengeodb.pl?action=changes] mitprotokolliert.

== Version 0.2.5 == 
Hinzufügung der Datentypen Ebene, Typ, Teil von. 

== Version 0.2.6 == 
geodb_coordinates: Vertauschung lon/lat nach lat/lon 
Neuer Datentyp 100900000 Ortsteil
Korrektur der Ebenen-Information in Österreich

[[Kategorie:Datenbank]]
[[Kategorie:Daten]]

