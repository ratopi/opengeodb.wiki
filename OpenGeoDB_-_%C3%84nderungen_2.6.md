für die nächste Version der OpenGeoDB sind folgende Änderungen geplant:

* Speichern der Typen 400100000 (Teil von) und 400200000 (Ebene) in Tabelle geodb_intdata statt geodb_textdata, da nur Integer-Werte verwendet werden

* Einführung des Typs 400400000 (Hauptstadt von/Capital of) in Tabelle geodb_intdata. Bedeutung: loc_id "ist Hauptstadt von" int_val, also z.B. 14356 (Stadt Berlin, Ebene 6) "ist Hauptstadt von" 105 (Bundesrepublik Deutschland), aber auch "14354 ist Hauptstadt von" 109 (Stadt Berlin auf Ebene 5 - also Landesebene) und so weiter.

[[Kategorie:Allgemeines]]

