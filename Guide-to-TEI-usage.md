## Jerome project: guide to TEI markup conventions ##

### Overall organization

- Citation structure follows the logic of the MS
- Use a distinct TEI `div` unit for each era, where era is defined by a unique set of regnal *fila*
- Assign `@n` values to each div following guide in Helm edition.  We will begin with Olympiad 1 = era 17.


## Markup of tables

Within each era, the first table should be identified with an `@n` attribute `t1`;  if there is more than one table in a single era, subsequent tables should be identified as `tX`.


### Header rows

Tables generally begin with a special row giving header labels for the table.  This row should have an `@n` value of `header`. 

Every cell in the header role should a `role` attribute.  Values should be one of `olympiad`, `abraham`, `filum` or `spatium`.  Cells that have role `filum` should also have an `@n` attribute identifying which filum appears in that column.  Use only values from [the list on this page](https://github.com/HCMID/gen49/wiki/Filum-identifiers).



