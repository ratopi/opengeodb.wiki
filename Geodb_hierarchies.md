Die Tabelle geodb_hierarchies dient der Einordnung der Locations in ein Hierarchie-Konzept. Der Aufbau der Hierarchie (z.B. Staat -> Bundesland -> Regierungsbezirk -> Landkreis -> Ortschaft -> Ortsteil) muss vorher bekannt sein. Da diese Strukturen jedoch je nach Staat und sogar Bundesland variieren können, ist hier kein einheitliches Schema möglich. Dies, und die Tatsache dass diese Information implizit durch den Datentyp 400100000 (Teil von) für relevante Locations zur Verfügung steht, haben dazu geführt, dass die Tabelle aktuell nicht im Dump enthalten bzw. befüllt ist.

Bei Bedarf sollte diese Hierarchie über die "Teil von"-Beziehung selbst erzeugt werden. Alternativ stehen unter http://fa-technik.adfc.de/code/opengeodb/ entsprechende Daten zum Import zur Verfügung (*hier.sql)


Im Feld "level" steht die für die ''loc_id'' geltende Hierarchie-Ebene, die dem Eintrag in der geodb_textdata mit dem text_type 400200000 (=Ebene) entspricht. Die über- bzw untergeordneten Level werden in den weiteren Feldern (id_lv1 bis id_lv9) eingetragen. Dies ermöglicht die Ermittlung der gesamten Hierarchie-Kette, ohne rekursive Abfragen.

==Fields==

&lt;table {{prettytable}}>
&lt;tr>
&lt;th>&lt;b>PK&lt;/b>&lt;/th>
&lt;th>&lt;b>Name&lt;/b>&lt;/th>
&lt;th>&lt;b>Data type&lt;/b>&lt;/th>
&lt;th>&lt;b>Size&lt;/b>&lt;/th>
&lt;th>&lt;b>Precision&lt;/b>&lt;/th>
&lt;th>&lt;b>Values&lt;/b>&lt;/th>
&lt;th>&lt;b>Default&lt;/b>&lt;/th>
&lt;th>&lt;b>Auto Increment&lt;/b>&lt;/th>
&lt;th>&lt;b>Binary&lt;/b>&lt;/th>
&lt;th>&lt;b>Not null&lt;/b>&lt;/th>
&lt;th>&lt;b>Unsigned&lt;/b>&lt;/th>
&lt;th>&lt;b>Zero Fill&lt;/b>&lt;/th>
&lt;th>&lt;b>Unique&lt;/b>&lt;/th>
&lt;/tr>

&lt;tr>
&lt;td align="center">&lt;/td>
&lt;td>loc_id&lt;/td>
&lt;td>INTEGER&lt;/td>
&lt;td>11&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;td>&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">[[Image:Yes.gif]]&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td align="center">&lt;/td>
&lt;td>level&lt;/td>
&lt;td>INTEGER&lt;/td>
&lt;td>11&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;td>&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">[[Image:Yes.gif]]&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td align="center">&lt;/td>
&lt;td>id_lvl1&lt;/td>
&lt;td>INTEGER&lt;/td>
&lt;td>11&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;td>&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">[[Image:Yes.gif]]&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td align="center">&lt;/td>
&lt;td>id_lvl2&lt;/td>
&lt;td>INTEGER&lt;/td>
&lt;td>11&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;td>&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td align="center">&lt;/td>
&lt;td>id_lvl3&lt;/td>
&lt;td>INTEGER&lt;/td>
&lt;td>11&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;td>&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td align="center">&lt;/td>
&lt;td>id_lvl4&lt;/td>
&lt;td>INTEGER&lt;/td>
&lt;td>11&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;td>&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td align="center">&lt;/td>
&lt;td>id_lvl5&lt;/td>
&lt;td>INTEGER&lt;/td>
&lt;td>11&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;td>&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td align="center">&lt;/td>
&lt;td>id_lvl6&lt;/td>
&lt;td>INTEGER&lt;/td>
&lt;td>11&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;td>&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td align="center">&lt;/td>
&lt;td>id_lvl7&lt;/td>
&lt;td>INTEGER&lt;/td>
&lt;td>11&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;td>&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td align="center">&lt;/td>
&lt;td>id_lvl8&lt;/td>
&lt;td>INTEGER&lt;/td>
&lt;td>11&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;td>&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td align="center">&lt;/td>
&lt;td>id_lvl9&lt;/td>
&lt;td>INTEGER&lt;/td>
&lt;td>11&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;td>&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td align="center">&lt;/td>
&lt;td>valid_since&lt;/td>
&lt;td>DATE&lt;/td>
&lt;td>0&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;td>&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td align="center">&lt;/td>
&lt;td>date_type_since&lt;/td>
&lt;td>INTEGER&lt;/td>
&lt;td>11&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;td>&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td align="center">&lt;/td>
&lt;td>valid_until&lt;/td>
&lt;td>DATE&lt;/td>
&lt;td>0&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;td>&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">[[Image:Yes.gif]]&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td align="center">&lt;/td>
&lt;td>date_type_until&lt;/td>
&lt;td>INTEGER&lt;/td>
&lt;td>11&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;td>&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">[[Image:Yes.gif]]&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;/table>

==Indices==

&lt;table {{prettytable}}>
&lt;tr>
&lt;th>&lt;b>Name&lt;/b>&lt;/th>
&lt;th>&lt;b>Fields&lt;/b>&lt;/th>
&lt;th>&lt;b>Unique&lt;/b>&lt;/th>
&lt;th>&lt;b>Collation&lt;/b>&lt;/th>
&lt;th>&lt;b>Full Text&lt;/b>&lt;/th>
&lt;/tr>

