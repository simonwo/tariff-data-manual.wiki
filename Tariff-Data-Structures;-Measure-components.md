# Measure components 

> ‘Measure components’ are the elements that make up a tariff duty. 

Not all tariff measures have duties associated with them. For example, measures of type 103, 142 or 143 (third country duty, tariff preference and preferential tariff rate quota) require duties but, for example 277 import prohibition does not.

This table shows the duties or measure component column on the UK Trade Tariff service.

![image](https://user-images.githubusercontent.com/61055197/93507608-d0be8e00-f915-11ea-90f7-208e03d30913.png)

## Types of duty applied to measures

The types of duties that can be applied to a measure are:

* ‘Ad valorem’ duty, for example 0.00% or 3.60% (a percentage additional duty applied to the import duty of the goods
* specific duty: an import duty dependent on the weight or volume of goods being imported rather than the price (for example 4.200 EUR/kg or 110.00 EUR/l)
* compound duty: a combination of ad valorem and compound types (for example 3.60% + 110 EUR/l)
‘Conjunctions’ can be used to  join multiple ‘clauses’ within the duty sentence. For example, Min (down to a minimum of …) Max (up to a maximum of …)

## Measure components 

A ‘measure component’ is the term used in tariff management to describe the elements that make up a tariff duty. 
 
An example

The duties applied to the import of white chocolate into the European Union illustrate a number of the concepts behind management of duties and measure components. 

The full duty applicable to the import of white chocolate (1704903000) is as follows: 

9.10 % + 45.10 EUR / 100 kg MAX 18.90 % + 16.50 EUR / 100 kg

This is a complex duty that is a pair of compound duties joined together by a MAX conjunction.

The following shows how this is broken into multiple measure components.


![image](https://user-images.githubusercontent.com/61055197/93507687-f055b680-f915-11ea-8856-210c74c209eb.png)

## Breaking down a duty string

![image](https://user-images.githubusercontent.com/61055197/93507767-124f3900-f916-11ea-994c-21ebb8b2a923.png)

![image](https://user-images.githubusercontent.com/61055197/93507782-17ac8380-f916-11ea-8474-b70e2f2d96c0.png)

```dot
graph "Measures" {
  rankdir=LR
  node [shape=box]

  measure1 [label=Measure component]
  measure2 [label=Measure component]
  measure3 [label=Measure component]
  measure4 [label=Measure component]
  
  "Measure" -- measure1
  "Measure" -- measure2
  "Measure" -- measure3
  "Measure" -- measure4
}
```

## Duty expressions

![image](https://user-images.githubusercontent.com/61055197/93519105-b391bb80-f925-11ea-8ce6-31761d89017c.png)

Usable duty expressions

The duty expression indicates to the border system how to treat the values that are attributed to the other columns in the measure_component table.

Duty expressions cannot be changed, appended or deleted.

## Duty expression sequencing & duality

![image](https://user-images.githubusercontent.com/61055197/93519438-2c911300-f926-11ea-94d3-e60cb9a3c569.png)

![image](https://user-images.githubusercontent.com/61055197/93519449-3155c700-f926-11ea-9ff6-926aa8f00b63.png)

## How to group duty expressions

|     Requirement    |     Use duty expression …    |
|-|-|
|     To   add an ad valorem duty or specific duties …    |     01,   04, 19 and 20    |
|     To   add an ad valorem duty or specific duties after a MAX clause    |     17   and 35    |
|     To   add an ad valorem duty or specific duties after a MIN clause    |     15    |
|     To   add a Meursing placeholder …    |     12,   14, 21, 25, 27 and 29    |
|     To   add a supplementary unit    |     99    |

It is not up to you to choose which of the grouped duty expressions to use:

* use 01 in all occasions for an ad valorem duty or specific duties …
* unless there is a compound duty, in which case use 01 followed by 04

Previously we described the duty expressions 01, 04 and 19 (and 20) as being functionally identical, however, they display differently – this is solely down to the other values in the table row.

![image](https://user-images.githubusercontent.com/61055197/93520618-aa551e80-f926-11ea-9151-986cdee88d2a.png)

For standard duty expressions (excluding Meursing and supplementary units):for a  set  monetary unit  there is a specific duty. If there is no value, then it is an ad valorem duty. This is why the duty expression description is “% or amount”.

For a specified  monetary unit, there must be a measurement unit. For a specified measurement unit, you can also apply a qualifier.  It is used to specify measurement units such as “kg net weight” or “kg gross weight”.

Measurement unit qualifiers can only be applied to some measurement units.


![image](https://user-images.githubusercontent.com/61055197/93520800-f56f3180-f926-11ea-9788-82ad0ec18110.png)

The measurement units that can be used
  
NAR (number of articles) is commonly used, but can be referred to as:

* “p/s” for items in French or German, or
* “heads” in reference to livestock


## About measurement unit qualifiers

The following table identifies the measurement unit qualifiers that can be used. Those highlighted in yellow are those that have been used since Jan 2021.

![image](https://user-images.githubusercontent.com/61055197/93520975-3d8e5400-f927-11ea-9619-752b32412f5e.png)

The following table is used to identify which qualifiers can be used alongside which measurement codes. It’s vital that the TAP interface does not allow any combination of unit and qualifier not specified in the measurements table.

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

* “number of items” for livestock
* volume in litres for liquid items
* “number of pairs” for socks

The trader is asked to complete Box 41 on the SAD form (shown below) – the trader must enter the numeric value and the supplementary unit, for example 247 items (NAR) or 15,000 litres of pure alcohol (LPA).

![image](https://user-images.githubusercontent.com/61055197/93506235-e763e580-f913-11ea-9fe2-3313da065e65.png)

## Measure component data structures

![image](https://user-images.githubusercontent.com/61055197/93506190-d4511580-f913-11ea-878a-924132f86482.png)

### Measure condition components

![image](https://user-images.githubusercontent.com/61055197/93506182-cf8c6180-f913-11ea-8a06-49b983015b3d.png)

Measure conditions may be attached to conditions instead of to measures themselves.

Measure condition components measure components must not be applied together. 

Measure condition components differ from measure components only in that they are attached to the condition and not the measure itself.

## Business rules

Business rules for measure components can be found in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/measures.html).