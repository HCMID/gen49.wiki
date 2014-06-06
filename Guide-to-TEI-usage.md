## Jerome project: guide to TEI markup conventions ##

### Overall organization

- Citation structure follows the logic of the MS
- Use a distinct TEI `div` unit for each era, where era is defined by a unique set of regnal *fila*
- Assign `@n` values to each div following guide in Helm edition.  We will begin with Olympiad 1 = era 17.


## Markup of tables

Within each era, the first table should be identified with an `@n` attribute `t1`;  if there is more than one table in a single era, subsequent tables should be identified as `tX`.


### Header rows

Tables generally begin with a special row giving header labels for the table.  This row should have an `@n` value of `header`. 

When labeling multiple header rows within the same division and table, label each as `header_1`, `header_2`, etc.

Every cell in the header role should a `role` attribute.  Values should be one of `olympiad`, `abraham`, `filum`, `annimundi`,  or `spatium`.  Cells that have role `filum` should also have an `@n` attribute identifying which filum appears in that column.  Use only values from [the list on this page](https://github.com/HCMID/gen49/wiki/Filum-identifiers).


### Data rows

Data rows fall in three categories:

1. Change of Olympiad:  use `@role` = `olympiad` and `@n` = the Olympiad number in normal Arabic numerals (e.g., the row for Olympiad 1 should have `@n` attribute = `1`).

2. Events such as change of rule without any numeric data:  use `@role` = `regnal`.

3. Normal data rows:  no `@role` attribute needed;  for `@n` attribute, use the format OLYMPIAD_YEAR, e.g., year 1 of the second Olympiad would have `@n` attribute `2_1`.

###Templates

Though not strictly necessary, the creation of templates after creating the header makes editing a folio much easier. Essentially one is creating the skeleton of the folio, without adding the specific text on the page:

- Create a new row following the header. Count the number of columns on the folio, and create a blank cell in the row for every corresponding column. For the columns that will contain strictly numbers, leave those cells blank. For the cells that will contain text, add the `@role` = `spatium`. One now has the basic skeleton of a normal data row on the folio.

- Now count the number of normal data rows on the folio, and having copied the skeleton created in the previous step, copy and paste the skeleton that number of times. 

- Now note within the new skeleton where the first Olympiad or regnal row would begin, and create a new row.


- The designation of all cells without numerical content as `spatium` in a template prevents the editor from having to add in `spatium` designations later.

1.For Olympiad rows: designate all cells with `@role` = `spatium` and remove the `spatia` wherever necessary later.

2. Regnal rows: like Olympiad rows, should consist exclusively of `spatia` for the template. 

3. For regnal rows: label row with `@n` = `2_1_r1` if the row should occur directly below the first line of the second Olympiad. 

3. For normal data rows: note a pattern of where cells have numbers. Mark any cells without numbers or with text content with `@role` = `spatium`. These `spatia` should be removed where there is text content in the manuscript.



### Identifying cells
1. If there is no text or number in a cell: `@role`=`spatium`.

2. If an Olympiad and a regnal row occur in the same row: `@role` = `Olympiad` `@n` = # for the row, and individual regnal cell: `@role` = `regnal`.

3. If there is a change in name of the group in the header in the middle of the page, individual cell is labeled as `@role` = `filium` and text is then typed in the same cell. 

4. If there is only a number in the cell, it needs no additional identification.

### Identifying Text

1. If the author of the manuscript uses an abbreviation, use the `<choice``<abbr``<expan` options and include both the abbreviated text, and, if possible, the text that he intended to refer to through that abbrevation.  ex. ann. would expand to annos

2. If there is a name of a person, use `<persName` to tag the text.

3. If there is the name of a place, use `<placeName`

4. If an ethnic group is referred to, such as Medorum, use `<rs` `type`=`"ethnic"`

5. If the name of a person, place, or ethnic group is also abbreviated, then first use those types of tag and then put the abbreviation tag inside of the more specific ones. ex. `<placeName``<choice``<abbr``<expan`

6. Whenever there is a number, use `<num` around the Roman numerals.