&lt;tr>
&lt;td>hierarchy_loc_id_idx&lt;/td>
&lt;td>loc_id&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td>hierarchy_level_idx&lt;/td>
&lt;td>level&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td>hierarchy_lvl1_idx&lt;/td>
&lt;td>id_lvl1&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td>hierarchy_lvl2_idx&lt;/td>
&lt;td>id_lvl2&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td>hierarchy_lvl3_idx&lt;/td>
&lt;td>id_lvl3&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td>hierarchy_lvl4_idx&lt;/td>
&lt;td>id_lvl4&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td>hierarchy_lvl5_idx&lt;/td>
&lt;td>id_lvl5&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td>hierarchy_lvl6_idx&lt;/td>
&lt;td>id_lvl6&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td>hierarchy_lvl7_idx&lt;/td>
&lt;td>id_lvl7&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td>hierarchy_lvl8_idx&lt;/td>
&lt;td>id_lvl8&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td>hierarchy_lvl9_idx&lt;/td>
&lt;td>id_lvl9&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td>hierarchy_since_idx&lt;/td>
&lt;td>valid_since&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td>hierarchy_until_idx&lt;/td>
&lt;td>valid_until&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;/table>


==Foreign Keys==
There are no foreign keys for table geodb_hierarchies

==Triggers==
There are no triggers for table geodb_hierarchies

==Options==

&lt;table {{prettytable}}>

&lt;tr>
&lt;th>&lt;b>TransactSafe&lt;/b>&lt;/th>
&lt;th>&lt;b>TableType&lt;/b>&lt;/th>
&lt;th>&lt;b>Row Format&lt;/b>&lt;/th>
&lt;th>&lt;b>Check Sum&lt;/b>&lt;/th>
&lt;th>&lt;b>Delay Key Write&lt;/b>&lt;/th>
&lt;th>&lt;b>Pack Keys&lt;/b>&lt;/th>
&lt;th>&lt;b>Temporary&lt;/b>&lt;/th>
&lt;th>&lt;b>Min Rows&lt;/b>&lt;/th>
&lt;th>&lt;b>Max Rows&lt;/b>&lt;/th>
&lt;th>&lt;b>Union&lt;/b>&lt;/th>
&lt;/tr>

&lt;tr>
&lt;td align="center">[[Image:Yes.gif]]&lt;/td>
&lt;td>InnoDB&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td>0&lt;/td>
&lt;td>0&lt;/td>
&lt;td>&lt;/td>
&lt;/tr>

&lt;/table>

==Definition==

&lt;source lang="mysql">
  CREATE TABLE `geodb_hierarchies` (
  `loc_id` int(11) NOT NULL,
  `level` int(11) NOT NULL,
  `id_lvl1` int(11) NOT NULL,
  `id_lvl2` int(11) default NULL,
  `id_lvl3` int(11) default NULL,
  `id_lvl4` int(11) default NULL,
  `id_lvl5` int(11) default NULL,
  `id_lvl6` int(11) default NULL,
  `id_lvl7` int(11) default NULL,
  `id_lvl8` int(11) default NULL,
  `id_lvl9` int(11) default NULL,
  `valid_since` date default NULL,
  `date_type_since` int(11) default NULL,
  `valid_until` date NOT NULL,
  `date_type_until` int(11) NOT NULL,
  KEY `hierarchy_loc_id_idx` (`loc_id`),
  KEY `hierarchy_level_idx` (`level`),
  KEY `hierarchy_lvl1_idx` (`id_lvl1`),
  KEY `hierarchy_lvl2_idx` (`id_lvl2`),
  KEY `hierarchy_lvl3_idx` (`id_lvl3`),
  KEY `hierarchy_lvl4_idx` (`id_lvl4`),
  KEY `hierarchy_lvl5_idx` (`id_lvl5`),
  KEY `hierarchy_lvl6_idx` (`id_lvl6`),
  KEY `hierarchy_lvl7_idx` (`id_lvl7`),
  KEY `hierarchy_lvl8_idx` (`id_lvl8`),
  KEY `hierarchy_lvl9_idx` (`id_lvl9`),
  KEY `hierarchy_since_idx` (`valid_since`),
  KEY `hierarchy_until_idx` (`valid_until`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

&lt;/source>

==Beispieldatensätze==

Für Bonn ergibt sich zum Beispiel aus opengeodb_textdata die loc_id 14755. 
 
{|border="1" cellspacing="0" cellpadding="5" style="border-collapse:collapse;"
!Feld
!Wert
!Text-Bedeutung
!Typ-ID
!Typ-Bedeutung (nach geodb_type_names
|-
|loc_id
|14755
|Bonn
|500100000
|Name
|-
|level
|6
|
|400200000
|Ebene
|-
|lv1
|104
|Europa
|100100000
|Erdteil
|-
|lv2
|105
|Deutschland
|100200000
|Staat/Land
|-
|lv3
|117
|Nordrhein-Westfalen
|100300000
|Bundesland (D), Kanton (CH)
|-
|lv4
|182
|Köln
|100400000
|Regierungsbezirk
|-
|lv5
|413
|Kreisfreie Stadt Bonn
|100500000
|Landkreis
|-
|lv6
|14755
|Bonn
|100700000
|Ortschaft
|-
|lv7, lv8, lv9
|NULL
|
|
|}

[[Kategorie:OpenGeoDB]]

