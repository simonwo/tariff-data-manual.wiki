# Commodity codes

> Commodity codes are 10-digit codes that refer to specific products, traders must put these codes on their declaration forms when importing or exporting goods.

> Nomenclature, also known as goods classification, goods nomenclature or commodity code classification, is the name for the full list of products in the UK Tariff. 

## Concepts and terminology

* The UK refers to the full list of products in the UK Tariff as the Goods Classification – this is synonymous with the broad name for the full list of products: goods nomenclature or just nomenclature.
* In the EU, this is referred to under multiple names: often the EU refers to the Tariff as the “Combined Nomenclature” (CN), though officially this refers only to the first 8 digits of the code.
* Within the broader body, the individual elements referring to specific products are called commodity codes.
* There are about 25,000 commodity codes of which about 16,000 are declarable end-lines.

There are three key concepts to understand in this section. All of these have a significant impact on the measures that can be defined and managed by Tariff Managers:

* commodity codes
* product line suffixes
* indents

## Commodity codes
These are the 10-digit codes that traders put on their declaration forms when importing or exporting goods. 

Commodity codes are often shown with fewer than 10 characters to represent higher levels of the classification hierarchy – in these cases, the missing digits are always zeroes. For example, HS4 code "0102" really represents the 10-digit code "0102000000". Any spaces or dots added to commodity codes are for presentation purposes only.

```dot
graph G {
  rankdir=LR    
  node [shape=none]
    
  HS [label=<<TABLE CELLSPACING="0">
    <TR>
      <TD>1</TD>
      <TD>2</TD>
      <TD>3</TD>
      <TD>4</TD>
      <TD>5</TD>
      <TD>6</TD>
    </TR>
    <TR>
      <TD COLSPAN="2">HS chapter</TD>
      <TD COLSPAN="2">HS heading</TD>
      <TD COLSPAN="2">HS<BR/>subheading</TD>
    </TR>
    <TR>
      <TD COLSPAN="6">Managed by WCO</TD>
    </TR>
  </TABLE>>]
  
  CN [label=<<TABLE CELLSPACING="0">
    <TR>
      <TD>7</TD>
      <TD>8</TD>
      <TD>9</TD>
      <TD>10</TD>
    </TR>
    <TR>
      <TD COLSPAN="2">CN<BR/>subheading</TD>
      <TD COLSPAN="2">TARIC<BR/>subheading</TD>
    </TR>
    <TR>
      <TD COLSPAN="4">Managed by EU</TD>
    </TR>
  </TABLE>>]
  
  HS -- CN [color=none];
}
```

### HS - Harmonised System

* The first six digits of the code numbers of the tariff or TARIC have been regulated by the World Customs Organization (WCO) in the form of the HS nomenclature world-wide since 1988.
* HS is currently used in 176 countries. A revision takes place regularly, roughly every 5 years (so far, 1996, 2002, 2007, 2012, 2017). Next change anticipated in 2022.

#### Sections

* The Harmonised System is categorised into sections and chapters
* The section is a logical grouping that is not reflected in the nomenclature.
* Each chapter, which is a subdivision of a section, is fully self-contained within the logical section.
* Sections are represented by Roman numerals (1 to 21 / I to XXI)

