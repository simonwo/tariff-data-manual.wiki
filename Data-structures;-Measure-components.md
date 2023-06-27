# Measure components 

## What measure components are

Measure components are the elements that make up a tariff duty.

Not all tariff measures have duties associated with them. For example, measure types which do need duties include:

* third country duty (103)
* tariff preference (142)
* preferential tariff rate quota (143) 

The import prohibition measure type (277) does not.


## Types of duty applied to measures

The types of duties that can be applied to a measure are:

* ad valorem duty - for example 0.00% or 3.60% (a percentage additional duty applied to the import duty of the goods)
* specific duty - an amount based on the weight or volume of the imported goods rather than the price
* compound duty - a combination of ad valorem and specific duties

## Breaking down a duty string

![image](https://user-images.githubusercontent.com/61055197/93507767-124f3900-f916-11ea-994c-21ebb8b2a923.png)


## Duty expressions

Duty expressions indicate to the border system how the values that are attributed to the other columns in the measure component table should be treated.

Duty expressions cannot be changed, appended or deleted.

![image](https://user-images.githubusercontent.com/61055197/93519105-b391bb80-f925-11ea-8ce6-31761d89017c.png)

## Duty expression sequencing and duality

![image](https://user-images.githubusercontent.com/61055197/93519438-2c911300-f926-11ea-94d3-e60cb9a3c569.png)

![image](https://user-images.githubusercontent.com/61055197/93519449-3155c700-f926-11ea-9ff6-926aa8f00b63.png)

## How to group duty expressions

You cannot choose which of the grouped duty expressions to select. You must use 01 on all occasions for an ad valorem duty or specific duties unless there is a compound duty. If there's a compound duty, use 01 followed by 04. 

For standard duty expressions (excluding [Meursing](https://uktrade.github.io/tariff-data-manual/documentation/trade-policies/agricultural-instruments.html#meursing-code) and [supplementary units](https://uktrade.github.io/tariff-data-manual/documentation/trade-policies/supplementary-units.html#supplementary-units)) there's a specific duty for a set monetary unit. If there is no value, then it is an ad valorem duty. This is why the duty expression description is '% or amount'.

For a specified monetary unit, there must be a measurement unit. For a specified measurement unit, you can also apply a qualifier which is used to specify measurement units such as 'kg net weight' or 'kg gross weight'.


|     Requirement    |     Use duty expression …    |
|-|-|
|     To   add an ad valorem duty or specific duties …    |     01,   04, 19 and 20    |
|     To   add an ad valorem duty or specific duties after a MAX clause    |     17   and 35    |
|     To   add an ad valorem duty or specific duties after a MIN clause    |     15    |
|     To   add a Meursing placeholder …    |     12,   14, 21, 25, 27 and 29    |
|     To   add a supplementary unit    |     99    |


## Measurement units and abbreviations

Duty rates can vary based on the weight or other measurement of a commodity. For example, a duty rate of 33 GBP per 100kg.

In the Tariff Management Tool (TaMaTo), you should use the following abbreviations to add measurement units:

| Code | Unit                                               | Abbreviation    |
|------|----------------------------------------------------|-----------------|
| GRT  | Gross tonnage                                      |                 |
| TJO  | Terajoule (gross calorific value)                  | TJ              |
| NAR  | Number of items                                    | p/st            |
| MWH  | 1000 kilowatt hours                                | 1,000 kWh       |
| MIL  | 1000 items                                         | 1,000 p/st      |
| KAC  | Kilogram net of acesulfame potassium               |                 |
| KGM  | Kilogram                                           | kg              |
| MTR  | Metre                                              | m               |
| TNE  | Tonne                                              | 1,000 kg        |
| KNI  | Kilogram of nitrogen                               | kg N            |
| GFI  | Gram of fissile isotopes                           | gi F/S          |
| KMA  | Kilogram of methylamines                           | kg met.am.      |
| LPA  | Litre pure (100%) alcohol                          | l alc. 100%     |
| MTK  | Square metre                                       | m2              |
| HLT  | Hectolitre                                         | hl              |
| KUR  | Kilogram of uranium                                | kg U            |
| MPR  | 1000 pairs (used for statistical surveillance)     |                 |
| NCL  | Number of cells                                    | ce/el           |
| KLT  | 1000 litres                                        | 1,000 l         |
| NPR  | Number of pairs                                    | pa              |
| KPO  | Kilogram of potassium oxide                        | kg K2O          |
| WAT  | Number of Watt                                     |                 |
| KMT  | Kilometre                                          |                 |
| EUR  | Euro (used for statistical surveillance)           |                 |
| DAP  | Decatonne, corrected according to polarisation     | 10,000 kg/polar |
| KCC  | Kilogram of choline chloride                       |                 |
| KPH  | Kilogram of potassium hydroxide (caustic potash)   | kg KOH          |
| KSD  | Kilogram of substance 90Â % dry                    | kg 90 % sdt     |
| HMT  | Hectometre                                         | 100 m           |
| DHS  | Kilogram of dihydrostreptomycin                    |                 |
| CEN  | Hundred items                                      | 100 p/st        |
| KCL  | Tonne of potassium chloride                        |                 |
| DTN  | Hectokilogram                                      | 100 kg          |
| GRM  | Gram                                               | g               |
| CTM  | Carats (one metric carat = 2 x 10$-<sup>4</sup>kg) | c/k             |
| CCT  | Carrying capacity in metric tonnes                 | ct/l            |
| KPP  | Kilogram of diphosphorus pentaoxide                | kg P2O5         |
| MTQ  | Cubic meter                                        | m3              |
| ASV  | %vol                                               | % vol           |
| KNS  | Kilogram of hydrogen peroxide                      | kg H2O2         |
| KSH  | Kilogram of sodium hydroxide (caustic soda)        | kg NaOH         |
| LTR  | Litre                                              | l               |
| MGM  | Milligram                                          |                 |
| MCG  | Microgram                                          |                 |
| MLT  | Millilitre                                         |                 |
| MCL  | Microlitre                                         |                 |
 
## Measurement unit qualifiers

Measurement unit qualifiers can only be applied to some measurement units.

![image](https://user-images.githubusercontent.com/61055197/93520800-f56f3180-f926-11ea-9788-82ad0ec18110.png)

The measurement units that are commonly used are Number of Articles (NAR), which are also referred to as:

* 'p/s' for items in French or German, or
* 'heads' in reference to livestock

The following table identifies the measurement unit qualifiers that can be used. Those highlighted in yellow are those that have been used since Jan 2021.

![image](https://user-images.githubusercontent.com/61055197/93520975-3d8e5400-f927-11ea-9619-752b32412f5e.png)

The following table is used to identify which qualifiers can be used alongside which measurement codes. It’s vital that the Tariff Application Platform does not allow any combination of unit and qualifier not specified in the measurements table.

|     Measurement unit    |     Description    |     Measurement unit qualifier    |     Description    |
|-|-|-|-|
|     ASV    |     %vol    |     X    |     Hectolitre    |
|     DTN    |     Hectokilogram    |     E    |     net of drained weight    |
|     DTN    |     Hectokilogram    |     F    |     of common wheat    |
|     DTN    |     Hectokilogram    |     G    |     Gross    |
|     DTN    |     Hectokilogram    |     L    |     of live weight    |
|     DTN    |     Hectokilogram    |     M    |     net of dry matter    |
|     DTN    |     Hectokilogram    |     R    |     of the standard quality    |
|     DTN    |     Hectokilogram    |     S    |     of sugar with a yield in white sugar of 92%    |
|     DTN    |     Hectokilogram    |     Z    |     per 1% by weight of sucrose    |
|     KGM    |     Kilogram    |     A    |     Total alcohol    |
|     KGM    |     Kilogram    |     E    |     net of drained weight    |
|     KGM    |     Kilogram    |     G    |     Gross    |
|     KGM    |     Kilogram    |     P    |     of lactic matter    |
|     KGM    |     Kilogram    |     S    |     of sugar with a yield in white sugar of 92%    |
|     KGM    |     Kilogram    |     T    |     of dry lactic matter    |
|     LTR    |     Litre    |     A    |     Total alcohol    |
|     MTQ    |     Cubic meter    |     C    |     1 000    |
|     NAR    |     Number of items    |     B    |     per flask    |
|     TNE    |     Tonne    |     E    |     net of drained weight    |
|     TNE    |     Tonne    |     I    |     of biodiesel content    |
|     TNE    |     Tonne    |     J    |     of fuel content (usually in form of tallow, stearin, paraffin wax or   other waxes, including the wick)    |
|     TNE    |     Tonne    |     K    |     of bioethanol content    |
|     TNE    |     Tonne    |     M    |     net of dry matter    |
|     TNE    |     Tonne    |     R    |     of the standard quality    |
|     TNE    |     Tonne    |     Z    |     per 1% by weight of sucrose    |


### Managing duties

When a trader declares goods for import, they usually have to declare the weight of their goods in kilograms (KGM), but goods may also be measured in:

* number of items for livestock
* volume in litres for liquid items
* number of pairs for socks

The trader is asked to complete Box 41 on the single administrative document (SAD) form. The trader must enter the numeric value and the supplementary unit, for example 247 items (NAR) or 15,000 litres of pure alcohol (LPA).

## Measure component data structures

![image](https://user-images.githubusercontent.com/61055197/93506190-d4511580-f913-11ea-878a-924132f86482.png)

### Measure condition components

![image](https://user-images.githubusercontent.com/61055197/93506182-cf8c6180-f913-11ea-8a06-49b983015b3d.png)

Measure conditions may be attached to conditions instead of to measures themselves. Measure condition components differ from measure components only in that they are attached to the condition and not the measure itself.

Measure condition components and measure components must not be applied together.

## Business rules

Read the business rules for measure components in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/measures.html).