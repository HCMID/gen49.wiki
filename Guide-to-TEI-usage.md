## Jerome project: guide to TEI markup conventions ##

### Overall organization

- Citation structure follows the logic of the MS
- Use a distinct TEI `div` unit for each era, where era is defined by a unique set of regnal *fila*
- Assign `@n` values to each div following guide in Helm edition.  We will begin with Olympiad 1 = era 17.


## Markup of tables

Within each era, the first table should be identified with an `@n` attribute `t1`;  if there is more than one table in a single era, subsequent tables should be identified as `tX`.


### Header rows

Tables generally begin with a special row giving header labels for the table.  This row should have an `@n` value of `header`. 

Every cell in the header role should a `role` attribute.  Values should be one of `olympiad`, `abraham`, `filum`, `annimundi`,  or `spatium`.  Cells that have role `filum` should also have an `@n` attribute identifying which filum appears in that column.  Use only values from [the list on this page](https://github.com/HCMID/gen49/wiki/Filum-identifiers).


### Data rows

Data rows fall in three categories:

1. Change of Olympiad:  use `@role` = `olympiad` and `@n` = the Olympiad number in normal Arabic numerals (e.g., the row for Olympiad 1 should have `@n` attribute = `1`).
2. Events such as change of rule without any numeric data:  use `@role` = `regnal`.
3. Normal data rows:  no `@role` attribute needed;  for `@n` attribute, use the format OLYMPIAD_YEAR, e.g., year 1 of the second Olympiad would have `@n` attribute `2_1`.

### Identifying cells
1. If there is no text or number in a cell: `@role`=`spatium`
2. If an Olympiad and a regnal row occur in the same row: `@role` = `Olympiad` `@n` = # for the row, and individual regnal cell: `@role` = `regnal`
3. If there is a change in name of the group in the header in the middle of the page, individual cell is labeled as `@role` = `filium` and text is then typed in the same cell 
4. If there is only a number in the cell, it needs no additional identification


