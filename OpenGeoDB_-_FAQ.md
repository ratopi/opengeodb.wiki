= FAQ =

&lt;br />

== Woher stammen die hier veröffentlichten Daten? ==

Den Grundstock (ca. 13.250 Orte inkl. Koordinaten) hat Thomas Mack bis zum Jahr 2003 gelegt.

Seit August 2003 wird die Datenbank von einem Team von Freiwilligen korrigiert und fortgeschrieben.

&lt;br />

== Wie zuverlässig sind die Daten? ==

Die Ortsdaten sind bislang nur mäßig getestet, wesentliche Fehler dürfte es noch in der Größenordnung von bis zu ein- oder zweihundert geben. Ungenauigkeiten der Koordinaten in der Größenordnung von 1 bis 4 Bogenminuten (bis zu 2 km) sind allerdings sehr viel häufiger zu vermuten. Das gilt für Deutschland, und auch nur für die eigenständigen Gemeinden. Ortschaften, die nicht eigenständig sind, fehlen zu weit über 90%. Die vielen Änderungen der Gemeindezugehörigkeiten der letzten Jahre in den östlicheren Bundesländern sind noch NICHT eingearbeitet (Stand Dezember 2005).

Bei Gemeinden sind i.A. die Koordinaten eines gleichnamigen Hauptortes angegeben, gelegentlich aber abweichend von dieser Regel der ungefähre Gemeindemittelpunkt ermittelt aus den Koordinaten aller beteiligter Ortschaften, was von der Logik her eh konsistenter erscheint.

&lt;br />

== Darf ich die Daten auch für kommerzielle Projekte nutzen? ==

Selbstverständlich! Denn das Ziel dieses Projektes war und ist der Aufbau einer möglichst umfassenden Geo-Datenbank, die kostenfrei genutzt werden kann.

&lt;br />

== Gibt es ein Wiki für die Daten/ Ich möchte ein Wiki-Projekt für die OpenGeoDB starten ==

Es gibt eine Reihe von Projekten die sich mit dem Thema derzeit beschäftigen. Die aktiven sind aufgelistet unter den [http://opengeodb.hoppe-media.com/index.php?LinksProjekte Projekt-Links]. Schreibt am Besten eine Mail an die [http://opengeodb.hoppe-media.com/index.php?Mailingliste Mailingliste] und fragt nach bestehenden Projekten und deren Status. Hilfe ist immer willkommen.

&lt;br />

== Was kann ich tun, um mein schlechtes Gewissen zu beruhigen? ==

Wenn Sie ein moralisches Problem damit haben, von der Arbeit anderer Menschen zu profitieren, können Sie dagegen gerne etwas unternehmen:

* Helfen Sie mit, Schnittstellen zur Ergänzung und Korrektur der OpenGeoDB zu definieren und zu implementieren.
* Oder helfen Sie mit, indem Sie selbst Daten korrigieren bzw. ergänzen.

&lt;br />

== Was ist OpenGeoDB und was ist [[GeoClass]]PHP ==

Arne Klempert und Thomas Mack haben 2003 mit der OpenGeoDB begonnen, eine Datenbasis aufzubauen. Ebenfalls Arne Klempert und Stefan Motz hatten danach das [[GeoClass]]-PHP-Projekt begonnen, eine PHP-Klasse mit [http://pear.php.net/ PEAR].

Lange Zeit war es so, daß das OpenGeoDB-Projekt und das [[GeoClass]]-PHP-Projekt praktisch zusammenhängend war. Die OpenGeoDB, die Datenbank, wurde für den Gebrauch mit der [[GeoClass]] entworfen, und umgekehrt. Mit der zunehmenden Verbreitung der OpenGeoDB sind aber die Wünsche hinsichtlich der OpenGeoDB vielfältiger geworden, insbesondere was die Datenstruktur angeht.

'''WICHTIG''': Das [[GeoClass]]PHP-Projekt ist seit Jahren nicht mehr weiter entwickelt worden. Für die aktuelle Struktur funktioniert es nicht. Es wird davon '''''abgeraten''''', die '''''Klasse''''' zu benutzen, da sie ohnehin in einem schlechten Zustand war.

&lt;br />

== Wie berechne ich die Entfernung zwischen zwei Orten? ==

Kurze Antwort:

  arccos(sin(B_lat)*sin(A_lat)+cos(B_lat)*cos(A_lat)*cos(B_lon - A_lon)) * Erdradius

Mit dem Erdradius von etwa 6380 km. Die Längengrade und Breitengrade müssen in das Bogenmaß konvertiert werden, wenn die sin()- und cos()-Funktionen es so erwarten. Das geschieht durch die Multiplikation der Werte aus der Datenbank mit π/180. In PHP ist π (pi) als Konstante M_PI definiert.

Eine ausführlichere Antwort (eigentlich eine Frage) mit weiteren Lösungen wurde vom Martin Trautmann vorgestellt und darf mit seiner Erlaubnis [http://opengeodb.hoppe-media.com/index.php?FAQEntfernung hier] betrachtet werden.

Eine Libary (ohne Datenbankinstallation) für PHP steht hier zum Herunterladen bereit:
http://www.hoppe-media.net/dl/ogdbDistance.zip

&lt;br />

== Kann ich das php-Skript "entfernung.php" von opengeodb.de irgendwo herunterladen? ==

Ja, für PHP hier: http://www.hoppe-media.net/dl/ogdbDistance.zip

[[Kategorie:OpenGeoDB]]

