# Measures

> Measures are the fundamental building blocks of the tariff, they link everything together, and each piece of trade legislation that impacts the trade of goods must be translated into one or more measures. 

## About measures

Trade tariffs are made up of measures. Any law that impacts on the trade of goods through a country’s borders becomes one or more measures.

A measure is:

“the application, during a certain period, of an aspect of the tariff and commercial legislation to goods imported from a certain origin or exported to a certain destination”

A measure equates to a single line on the [UK Integrated Online Tariff](https://www.trade-tariff.service.gov.uk/find_commodity)

Below is a page from the UK trade tariff for Asses (the animal) – each alternating grey & white line is a single measure. Some commodity codes can have hundreds of measures assigned to them.

![](https://user-images.githubusercontent.com/61055197/92616091-bbae8300-f2b5-11ea-8997-8fe2a54ffee7.png)

## What is not a measure

The tariff is a sea of intermingled terminologies – terms are used in different senses by different policy areas.

For instance, in Trade Remedies, the term ‘measure’ may be synonymous with ‘case’, e.g. an investigation launched by the TRA against multiple companies/countries. In this case, the ‘case’ will of followed through to its conclusion, result in a number of measures, a Tariff would refer to them – in the case of Trade Remedies, this could result in many thousands of Tariff measures.

A measure is not an overarching policy or specific enactment of that policy: in Tariff terms, that is a regulation.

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

## Structure of a tariff

![](https://user-images.githubusercontent.com/61055197/92616842-9d955280-f2b6-11ea-850a-14bb2c5767ef.png)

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

The Common Veterinary Entry Document (CVD) measure type is exactly the same as measure type 410 (Veterinary control) applied in the Taric measures.

## Measures and geographical areas

A single measure can be attached to a single geographical area, which can be:

* a single country (or region)
* a group of countries (including formal trading blocs, like the EU or CARIFORUM)

If the geographical area is a group of countries, individual countries in that group can also be excluded.

![image](https://user-images.githubusercontent.com/61055197/93493651-0fe3e380-f904-11ea-9138-fc330c55aec2.png)

## Measures and commodity codes

* A measure is applied to a single commodity code only
* While a trade instrument (FTA, import restriction etc.) may and is likely to cover multiple commodity codes, this results in the creation of many individual measures.
* The Tariff database employs inheritance to apply measures – there are 13+ tiers in the commodity code hierarchy.
* In theory, a measure can be applied at any tier in that hierarchy and inherited down. In practice, measures are very rarely assigned at HS chapter (the first tier in the hierarchy).
* While this inheritance is great for accelerating the creation of measures, it brings complexity in terms of business rule adherence.
* A measure cannot exist in a hierarchy in the same context (i.e. same measure type, same comm code tree, same date period, same measure type etc.) more than once.
* So there is no concept of applying a measure at a higher tier in the database and then having it superseded by a more granular exception in a lower tier – you need to be explicit when assigning measures.
* Thus, if  commodity X has 10 children, 9 of which require a 0% duty and 1 of which requires a 50% duty, then you must assign the duties explicitly to all 10 commodities
* A commodity code or goods nomenclature item is assigned to a measure via two fields, both of which point to the same data item (goods_nomenclature_item_id and goods_nomenclature_sid).
* While a commodity code is fully characterised also by its productline_suffix (in places misspelled as producline_suffix), all measures must be assigned to commodity codes with a productline_suffix of 80, therefore this data would be superfluous on the the measure table.

## Measures and additional codes

A measure can be assigned to a single additional code only.

As with commodity codes, there are multiple fields used to link the measure to the single additional code:

* additional_code_type_id
* additional_code_id
* additional_code_sid

Unlike commodity codes, there is no concept of inheritance with additional codes – the code is given meaning solely by the additional code type (single digit); the additional code ID (three digits) is essentially a meaningless sequentially sourced number.

An additional code is assigned to a measure for multiple reasons, which could potentially be extended in the future:

* to reference a specific company which will be assigned anti-dumping or anti-subsidy duties
* to reference the route of ingress into the Union (wheat & other cereals)
* to reference product usage (e.g. pharmaceutical usage gets a reduced import duty)
* to reference goods pillaged from Syria & Iraq
* to reference the %age content of sugar, flour or milk fats/solids.

## Measures and time periods

* Like most (but not all) objects on the tariff database, measures come with validity_start_date and validity_end_date fields.
* For measures, validity start dates are mandatory, whereas validity end dates are optional.
* Measure start dates usually coincide with the start dates of the regulations that engender them, though that is not always the case: the regulation also usually has no end date.
* A measure will have and end date when it is intended to be explicitly end-dated, e.g. a measure related to a quota, where a limited balance is available for a specific period of time, or agri measures which are intended to be updated on a metronomic basis, e.g. unit prices, if we choose to adopt these.
* Even though the Taric business processing rules document states that the measure start date under certain circumstances is optional, it is wrong.
* The schema requires a measure start date in the format yyyy-mm-dd

### Validity start dates and end dates are treated differently in the Tariff.

* Validity start date means 00:00 at the start of the day
* Validity end date means 00:00 at the end of the day.
* Therefore a measure that starts on Jan 1st and also ends on Jan 1st lasts for a full 24 hours and not zero hours.

## Measures and regulations

A measure is associated to two sets of regulations, depending on its status. These are referred to as follows:

<ins>Measure-generating regulations:</ins>

* The measure-generating regulation is mandatory for all measures.
* This is the regulation that gives measures their legal base. The reference to the measure-generating regulation is split into two fields

  - measure_generating_regulation_role
  - measure_generating_regulation_id

<ins>Justification regulations:</ins>

* The term “justification” regulation is short-hand for “justification for closing” – it is used to identify the legal base that causes the regulation to be terminated. The UK does not have a this kind of legislative function so the justification regulation is not used as a way of formally auditing the closure of regulations. But there are business rules that make this piece of data critical.
* A justification regulation is not created when a measure is started unless an end-date is also supplied – however, if an end date is supplied, then the justification regulation is mandatory. If the end-date is not entered, then the justification regulation must not be supplied.
* The justification regulation must be either:
 - the measure’s measure-generating regulation, or
 - a measure-generating regulation, valid on the day after the measure’s (explicit) end date.
* When measures are end-dated in the UK Tariff, we always use the measure-generating regulation as the justification regulation.

## Measures and footnotes

* It is possible to apply footnotes to both commodity codes and to measures.
* As with anything else associated to the measure, the footnote is inherited down to child comm codes – therefore if a measure with a footnote is assigned at HS chapter, then both the measure and the footnote are inherited down to all comm codes in that chapter.
* A footnote is connected to the measure by a linking table (many-to-many) called footnote_association_measures.
* Footnotes are linked to measures for the entirety of the measure’s duration – the association does not have its own start and end dates – which differs from footnotes’ association with commodity codes, which are dated.

![image](https://user-images.githubusercontent.com/61055197/93493734-2722d100-f904-11ea-8be2-6abee348e61b.png)

## Measures and duties

* Duties are applicable to some, but not all measures. If the measure type is set up with data on the “measure_component_applicable_code” field of “0” or “1”, then a component may / must be applied. If the value of this field is “2”, then the component is not permitted.
* Examples of where a duty is mandatory are 103 (Third country duty (MFN)) and 142 (Tariff preference)
* Examples of where a duty is not permitted are the majority of the prohibition and restriction measures.
* Duties may be held in one of two places:
  - directly assigned to the measure under all circumstances
  - conditionally assigned to the measure in certain conditions

<ins>Directly-assigned duties</ins>

* Directly-assigned duties are assigned to measures via the measure_components table
* A duty (direct- or conditionally-assigned) is often made up of more than one component, which are sequenced in ascending order, according to their duty_expression ID

<ins>Conditionally-assigned duties</ins>

* Conditionally-assigned duties are assigned to measures via the measure_condition_components table, via the measure_conditions table.
* These state that a certain condition needs to be fulfilled for the duty to apply, e.g. a certain entry price or supply of a certificate.

## Measure components and measure condition components

![image](https://user-images.githubusercontent.com/61055197/93494129-96002a00-f904-11ea-9907-935378ced1a8.png)

## Measures, conditions and certificates

* A measure can be assigned any number of conditions. These are described in full in the measure conditions training manual, but are used to describe to the border systems:
  - duties that apply under certain circumstances
  - border control restrictions that apply under certain circumstances), such as the imposition of requiring a certificate or another kind of document.
* There is no limit to the number of conditions that can be assigned to a single measure, though the current max (Feb 2020) is 26 conditions.
* Please see the detailed “measure conditions” guide for a full overview of conditions in all their different flavours.

![image](https://user-images.githubusercontent.com/61055197/93494567-14f56280-f905-11ea-83a5-d24ddd9940c1.png)

## Relationship between measures and quotas

* While First Come, First Served (FCFS) quotas are entirely separate objects on the database, it is not possible to allow traders to declare against quotas unless there is a quota measure exposing its presence to the trader.
* Similarly, licensed quotas are operated via measures, though they do not have the additional quota data structures associated with them that are used by FCFS quotas.

![image](https://user-images.githubusercontent.com/61055197/93494596-1c1c7080-f905-11ea-9aa7-b11dd6767b1d.png)

* The quota structures are linked to the measures via the use of the ordernumber field. This field takes a 6-digit quota order number and is the same data that is managed in the quota_order_number_id field of the quota_order_number table and similar.
* For licensed quotas, the data is also entered into this field as a 6-digit code, but always starts ”054”.

## Modifying measures

* In most cases, making a change to a measure is not actually a case of actually modifying that measure entity, nor the ancillary objects (such as conditions and components).
* Most fundamental changes to a measure are achieved by terminating the measure and replacing with an alternative from the date on which the change is scheduled to happen – otherwise, you run the risk of making changes to measures which have already been active and possibly declared against by traders: to change already live data, e.g. the commodity code or the applicable duties is simply not done.
* Let’s say the action were to change the measure type of a given measure such that it evolves from being a 551 (provisional anti-dumping duty) to being a 552, a final anti-dumping duty (known as definitive anti-dumping on the tariff). Though this is a required use case, it would never be a case of just updating the measure type of the existing measure.

* Instead:
  - the existing measure is terminated on the date before the supplied change date
  - a new measure, effectively a clone, is created starting on the change date, with the old measure type replaced with the new.
* This applies equally to the measure-generating regulation, the geography to which the measure applies, the applicable duties and conditions.
* In addition, changing fundamental details of the measure, such as the quota order number or the reduction indicator are to be achieved via replacing the measure.
* Adding a footnote to the existing measure is fine.

## The stopped flag

* The stopped flag is set to `true` when a regulation ends a measure using a specific function called ‘abrogation’.
* This both sets the effective end date in the regulation and the stopped flag in the measures table.
* In the UK we are not using this, however be aware that the stopped flag is mandatory.
* Please always set the stopped flag to `false` in all cases.

![](https://user-images.githubusercontent.com/61055197/92634413-2ff42100-f2cc-11ea-81d0-3d589cc452e0.png)

## Explosion level

* While this is a field that pertains to the measure type and not the measure itself, it is worth bringing it up here. The explosion level field can formally take 5 values, as per the XSD to the right, however in practice, only the values “8” and “10” are used.
* The explosion level indicates how far down the goods classification hierarchy a measure can be assigned and the explosion level corresponds to the significant digits in the comm code. Treating comm codes as being 5 pairs of 2 digits …
* 11 12 13 10 00 – 8 significant digits (despite the 8th being a zero)
* 11 12 13 14 00 – 8 significant digits
* 11 12 13 14 10 – 10 significant digits (despite the 10th being a zero)
* 11 12 13 14 15 – 10 significant digits
* Measures of a measure type that is set to an explosion level of 8 cannot be assigned to the 3rd and 4th of the commodity codes above.
* Measures of a measure type that is set to an explosion level of 10 can be assigned to literally any commodity code.
* This impacts business rule ME88 (see below).

![](https://user-images.githubusercontent.com/61055197/92635147-451d7f80-f2cd-11ea-86d4-4f8e224f1906.png)

## The reduction indicator

* This field is used to apply preferential Meursing tables to measures.
* The field is not mandatory and in most countries is set to null.
* Alternative values are 1 to 6, which specify the reduction level to be applied to Meursing placeholders. 

![](https://user-images.githubusercontent.com/61055197/92635079-2cad6500-f2cd-11ea-9d4b-713b85d04f59.png)

## Export refunds

* The export refund nomenclature was a specific nomenclature used for the refund on the export of some agricultural products. This nomenclature is composed of a CN code linked to a 4-digit code called "Export refund additional code".
* This has been abandoned since 2013, so the field export_refund_nomenclature_sid should be set to null in all cases.

## Business rules

Business rules for measures can be found in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/measures.html).