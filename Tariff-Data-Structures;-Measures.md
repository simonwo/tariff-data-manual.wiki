# Measures

## What measures are

Measures are the building blocks of any trade tariff. They link everything together. Any law that has an effect on the trade of goods becomes one or more measures.
 
A measure is what makes border systems react when a trader imports or exports goods from one country to another. 
 
A measure is a single line on [the UK Tariff](https://www.trade-tariff.service.gov.uk/find_commodity). Some commodity codes have hundreds of measures assigned to them.
 
For example, if you [search the Tariff for cherry tomatoes](https://www.trade-tariff.service.gov.uk/commodities/0702000007#import), you will find many 'measure types' listed against this commodity code. Each one of these is a measure. 

A measure is not an overarching policy or specific enactment of that policy. In tariff terms, that is a regulation.

```dot
graph "Measures and Regulations" {
  rankdir=LR
  node [shape=box]

  measure1 [label=Measure]
  measure2 [label=Measure]
  measure3 [label=Measure]
  measure4 [label=Measure]
  
  "Regulation" -- measure1
  "Regulation" -- measure2
  "Regulation" -- measure3
  "Regulation" -- measure4
}
```

## How a measure is structured

A measure consists of a series of parts. 
 
### Goods classification
 
A measure applies to a single commodity code in the full list of products in the Tariff. This list is called [the goods classification](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/nomenclature.html#commodity-codes).
 
### Geographical area
 
A measure applies to one geographical area. A geographical area could contain more than one country. Read more about [geographical areas](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/geographical-areas.html#geographical-areas).
 
### Base regulation
 
A measure must have a single regulation which provides its justification in law. Read more about [regulations](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/regulations.html#measure-generating-regulations).
 
### Additional code
 
Additional codes are primarily used to identify companies which trade remedies should be assigned to. Read more about [additional codes](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/additional-codes.html#additional-code-types-data-entities). 
 
### Measure component
 
Measure component is the term used to describe the elements that make up a tariff duty. Read more about [measure components](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/measure-components.html#measure-components). 
 
### Quota
 
Quotas allow for goods to be imported at a reduced or zero duty rate until the quota runs out. Read more about [quotas](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/quotas.html#quotas).
 
### Measure type
 
There are about 85 different measure types. About 8 of these are related to trade remedies. Read more about [measure types](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/measure-types.html#measure-types).
 
### Footnote
 
Footnotes help explain the measure. Read more about [footnotes](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/footnotes.html#footnotes). 
 
### Measure condition
 
A measure can have any number of conditions that define the rules under certain circumstances. Read more about [measure conditions](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/measure-conditions.html#measure-conditions).
 
### Certificate
 
Certificates link to the licences that are needed to bring goods through customs. Read more about [certificates](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/certificates.html#certificates). 

### Validity dates
Measures are valid from their validity start date to their end date, unless they're suspended. Read more about [validity dates](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/validity-dates.html#validity-dates).


## National prohibition and restriction types

There are about 14 national prohibition and restriction type measures. There is no differentiation between measures formerly provided by the EU and national prohibition and restriction types.

| ID | Description |  UK measure type |
|-|-|-|-|
| AHC | Animal Health Certificate |  350 |
| AIL | Health and Safety Executive Import Licensing Firearms and Ammunition |  351 |
| ATT | Attestation Document (horticulture and potatoes) |  352 |
| CEX | DCMS Open General Export Licence |  353 |
| COE | Home Office Controlled Drugs (export) |  354 |
| COI | HMI Conformity Certificate (fruit and veg) issued in UK |  355 |
| CVD | Common Veterinary Entry Document (CVED) |  356 |
| EQC | Certificate of Conformity |  357 |
| HOP | Home Office pre-cursor chemical authorisation | 358 |
| HSE | Health and Safety Executive (imports) |  359 |
| PHC | Phytosanitary Certificate (import) |  360 |
| PRE | Home Office Pre-cursor chemicals |  361 |
| PRT | Home Office Controlled Drugs (import) |  362 |
| QRC | Quarantine Release Certificate |  363 |

The Common Veterinary Entry Document (CVD) measure type is exactly the same as measure type 410 (Veterinary control).


## Business rules

Read the business rules for measures in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/measures.html).