![image](https://user-images.githubusercontent.com/61055197/95098835-13aa9f00-0727-11eb-8451-0e1702cbfcc1.png)


|    Chapter      |     Description                                                                                                                                                                                                   |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     I       |     Live   animals; animal products (chapter 1 - 5)                                                                                                                                                               |
|     II      |     Vegetable   products (chapter 6 - 14)                                                                                                                                                                         |
|     III     |     Animal   or vegetable fats and oils and their cleavage products; prepared edible fats;   animal or vegetable waxes (chapter 15)                                                                               |
|     IV      |     Prepared   foodstuffs; beverages, spirits and vinegar; tobacco and manufactured tobacco   substitutes (chapter 16 - 24)                                                                                       |
|     V       |     Mineral   products (chapter 25 - 27)                                                                                                                                                                          |
|     VI      |     Products   of the chemical or allied industries (chapter 28 - 38)                                                                                                                                             |
|     VII     |     Plastics   and articles thereof; rubber and articles thereof (chapter 39 - 40)                                                                                                                                |
|     VIII    |     Raw   hides and skins, leather, furskins and articles thereof; saddlery and   harness; travel goods, handbags and similar containers; articles of animal   gut (other than silkworm gut) (chapter 41 - 43)    |
|     IX      |     Wood   and articles of wood; wood charcoal; cork and articles of cork; manufactures   of straw, of esparto or of other plaiting materials; basketware and   wickerwork (chapter 44 - 46)                      |
|     X       |     Pulp   of wood or of other fibrous cellulosic material; recovered (waste and scrap)   paper or paperboard; paper and paperboard and articles thereof (chapter   (chapter 47 - 49)                             |
|     XI      |     Textiles   and textile articles (chapter 50 - 63)                                                                                                                                                            
|     XII      |     Footwear,   headgear, umbrellas, sun umbrellas, walking-sticks, seat-sticks, whips,   riding-crops and parts thereof; prepared feathers and articles made   therewith; artificial flowers; articles of human hair (chapter 64 - 67)    |
|     XIII     |     Articles   of stone, plaster, cement, asbestos, mica or similar materials; ceramic   products; glass and glassware (chapter 68 - 70)                                                                                                   |
|     XIV      |     Natural   or cultured pearls, precious or semi-precious stones, precious metals, metals   clad with precious metal and articles thereof; imitation jewellery; coins   (chapter 71)                                                     |
|     XV       |     Base   metals and articles of base metal (chapter 72 - 83)                                                                                                                                                                             |
|     XVI      |     Machinery   and mechanical appliances; electrical equipment; parts thereof, sound   recorders and reproducers, television image and sound recorders and   reproducers, and parts and accessories of such articles (chapter 84 - 85)    |
|     XVII     |     Vehicles,   aircraft, vessels and associated transport equipment (chapter 86 - 89)                                                                                                                                                     |
|     XVIII    |     Optical,   photographic, cinematographic, measuring, checking, precision, medical or   surgical instruments and apparatus; clocks and watches; musical instruments;   parts and accessories thereof (chapter 90 - 92)                  |
|     XIX      |     Arms   and ammunition; parts and accessories thereof (chapter 93)                                                                                                                                                                      |
|     XX       |     Miscellaneous   manufactured articles (chapter 94 - 96)                                                                                                                                                                                |
|     XXI      |     Works   of art, collectors' pieces and antiques (chapter 97 - 99)                                                                                                                                                                      |


### CN - Combined Nomenclature

* The "Combined Nomenclature" specifies the first eight digits of the Tariff. This eight-digit nomenclature can not be changed over a period of one year and applies both in the EU and the Associated States (BG, RO, TR, etc.).

### TARIC - Tarif Intégré Communautaire / Tarif intégré des Communautés européennes

* Taric, the tariff rate of the European Communities, is the same as the CN in the first eight digits. There is, therefore, a uniform marking for customs purposes and statistics. The Taric is subdivided however by the Taric sub-positions (from the ninth place) more deeply.
* As the combined nomenclature is not sufficiently detailed to support the community tariff and commercial legislation, the 8-digit codes can be broken down into 10-digit codes called "TARIC codes". 
* These codes are created at any time, according to the EU's legislative needs.

## Product line suffixes
The product line suffix is a device introduced by the WCO and adopted by the EU and UK to be able to add order and structure to the goods hierarchy. A value of "80" means that the good represents a commodity code that in theory could be declared and exists in legislation.

A value of less than 80 (e.g. "10", "20", "30", etc) means that the commodity code is only present for grouping and structure purposes. Measures can only be attached to codes with a suffix of 80.

## Indents
The tariff originated primarily as a printed document. The indent was used to identify how many centimetres the heading was to be indented on the page. This gives a good indication as to how deep the commodity code is in the hierarchy but unfortunately there are several issues that prevent it from representing the depth exactly.

## In practice

* The schematic below illustrates a ‘hierarchy’ starting from the very first commodity code in the Tariff (0100 00 00 00) down to the last end-line under the 1st major HS heading branch (0101 90 00 00), i.e. Live horses, asses, mules and hinnies
* This shows the commodity codes, split into segments for ease of reading, the product line suffix and the indent, as well as the current description of the commodity code.
* The physical indent on the description matches the indent field.
* Hence, Horses is a ‘child’ of ‘Live horses, asses, mules and hinnies’ and ‘Pure-bred breeding animals’ is a child of ‘Horses’ – however these relationships are inferred, not explicit.
* You will notice that there are two zeroes at the start of the tree – this is a slightly bewildering treatment, but we need to work with it: the HS chapter and the HS heading both use an indent of 0.
* Note that in some chapters (e.g. 29) there are _three_ levels of 0-indent headings. This is because there are additional grouping headings in the legislation with Roman numerals and these are represented in the tariff at zero indent and with a suffix of 10.

![image](https://user-images.githubusercontent.com/61055197/93875201-75e9b580-fccc-11ea-86b6-7f6917067959.png)

If one were to try and print out the whole commodity tree (c. 24,500 lines), you would:

* select the commodity codes with current validity
* sort them by commodity code and then product line suffix
* indent them using the indent field

### Chapters 98 and 99
Chapters 98 and 99 are part of the EU's special coding system and are not defined by the WCO Harmonised System.

Chapter 98 is for statistical reporting purposes for industrial plant and is never declared directly by traders – no codes in this chapter have measures so it would be impossible to declare on it.

Chapter 99 contains codes for certain specific movements of goods, such as personal effects belonging to a person moving house. Chapter 99 was optional for Member States under the EU customs code and the UK did not legislate for its use, so it is currently not available for declarations but remains in the dataset. It’s also worth noting that chapter 99, despite having extra subheadings like chapter 29, doesn’t have three levels of zero indent.

## Declarability and measure assignment

* The import declaration requires that the trader enter the most detailed description possible for the good that is being traded, not something vague like ‘Horses’
* There are two rules that define whether or not a good is declarable, i.e. whether or not it can be entered onto an import declaration form:
* first, a good must have a product line suffix (PLS) of “80”: anything else cannot be traded – these commodity codes are in the database purely as structural fillers
* second, a good must be an end-line aka a leaf. i.e. it must not have any children.
* In the example below, the declarable commodities are those with a **D** against them
* Although 0101 29 00 00, 01010 00 00 00 and 0101 00 00 00 all have a PLS of “80”, they all have child codes underneath them, therefore cannot be declared.

![image](https://user-images.githubusercontent.com/61055197/96892856-f80efa80-1481-11eb-9750-c4abc5f193cb.png)


* In the example above (red marquee), it is interesting to note (and this is key in understanding where a product line suffix other than “80” is used), that there are two items with the commodity code 0101 21 00 00.
* One has a PLS of 10, the other has a PLS of 80.
* This is common and is likely to be a treatment we need to get used to in the UK for future change.

### Jams and jellies are very complex

![image](https://user-images.githubusercontent.com/61055197/93875615-32dc1200-fccd-11ea-8384-78c564883f46.png)

* The image above shows the complexity of certain hierarchies.
* The indent numbers have been doctored slightly to show the true number of indents, ignoring the double zero noted previously.
* There are actually 14 tiers of data in certain points in the hierarchy, as shown here
* This is exceptional however
* Please also note the apparently inconsistent use of product line suffixes: why has 2007 99 39 00 got a PLS of “80” when it is clearly an intermediate code?
* The answer seems to be that the non-80 code is used where there is a need to insert a structural heading with the same commodity code as the subsequent code, presumably due to space restrictions in the hierarchy.

### Smashing preconceptions on hierarchical inheritance

![image](https://user-images.githubusercontent.com/61055197/93876229-63707b80-fcce-11ea-951f-2357ec18703f.png)

* This is undoubtedly an unusually complex tree, however it does illustrate well a concept that needs to be understood, to help the Tariff management team to grasp the idea of inheritance, which is critical in measure management.
* The 10-digit commodity code is divided into 5 pairs of digits.
* While it is alluring to consider that these two digit pairs provide enough information to work out the hierarchy, this is coincidental, though, certainly at the top of the hierarchy, frequently true.

## Changes to commodity codes

### New commodities - examples

![image](https://user-images.githubusercontent.com/61055197/93876504-dd086980-fcce-11ea-88a8-28d93c0f7d83.png)

### Do not underestimate WCO changes

![image](https://user-images.githubusercontent.com/61055197/93876547-ee517600-fcce-11ea-91b2-4eaeb49a4fcc.png)

* The graph above shows the peaks and troughs of nomenclature management over the last 10 years
* The 2 big peaks are on 1st Jan 2012 and 1st Jan 2017, the to dates in the last 10 years where the WCO has made alterations to their HS6 structures.
* Every non-WCO year follows a similar peak / trough structure
* Big peak in Jan (annual CN code changes, smaller peak in July (new suspension), ad hoc for the rest of the year
* 2019 was an outlier, as commodity code changes have taken place throughout the year

## Origins

* An origin defines the commodity code from which a new commodity code was derived.
* When a commodity code is split into two, the ‘origin’ of the two (or more) new commodity codes is the parent commodity code.

![image](https://user-images.githubusercontent.com/61055197/93879845-640c1080-fcd4-11ea-83cb-562502505133.png)

* In the example above, a successor will have been created for codes 2001 90 70 10 and 2001 90 70 90 of2001 90 70 00.
* It is mandatory that at least one origin is created for every new commodity code
* However, this data is of zero value to the Tariff Application

## Successors

* An successor defines the commodity code into which an existing commodity code has been absorbed.
* It is not mandatory for a successor code to be created, though they may be created.

## Residual codes

* The sweet peppers example can also be used to exemplify residual codes.
* A residual code is the code usually labelled ’Other’ which is created when a code is split into a specific and remainder part.
* In this example 2001 90 70 00 is split into 2 child codes.
 * The specific code is assigned 10 as the final 2 digits.
 * The residual code is assigned 90 as the final 2 digits.
 * If in future more child codes as added to the parent as siblings to 10 and 90, then these are assigned 20, 30, 40 etc as the final 2 digits, while space remains.

![image](https://user-images.githubusercontent.com/61055197/93880032-b0575080-fcd4-11ea-96bf-cbb88dda7cf1.png)

* If a code is split on the last digit, rather than the last 2 digits, it is usually split into 1 and 9, for example:

![image](https://user-images.githubusercontent.com/61055197/93880078-c6651100-fcd4-11ea-8b82-f1c79cdad628.png)

* There are more than 6,500 residual codes in the database 

## Business rules

Business rules that affect commodity codes are listed in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/commodities.html#goods-nomenclature).