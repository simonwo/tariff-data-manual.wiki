# Import and export control

## Import controls

Import controls are imposed using either of the following:

* statutory instruments
* the UK’s national import prohibition legislation

Read guidance on [how the government monitors imports into the UK](https://www.gov.uk/guidance/import-controls) on GOV.UK.

## Export controls

Controlled goods are regulated through a system of export licensing.

The Export Control Joint Unit (ECJU) is responsible for the exporting control and licensing of these items.

Read [guidance on the export of controlled goods](https://www.gov.uk/guidance/exporting-controlled-goods-after-eu-exit) on GOV.UK

## Measure types and measure type series

All the measures listed in the following image involve the same data objects and system usage.
 
When setting up the data, there's no difference for tariff users determining import or export. The import or export differentiator is set up once as a part of the measure type.

![image](https://user-images.githubusercontent.com/61055197/94949190-72c6a480-04d8-11eb-9808-e955465c237d.png)

## Prohibitions and restrictions
 
Prohibitions are finite. They cannot be overcome with documentation, such as certificates or licences.
 
Restrictions are always accompanied by conditions. The trader can complete the import if they fulfill certain conditions. This usually takes the form of documentation.
 
Prohibitions should be set up using measure type series ‘A’ and restrictions using measure series ‘B’. This rule has been loosely observed. So the following measure types exist as ‘true’ prohibitions according to the measure types series:

* 277 Import prohibition
* 278 Export prohibition

The following measure types, which behave as prohibitions, are set up with measure type B:

* 724 Import control of fluorinated greenhouse gases
* 745 Import control on cat and dog fur
* 740 Export control on cat and dog fur
* 749 Export control of mercury

Most restrictions describe a measure type that has been applied to a commodity code from a given date. This is then assigned a small number of conditions that describe how the trader can make the trade succeed. For example, by supplying a document.
 
In most cases, the restriction is set up as a pair of items:

* one describing what should happen if the conditions are fulfilled
* the other describing what happens if the conditions are not fulfilled

For example, the following image shows a pair of conditions for the import of cat and dog fur. At the top is the success condition and beneath it the failure condition. 
 
In this case, the success condition is if a specific document code is fulfilled. This is actually not a document. It is an indication of which types of pelt are included in the restriction.

![image](https://user-images.githubusercontent.com/61055197/94949525-f54f6400-04d8-11eb-8b96-4a2fdc2e8f41.png)