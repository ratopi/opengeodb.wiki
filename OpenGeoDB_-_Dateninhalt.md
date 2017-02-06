__NOTOC__
Seit der ersten Einrichtung der OpenGeoDB ist die Datenbank in verschiedene Richtungen gewachsen. Der Umfang der Daten, wie auch Genauigkeit und Qualität allgemein werden fotlaufend verbessert. Es können jederzeit neue Länder hinzugefügt werden. Auch die angebotenen Daten wurden immer wieder ergänzt.

Derzeit enthalten die .tab-Dateien eine Auswahl sogenannter Basisdaten, die ergänzt werden durch Extradaten, die nur im Einzelfall verfügbar sind. Zu diesen Extradaten gehören beispielsweise Sprachversionen oder versionierte Daten mit eingeschränkter Gültigkeit.

Für SQL werden die einzelnen Datentypen durch Kenn-Nummern markiert (data_types), die in der Tabelle geodb_type_names gepflegt werden.

Folgende Daten werden insgesamt unterstützt:
(Eine detailiertere Beschreibung zu den Inhalten ist unter [[Types|Erläuterungen zu den verschiedenen Datentypen]] verfügbar, ein Klick auf die Type-ID führt direkt zur Erläuterung zum Typ)

===  Basisdaten ===
 '''.tab       .sql       Beschreibung                                Datentyp'''
 
 locid      loc-id     Location ID (Primärschlüssel)                  integer
 ags        [[Types#500600000_Amtlicher_Gemeindeschl.C3.BCssel|500600000]]  Amtlicher Gemeindeschlüssel                    string
 ascii      [[Types#500100002_Sortiername|500100002]]  Sortiername                                    string, nur ASCII-Zeichen
 name       [[Types#500100000_Name|500100000]]  Name                                           string
            [[Types#200100000_WGS84_Koordinaten|200100000]]  WGS84 Koordinaten                              double x double
 lat        [[Types#200200000_Breitengrad_.28latitude.29|200200000]]  Breitengrad (latitude)
 lon        [[Types#200300000_L.C3.A4ngengrad_.28longitude.29|200300000]]  Längengrad (longitude)
 amt        [[Types#500700000_Verwaltungszusammenschluss|500700000]]  Verwaltungszusammenschluss                     string
            [[Types#500700001_Sortiername_eines_Verwaltungszusammenschlusses|500700001]]  Sortiername eines Verwaltungszusammenschlusses string
 plz        [[Types#500300000_Postleitzahl|500300000]]  Postleitzahl                                   string
 vorwahl    [[Types#500400000_Telefonvorwahl|500400000]]  Telefonvorwahl                                 string, Zahl mit führender 0
 einwohner  [[Types#600700000_Einwohnerzahl|600700000]]  Einwohnerzahl                                  integer
            [[Types#650700001_Ungef.C3.A4hre_Einwohnerzahl|650700001]]  Ungefähre Einwohnerzahl                        integer
            [[Types#650700002_Genaue_Einwohnerzahl|650700002]]  Genaue Einwohnerzahl                           integer
 flaeche    [[Types#610000000_Fl.C3.A4che|610000000]]  Fläche                                         float
 kz         [[Types#500500000_KFZ-Kennzeichen|500500000]]  KFZ-Kennzeichen                                string, Grossbuchstaben
 typ        [[Types#400300000_Typ|400300000]]  Typ (dem Eintrag nach lokal-/spezialisiert)    string
 level      [[Types#400200000_Ebene|400200000]]  Ebene                                          integer
 of         [[Types#400100000_Teil_von|400100000]]  Teil von                                       integer
 invalid               Markierung als ungültig

=== Hierarchie-Zuordnung ===
Die folgenden Typen werden in geodb_locations verwandt, um eine locid zu klassifizieren:

 [[Types#100100000_Erdteil|100100000]]  Erdteil
 [[Types#100200000_Staat|100200000]]  Staat/Land
 [[Types#100300000_Bundesland|100300000]]  Bundesland
 [[Types#100400000_Regierungsbezirk|100400000]]  Regierungsbezirk
 [[Types#100500000_Landkreis|100500000]]  Landkreis
 [[Types#100600000_Politische_Gliederung|100600000]]  Politische Gliederung
 [[Types#100700000_Ortschaft|100700000]]  Ortschaft
 [[Types#100800000_Postleitzahlgebiet|100800000]]  Postleitzahlgebiet
 [[Types#100900000_Ortsteil|100900000]]  Ortsteil

=== Datums-Typen ===

Die Tabellen [[geodb_coordinates]], [[geodb_floatdata]], [[geodb_intdata]], [[geodb_textdata]] und (falls angelegt) [[geodb_hierarchies]] bieten die Möglichkeit über die Felder valid_since und valid_until einen Gültigkeits-Zeitraum anzugeben. Die Genauigkeit des Datums wird über die folgenden Typen angegeben

 [[Types#300100000_Auf_einen_Tag_genaues_Datum|300100000]]  Auf einen Tag genaues Datum
 [[Types#300200000_Auf_ein_Monat_genaues_Datum|300200000]]  Auf ein Monat genaues Datum
 [[Types#300300000_Auf_ein_Jahr_genaues_Datum|300300000]]  Auf ein Jahr genaues Datum
 [[Types#300400000_Auf_10_Jahre_genaues_Datum|300400000]]  Auf 10 Jahre genaues Datum
 [[Types#300500000_Unbekanntes_Datum_in_der_Zukunft|300500000]]  Unbekanntes Datum in der Zukunft

=== Höhenangaben ===
 [[Types#600800000_H.C3.B6henangabe_in_Metern|600800000]]  Höhenangabe in Metern
 [[Types#650800001_Maximale_H.C3.B6he|650800001]]  Maximale Höhe
 [[Types#650800002_Minimale_H.C3.B6he|650800002]]  Minimale Höhe
 [[Types#650800003_Durchschnittliche_H.C3.B6he|650800003]]  Durchschnittliche Höhe
 [[Types#650800004_H.C3.B6he_am_Referenzpunkt_mit_der_angegebenen_loc_id|650800004]]  Höhe am Referenzpunkt mit der angegebenen loc_id
 [[Types#650800005_H.C3.B6he_an_der_angegebenen_Koordinate|650800005]]  Höhe an der angegebenen Koordinate

=== sonstiges ===
 [[Types#500100001_ISO_3166_Alpha-2|500100001]]  ISO 3166 Alpha-2
 [[Types#500100003_ISO_3166_2|500100003]]  ISO_3166_2
 [[Types#500100004_Region_eines_Postleitzahlgebietes|500100004]]  Region eines Postleitzahlgebietes
 [[Types#500800000_Quelle|500800000]]  Quelle
 [[Types#500900000_Kommentar|500900000]]  Kommentar

[[Kategorie:Daten]]

