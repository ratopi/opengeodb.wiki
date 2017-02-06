==Fields==

&lt;table>

&lt;tr>
&lt;th>&lt;b>PK&lt;/b>&lt;/th>&lt;th>&lt;b>Name&lt;/b>&lt;/th>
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
&lt;td align="center">[[Image:Yes.gif]]&lt;/td>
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
&lt;td>loc_type&lt;/td>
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
&lt;table>
&lt;tr>
&lt;th>&lt;b>Name&lt;/b>&lt;/th>
&lt;th>&lt;b>Fields&lt;/b>&lt;/th>
&lt;th>&lt;b>Unique&lt;/b>&lt;/th>
&lt;th>&lt;b>Collation&lt;/b>&lt;/th>
&lt;th>&lt;b>Full Text&lt;/b>&lt;/th>
&lt;/tr>

&lt;tr>
&lt;td>PRIMARY&lt;/td>
&lt;td>loc_id&lt;/td>
&lt;td align="center">[[Image:Yes.gif]]&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;tr>
&lt;td>loc_type_idx&lt;/td>
&lt;td>loc_type&lt;/td>
&lt;td align="center">&lt;/td>
&lt;td>Ascending&lt;/td>
&lt;td align="center">&lt;/td>
&lt;/tr>

&lt;/table>

==Foreign Keys==
There are no foreign keys for table geodb_locations

==Triggers==

There are no triggers for table geodb_locations

==Options==
&lt;table>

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
  CREATE TABLE `geodb_locations` (
  `loc_id` int(11) NOT NULL,
  `loc_type` int(11) NOT NULL,
  PRIMARY KEY  (`loc_id`),
  KEY `loc_type_idx` (`loc_type`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

&lt;/source>

[[Kategorie:Datenbank]]

