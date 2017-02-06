Die Tabelle '''geodb changelog''' hat mit der Datenbank an sich eigentlich nichts zu tun. Die Tabelle enthält Kommentare zu größeren Änderungen an der Datenbank.

==Fields==
&lt;TABLE CLASS="dtArg" CELLSPACING="0" WIDTH=90% {{prettytable}}>
&lt;TH WIDTH="1%">&lt;B>PK&lt;/B>

&lt;TH WIDTH="1%">&lt;B>Name&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Data type&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Size&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Precision&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Values&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Default&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Auto Increment&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Binary&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Not null&lt;/B>

&lt;TH WIDTH="1%">&lt;B>Unsigned&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Zero Fill&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Unique&lt;/B>
&lt;TR>
&lt;TD ALIGN="middle">[[Image:Yes.gif]]&lt;/TD>
&lt;TD>id&lt;/TD>
&lt;TD>INTEGER&lt;/TD>
&lt;TD>11&lt;/TD>
&lt;TD>0&lt;/TD>
&lt;TD>&lt;/TD>

&lt;TD>&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">[[Image:Yes.gif]]&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;/TR>
&lt;TR>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD>datum&lt;/TD>
&lt;TD>DATE&lt;/TD>
&lt;TD>0&lt;/TD>
&lt;TD>0&lt;/TD>

&lt;TD>&lt;/TD>
&lt;TD>&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">[[Image:Yes.gif]]&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;/TR>
&lt;TR>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD>beschreibung&lt;/TD>
&lt;TD>TEXT&lt;/TD>
&lt;TD>0&lt;/TD>

&lt;TD>0&lt;/TD>
&lt;TD>&lt;/TD>
&lt;TD>&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">[[Image:Yes.gif]]&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;/TR>
&lt;TR>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD>autor&lt;/TD>
&lt;TD>VARCHAR&lt;/TD>

&lt;TD>50&lt;/TD>
&lt;TD>0&lt;/TD>
&lt;TD>&lt;/TD>
&lt;TD>&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">[[Image:Yes.gif]]&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;/TR>
&lt;TR>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD>version&lt;/TD>

&lt;TD>VARCHAR&lt;/TD>
&lt;TD>8&lt;/TD>
&lt;TD>0&lt;/TD>
&lt;TD>&lt;/TD>
&lt;TD>&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;/TR>
&lt;/TABLE>

==Indices==
&lt;TABLE CLASS="dtArg" CELLSPACING="0" WIDTH=90% {{prettytable}}>
&lt;TH WIDTH="1%">&lt;B>Name&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Fields&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Unique&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Collation&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Full Text&lt;/B>
&lt;TR>
&lt;TD>PRIMARY&lt;/TD>

&lt;TD>id&lt;/TD>
&lt;TD ALIGN="middle">[[Image:Yes.gif]]&lt;/TD>
&lt;TD>Ascending&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;/TR>
&lt;/TABLE>

==Foreign Keys==
There are no foreign keys for table geodb_changelog
==Triggers==
There are no triggers for table geodb_changelog

==Options==
&lt;TABLE CLASS="dtArg" CELLSPACING="0" WIDTH=90% {{prettytable}}>
&lt;TH WIDTH="1%">&lt;B>TransactSafe&lt;/B>
&lt;TH WIDTH="1%">&lt;B>TableType&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Row Format&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Check Sum&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Delay Key Write&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Pack Keys&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Temporary&lt;/B>

&lt;TH WIDTH="1%">&lt;B>Min Rows&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Max Rows&lt;/B>
&lt;TH WIDTH="1%">&lt;B>Union&lt;/B>
&lt;TR>
&lt;TD ALIGN="middle">[[Image:Yes.gif]]&lt;/TD>
&lt;TD>InnoDB&lt;/TD>
&lt;TD>Ascending&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD ALIGN="middle">&amp;nbsp;&lt;/TD>
&lt;TD>0&lt;/TD>

&lt;TD>0&lt;/TD>
&lt;TD>&lt;/TD>
&lt;/TR>
&lt;/TABLE>

==Definition==

&lt;source lang="mysql">
CREATE TABLE `geodb_changelog` (
  `id` int(11) NOT NULL,
  `datum` date NOT NULL,
  `beschreibung` text NOT NULL,
  `autor` varchar(50) NOT NULL,
  `version` varchar(8) default NULL,
  PRIMARY KEY  (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
&lt;/source>

==Änderungen==
{{:Änderungen}}

[[Kategorie:Datenbank]]

