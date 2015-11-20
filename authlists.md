# Authority lists

Repository for authority lists: <https://github.com/HCMID/jerome-authlists>


## Personal names

The first authority list we'll develop is for personal names.  Use the script `highest.sh` to find the highest assigned number in the list to date (that is, in a terminal, cd into the persNames directory, and run `sh highest.sh`).

Personal names are tagged with the TEI `persName` element. In oXygen, you can search for the `persName` tag using the XPath expression `//persName`.  All the occurrences will be listed at the bottom of the screen.  You can choose to sort by a column by clicking on its header.  This illustration shows an XPath search for `persName` elements, sorted by name, with a highlighted entry for ROMULUS.

[![](https://github.com/HCMID/gen49/blob/master/docs/imgs/persname-oxygen.png)](https://github.com/HCMID/gen49/blob/master/docs/imgs/persname-oxygen.png)