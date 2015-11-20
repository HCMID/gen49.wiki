This wiki is for contributors to the HC MID edition of Geneva Library, Ms. lat. 49, Jerome's *Chronicles*.

Work in this repository is coordinated with parallel work on MSS in St. Gallen ([Kantonsbibliothek, Vadianische Sammlung, Ms. 298](https://github.com/HCMID/vadslg298)) and Bern ([Burgerbibliothek, Cod. 219](https://github.com/HCMID/bern219)).

When material from each of the working projects is validated, it should be integrated in the central Jerome repository: <https://github.com/HCMID/jerome>



## Validating and verifying work on Geneva 49

We need to complete the following indices (`.csv` files in the `indices` directory):


- `textToImage.csv`: index of text passages to documentary image
- `textToPage.csv`: index of text passages to (single) page
- `pageToDefaultImage.csv`: index of pages to bifolio images ([issue 58](https://github.com/HCMID/gen49/issues/58), assigned to Neel Smith to generate from a script)


See [these instructions](unveil) for validating editorial work in the UnVEIL VM.

## Developing an authority list for personal names

See [this page](authlists)

## Important information

- guide to [TEI markup](https://github.com/HCMID/gen49/wiki/Guide-to-TEI-usage)
- guide to [Citing Images](https://github.com/HCMID/gen49/wiki/Guide-to-Creating-Image-Citiations)
- notes on [organization of our initial work](https://github.com/neelsmith/gen49/wiki/Organization).


## Free software for editing images

- [GIMP][gimp] (cross-platform)
- [Seashore][seashore] (GIMP clone, OS X only)

[gimp]: http://www.gimp.org/

[seashore]: http://seashore.sourceforge.net/The_Seashore_Project/About.html 

## Links to useful resources

- Citable [bifolio images][g49bifolios] of Geneva 49
- Other [citable resources][1] (needs updating)
- Guide to [creating images of bifolio spreads with GIMP][2] (also useful for Mac users
working Seashore)
- List of [Major Events in the Chronicles][3]



[g49bifolios]: http://beta.hpcc.uh.edu/tomcat/mss/browseimg?urn=urn:cite:hcmid:gen49bifolioimg

[2]:http://shot.holycross.edu/hcmid/guides/gimp-bifolio.html

[1]: http://beta.hpcc.uh.edu/tomcat/jerome/

[vs298]: https://github.com/neelsmith/vadslg298

[3]: https://github.com/HCMID/gen49/wiki/References-to-Big-Moments-in-the-Chronicles-in-gen49