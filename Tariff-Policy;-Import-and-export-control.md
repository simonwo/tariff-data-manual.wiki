# Import and export control

## Import controls

Import controls are imposed using either statutory instruments or the UK’s national import prohibition legislation.

Read guidance on [how the government monitors imports into the UK](https://www.gov.uk/guidance/import-controls) on GOV.UK.

## Export controls

Controlled goods are regulated through a system of export licensing.

The Export Control Joint Unit (ECJU) is responsible for the exporting control and licensing of these items.

Read [guidance on the export of controlled goods](https://www.gov.uk/guidance/exporting-controlled-goods-after-eu-exit) on GOV.UK

## Measure types and measure type series

![image](https://user-images.githubusercontent.com/61055197/94949190-72c6a480-04d8-11eb-9808-e955465c237d.png)

* The list of measure types on the previous page may appear overwhelming, however it is reassuring that there is a huge degree of similarity between literally all of these measures – they all involve the same data objects and the same system usage.
* There are two axes to be aware of, as follows:
  * Import vs export
  * Prohibition vs restriction
* In terms of data setup, there is no difference whatsoever for tariff users determining import versus export: the import versus export differentiator is set up as a part of the measure type (i.e. just once)
* for prohibition versus restriction, the difference is that prohibitions are finite: they cannot be overcome via the use of documentation (e.g. certificates / licenses), whereas for restrictions, these are always accompanies by conditions: the trader can complete the import if certain conditions are fulfilled, usually by accompanying the trade with some kind of documentation.

![image](https://user-images.githubusercontent.com/61055197/94949326-a4d80680-04d8-11eb-9390-75fb2f041132.png)

According to the Tariff guide, prohibitions and meant to be set up using measure type series ‘A’ and restrictions using measure series ‘B’. While this is honoured for some prohibitions this has been somewhat loosely observed. Hence, the following measure types exist as ‘true’ prohibitions according to the measure types series:

* 277 Import prohibition
* 278 Export prohibition

The following measure types, which behave as prohibitions, are set up with measure type B:

* 724 Import control of fluorinated greenhouse gases
* 745 Import control on cat and dog fur
* 740 Export control on cat and dog fur
* 749 Export control of mercury

## Restrictions

* Most restrictions are simple – they describe a measure type that has been applied to a commodity code from a given date (usually unterminated), which is then assigned a small number of conditions that describe how the trader can make the trade succeed, e.g. by supplying a document of some sort.
* In most cases, the restriction is set up as a pair of items:
  * one describing what should happen if the conditions are fulfilled
  * the other describing what happens if the conditions are not fulfilled

### An example: import control on cat and dog fur

![image](https://user-images.githubusercontent.com/61055197/94949525-f54f6400-04d8-11eb-8b96-4a2fdc2e8f41.png)

This shows a pair of conditions: at the top the success condition and beneath it the failure condition. In this case, success if a specific “document code” is fulfilled.

This is actually not a document at all, rather an indication as to which types of pelt are included in the restriction.

## Why there are so many import control measures: ME32

"There may be no overlap in time with other measure occurrences with a goods code in the same nomenclature hierarchy which references the same measure type, geo area, order number, additional code and reduction indicator. This rule is not applicable for Meursing additional codes."

### Jams, fruit jellies, marmalades

![image](https://user-images.githubusercontent.com/61055197/94949767-5f680900-04d9-11eb-98f6-75cea2bf4c05.png)

* As a tariff manager, I have been asked to create a new measure for ERGA OMNES of type “Import control” at level 4 “with a sugar content exceeding 30% by weight” – 
* There is already a measure of type “Import control” at level 8 “Fruit purees obtained by sieving then brought to the boil in a vacuum, the texture and chemical composition of which have not been changed by the heat treatment”
* ME32 says no
* I can either rejig the measures in the entire hierarchy to suit to new measure OR …
* I can invent a new measure type “Import control for sieved fruit puree” … which is what the EU has done, and which we will also need to do in the future.

![image](https://user-images.githubusercontent.com/61055197/94949810-7575c980-04d9-11eb-984a-d3e930331ba6.png)