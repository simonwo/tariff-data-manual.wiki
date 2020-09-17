# Measures
### Introduction to measures
A measure is the fundamental raison d’être of the tariff – every piece of trade legislation that is intended to impact the trade of goods through a country’s borders must end up in a measure (or usually more than one).

If there is no measure, then the border systems will not react.

A measure is an atomic unit: according to the Tariff, it is “the application, during a certain period, of an aspect of the Union tariff and commercial legislation to goods imported from a certain origin or exported to a certain destination” which sums it up quite nicely.

A measure equates to a single line on the “Trade with the UK tool” - [https://www.gov.uk/get-rules-tariffs-trade-with-uk](https://www.gov.uk/get-rules-tariffs-trade-with-uk)

A measure equates to a single line on the Trade Tariff Service (UKTT) - [https://www.trade-tariff.service.gov.uk/sections](https://www.trade-tariff.service.gov.uk/sections)

Below is a page from the UKTT for Asses (the animal) – each alternating grey & white line is a single measure. Some commodity codes can have hundreds of measures assigned to them.

![](https://user-images.githubusercontent.com/61055197/92616091-bbae8300-f2b5-11ea-8997-8fe2a54ffee7.png)


**What a measure is not!**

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

**The UK tariff is currently a combination of EU and national measures**

Until the end of the Transition Period, we remain a part of the EU’s customs union. As a result of this, we do not get to determine our own trade policy: we cannot enforce our own trade agreements (though we can begin to negotiate them); we cannot impose punitive anti-dumping duties, nor can we decide our own MFN duties.

But we can manage certain aspects of the duties & regulatory controls that are applied to imports and exports.

The EU build all of their measures in their Taric application and then export them overnight for common application across all of the 28 member states (including us). This will continue until (at the earliest) Jan 1st 2021.

Meanwhile, the UK (and all of the other members states) as permitted to manage some aspects that influence trade policy, namely:
* VAT
* Excise
* National prohibitions and restrictions

![](https://user-images.githubusercontent.com/61055197/92616495-32e41700-f2b6-11ea-93b3-06889de94145.png)

**The Tariff is a big relational database centred around the measure**

There are training packs dedicated to each of these areas, so this is just a very brief introduction.

![](https://user-images.githubusercontent.com/61055197/92616842-9d955280-f2b6-11ea-850a-14bb2c5767ef.png)

**Measure types & responsibilities prior to the TP**

* There are c. 260 measure types in existence prior to the end of the Transition Period (TP).
* Some of these have not been used in some time and can be considered as dead, even if they are not formally terminated on the database.
* c. 80 of these are VAT and excise measures that DIT will never get involved in
* There remain about 85 measure types that will crop up over the course of the next year and will need to be understood, even if some of these are going to be omitted from the UK tariff (in the first instance).
* The measure types can be broadly broken in to the following groups, with the table to the right showing the division of responsibility between the EU and the member states, represented for the UK by HMRC.
* These will evolve after the TP (Jan 2021).

| Responsibility | Instrument |
|-|-|
| The EU | Third country (MFN) duties <br> Tariff preferences in Trade Agreements<br> Quotas in Trade Agreements <br>WTO quotas<br> Autonomous tariff quotas <br>Trade Remedies & safeguards<br> Duty suspensions <br> Agricultural safeguards <br>Supplementary units <br> Credibility checks <br> Surveillance measures <br> Common prohibitions and restrictions |
| The member states (HMRC for the UK) | National prohibitions and restrictions <br>VAT <br>Excise |

**Measure types & responsibilities post-TP**

After the Transition Period, there will be a great degree of similarity in the applicable trade measures. The UK is not revolutionising the types of trade measures that are to be imposed.

The major difference in responsibility will see the MTPO team in DIT’s Trade Policy Group replacing the role of the EU in co-ordinating and maintaining the measures that were previously seen as pan-European.

There are a number of other changes too, as per the notes column
These groups of measure types are detailed in subsequent pages.

| Responsibility | Instrument | Notes |
|-|-|-|
| DIT MTPO | Third country (MFN) duties<br> Tariff preferences in Trade Agreements<br> Quotas in Trade Agreements<br> WTO quotas <br>Autonomous tariff quotas<br> Trade Remedies & safeguards <br>Duty suspensions <br>Agricultural safeguards <br>Supplementary units <br>Credibility checks <br>Surveillance measures All prohibitions and restrictions | Yes<br> Yes<br> Yes<br> Yes<br> Yes<br> Yes<br> Yes, but these will become ‘reliefs’<br> These will be not feature post-IP <br>Yes <br>Managed by CDS risking module <br>No longer required There are only UK P&R |
| HMRC | National prohibitions and restrictions<br> VAT<br> Excise | Therefore dividing activity makes no sense<br> Yes<br> Yes |

**National P&R**

There are c. 14 national prohibition and restriction type measures that are currently managed by the HMRC tariff management team. In the future, these will be translation into standard measures managed by the MTPO. After the Transition Period, there will be no differentiation between measures formerly provided by the EU and national P&R.

| ID | Description | Measure count (Jan 20) | UK measure type |
|-|-|-|-|
| AHC | Animal Health Certificate | 2433 | 350 |
| AIL | Health and Safety Executive Import Licensing Firearms and Ammunition | 55 | 351 |
| ATT | Attestation Document (horticulture and potatoes) | 12 | 352 |
| CEX | DCMS Open General Export Licence | 7 | 353 |
| COE | Home Office Controlled Drugs (export) | 46 | 354 |
| COI | HMI Conformity Certificate (fruit and veg) issued in UK | 30 | 355 |
| CVD | Common Veterinary Entry Document (CVED) | 2176 | 356 |
| EQC | Certificate of Conformity | 34 | 357 |
| HOP | Home Office pre-cursor chemical authorisation | 12 | 358 |
| HSE | Health and Safety Executive (imports) | 12 | 359 |
| PHC | Phytosanitary Certificate (import) | 174 | 360 |
| PRE | Home Office Pre-cursor chemicals | 86 | 361 |
| PRT | Home Office Controlled Drugs (import) | 405 | 362 |
| QRC | Quarantine Release Certificate | 78 | 363 |

The CVD measure type is a complete duplicate of measure type 410 (Veterinary control) applied in the Taric measures.
Measures of this type are being removed from the UK Tariff in Feb 2020.

**Measures and geographical areas**

The data model allows a single measure to be attached to a single geographical area.

In this context a geographical area can mean:
* a single country (or region1)
* a group of countries

The group of countries may be a formal trading bloc, like the EU or CARIFORUM (Caribbean Trading Nations)

In the geography is a group, then individual countries within that group may also be excluded.

For example, while Haiti is a part of CARIFORUM (both officially and in the Tariff), it is excluded from all preferential measures of the Caribbean EPA (Economic Partnership Agreement), as it has yet to ratify the treaty.

[Insert graph here]

**Measures and commodity codes**

* A measure is applied to a single commodity code only
* While a trade instrument (FTA, import restriction etc.) may and is likely to cover multiple commodity codes, this results in the creation of many individual measures.
* The Tariff database employs inheritance to apply measures – there are up to 13 tiers in the commodity code hierarchy.
* In theory, a measure can be applied at any tier in that hierarchy and inherited down. In practice, measures are very rarely assigned at HS chapter (the first tier in the hierarchy).
* While this inheritance is great for accelerating the creation of measures, it brings complexity in terms of business rule adherence.
* A measure cannot exist in a hierarchy in the same context (i.e. same measure type, same comm code tree, same date period, same measure type etc.) more than once.
* So there is no concept of applying a measure at a higher tier in the database and then having it superseded by a more granular exception in a lower tier – you need to be explicit when assigning measures.
* Thus, if  commodity X has 10 children, 9 of which require a 0% duty and 1 of which requires a 50% duty, then you must assign the duties explicitly to all 10 commodities
* See the commodity code training manual for more information, especially re: business processing rule ME32.
* A commodity code or goods nomenclature item is assigned to a measure via two fields, both of which point to the same data item (goods_nomenclature_item_id and goods_nomenclature_sid).
* While a commodity code is fully characterised also by its productline_suffix (in places misspelled as producline_suffix), all measures must be assigned to commodity codes with a productline_suffix of 80, therefore this data would be superfluous on the the measure table.

**Measures and additional codes**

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

See the additional codes training manual for more information on why additional codes are used.

**Measures and time periods**

* Like most (but not all) objects on the tariff database, measures come with validity_start_date and validity_end_date fields.
* For measures, validity start dates are mandatory, whereas validity end dates are optional and usually left blank.
* Measure start dates usually coincide with the start dates of the regulations that engender them, though that is not always the case: the regulation also usually has no end date.
* A measure will have and end date when it is intended to be explicitly end-dated, e.g. a measure related to a quota, where a limited balance is available for a specific period of time, or agri measures which are intended to be updated on a metronomic basis, e.g. unit prices, if we choose to adopt these.
* Even though the Taric business processing rules document states that the measure start date under certain circumstances is optional, it is wrong.
* The schema requires a measure start date in the format yyyy-mm-dd

**Validity start dates and end dates are treated differently in the Tariff.**
* Validity start date means 00:00 at the start of the day
* Validity end date means 00:00 at the end of the day.
* Therefore a measure that starts on Jan 1st and also ends on Jan 1st lasts for a full 24 hours and not zero hours.
* There is no concept of time in the tariff for ‘Taric’ measures, i.e. those that fit into the normal EU schema, which we are adopting.
* However, for VAT and excise, the concept of time has been introduced, as this is required to time changes with budget speeches.

**Measures and regulations**

A measure is associated to two sets of regulations, depending on its status. These are referred to as follows:

**Measure-generating regulations**
* The measure-generating regulation is mandatory for all measures.
* This is the regulation that gives measures their legal base. The reference to the measure-generating regulation is split into two fields
  - measure_generating_regulation_role
  - measure_generating_regulation_id


**Justification regulations**
* The term “justification” regulation is short-hand for “justification for closing” – it is used to identify the legal base that causes the regulation to be terminated in the EU. The UK does not have a similar kind of legislative function – we will not be using the justification regulation as a way of formally auditing the closure of regulations. But there are business rules that make this piece of data critical.
* A justification regulation is not created when a measure is started unless an end-date is also supplied – however, if an end date is supplied, then the justification regulation is mandatory. If the end-date is not entered, then the justification regulation must not be supplied.
* The justification regulation must be either:
 - the measure’s measure-generating regulation, or
 - a measure-generating regulation, valid on the day after the measure’s (explicit) end date.
* When we end-date measures in TAP, we always use the measure-generating regulation as the justification regulation.

**Measures and footnotes**

* It is possible to apply footnotes to both commodity codes and to measures.
* As with anything else associated to the measure, the footnote is inherited down to child comm codes – therefore if a measure with a footnote is assigned at HS chapter, then both the measure and the footnote are inherited down to all comm codes in that chapter.
* A footnote is connected to the measure by a linking table (many-to-many) called footnote_association_measures.
* Footnotes are linked to measures for the entirety of the measure’s duration – the association does not have its own start and end dates – which differs from footnotes’ association with commodity codes, which are dated.

[insert graph]

**Measures and duties**

* Duties are applicable to some, but not all measures. If the measure type is set up with data on the “measure_component_applicable_code” field of “0” or “1”, then a component may / must be applied. If the value of this field is “2”, then the component is not permitted.
* Examples of where a duty is mandatory are 103 (Third country duty (MFN)) and 142 (Tariff preference)
* Examples of where a duty is not permitted are the majority of the prohibition and restriction measures.
* Duties may be held in one of two places:
  - directly assigned to the measure under all circumstances
  - conditionally assigned to the measure in certain conditions

_Directly-assigned duties_

* Directly-assigned duties are assigned to measures via the measure_components table
* A duty (direct- or conditionally-assigned) is often made up of more than one component, which are sequenced in ascending order, according to their duty_expression ID

_Conditionally-assigned duties_

* Conditionally-assigned duties are assigned to measures via the measure_condition_components table, via the measure_conditions table.
* These state that a certain condition needs to be fulfilled for the duty to apply, e.g. a certain entry price or supply of a certificate.
* These relationships are described in full in the measure components training manual.

**Measure components and measure condition components**

[insert graph here]

**Measures, conditions and certificates**

* A measure can be assigned any number of conditions. These are described in full in the measure conditions training manual, but are used to describe to the border systems:
  - duties that apply under certain circumstances
  - border control restrictions that apply under certain circumstances), such as the imposition of requiring a certificate or another kind of document.
* There is no limit to the number of conditions that can be assigned to a single measure, though the current max (Feb 2020) is 26 conditions.
* Please see the detailed “measure conditions” guide for a full overview of conditions in all their different flavours.

[insert graph]

**Relationship between measures and quotas**

* While First Come, First Served (FCFS) quotas are entirely separate objects on the database, it is not possible to allow traders to declare against quotas unless there is a quota measure exposing its presence to the trader – all trade instruments that are to be executed in CHIEF or CDS need measures to make them work.
* Similarly, licensed quotas are operated via measures, though they do not have the additional quota data structures associated with them that are used by FCFS quotas.

[insert graph]

* The quota structures are linked to the measures via the use of the ordernumber field. This field takes a 6-digit quota order number and is the same data that is managed in the quota_order_number_id field of the quota_order_number table and similar.
* For licensed quotas, the data is also entered into this field as a 6-digit code, but always starts ”094”.

**Modifying measures**

* In most cases, making a change to a measure is not actually a case of actually modifying that measure entity, nor the ancillary objects (such as conditions and components).
* Most fundamental changes to a measure are achieved by terminating the measure and replacing with an alternative from the date on which the change is scheduled to happen – otherwise, you run the risk of making changes to measures which have already been active and possibly declared against by traders: to change already live data, e.g. the commodity code or the applicable duties is simply not done.
* Let’s say the action were to change the measure type of a given measure such that it evolves from being a 551 (provisional anti-dumping duty) to being a 552, a final anti-dumping duty (known as definitive anti-dumping on the EU tariff). Though this is a required use case, it would never be a case of just updating the measure type of the existing measure.

* Instead:
  - the tariff manager would need to provide a date on which to make the change, which should be no earlier than tomorrow
  - the existing measure is terminated on the date before the supplied change date
  - a new measure, effectively a clone, is created starting on the change date, with the old measure type replaced with the new.
* This applies equally to the measure-generating regulation, the geography to which the measure applies, the applicable duties and conditions.
* In addition, changing fundamental details of the measure, such as the quota order number or the reduction indicator are to be achieved via replacing the measure.
* If the user is wanting to modify the assigned footnotes, then there is no need to clone the measure: adding a footnote to the existing measure is fine.

**The stopped flag**

* The stopped flag is set to ‘true’ when a regulation ends a measure using a specific function called ‘abrogation’.
* This both sets the effective end date in the regulation and the stopped flag in the measures table.
* In the UK we are not using this, however be aware that the stopped flag is mandatory.
* Please always set the stopped flag to false in all cases.

![](https://user-images.githubusercontent.com/61055197/92634413-2ff42100-f2cc-11ea-81d0-3d589cc452e0.png)

**Explosion level**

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

**The reduction indicator**

* This field is used to apply preferential Meursing tables to measures.
* The field is not mandatory and in most countries is set to null.
* Alternative values are 1 to 6, which specify the reduction level to be applied to Meursing placeholders. 
* This is discussed in the agricultural duties training manual.
![](https://user-images.githubusercontent.com/61055197/92635079-2cad6500-f2cd-11ea-9d4b-713b85d04f59.png)

**Export refunds**

* The export refund nomenclature was a specific nomenclature used for the refund on the export of some agricultural products. This nomenclature is composed of a CN code linked to a 4-digit code called "Export refund additional code".

* This has been abandoned since 2013, so the field export_refund_nomenclature_sid should be set to null in all cases.

### Entering duties
**Duty sentence deconstructor**

* The Ruby application had some usability issues in terms of entering duties. See the subsequent guide to components, which deals in the specifics of measure components, but essentially the tariff manager needs to know the measure components and potentially select multiple of these components from dropdowns.
* While this offers a decent route to ensure that no business rules are contravened, it is problematic in terms of screen space, especially for complex conditions, where multiple duties are dependent on those conditions.
* In addition, it uses a lot of JavaScript, which is not great for accessibility.
* Therefore the approach was taken to prototype something simpler – the nattily named duty sentence deconstructor.

![](https://user-images.githubusercontent.com/61055197/92720962-44342e80-f35d-11ea-95a1-8a3cebe7c35c.png)

* This tool is designed to allows you to copy and paste or type any kind of duty string in to a field and have it translated into an actual set of measure components, abided by all the Taric business rules (e.g. only ever using one duty expressions once against a measure).
* The page is unconnected at the moment, but has tested well, both in terms of its usage by policy team members and in terms of translating strings to components.
* The tool works via a combination of JavaScript (which is optional) and backend string replacement (in PHP, but easy to replicate in Python).
* The tool differentiates between supplementary unit measure types and all others – supplementary units expect to receive only a unit and in extremis a measurement unit qualifier [KGM E (per 1,000), KGM C (net of drained weight) and KGM S (of sugar with a yield in white sugar of 92%) are used] very infrequently.

![](https://user-images.githubusercontent.com/61055197/92721214-a3923e80-f35d-11ea-9693-7d680391751f.png)

![](https://user-images.githubusercontent.com/61055197/92721309-c9b7de80-f35d-11ea-82e5-eff212d4946f.png)

* The MFN measure for white chocolate is on of the more complex duties on the EU tariff. The UK is unlikely to use anything so complex, but must be able to handle similar duties, in case we revert to this level of complexity. The duty is as follows:
  - 9.10 % + 45.10 EUR / 100 kg
  - MAX 18.90 % + 16.50 EUR / 100 kg
* If you copy this into the Duty field, you get a translation of it into the 4 clauses (parts field) and from there into the 4 respective measure components
* Most important thing to note is that actually clauses 1, 3 and 4 are effectively the same duty expression – the tool has worked out not to repeat an existing duty expression, hence 01 becomes 04, which becomes 19, so as to not repeat and break business rule ME43.
* The validity column to the right is just a check (adding 1, 2, 4 and 8 to make 15) that the expression is valid according to the criteria noted bottom left.
* The PHP is rough and ready but should be easily interpretable for translation into Python and componentisation.

### Screens – measures

**Search for measures**

![image](https://user-images.githubusercontent.com/61055197/92721601-43e86300-f35e-11ea-972e-74a54987c413.png)

* The search screen is vastly cut down in comparison to the existing TAP measure search screen.
* This is a) to save on development time and b) because much of the functionality has not proven to be particularly useful – the original project delivered the capability to search on anything.
* Performance is a challenge on search results, as the data needs to be returned from multiple tables, especially re: duties and conditions, and especially where the SQL contains a LIKE clause.
* Search should be against at least all of the criteria on the screen to the left.
* In the case of commodity code and regulation, the operator dropdown should include both “is one of” and “starts with” to allow exact matches, stemmed matches and searches against multiple precise items (by request of the policy team).
* Use type ahead on measure type, geography and quota order number fields.

**Measures search results**

![image](https://user-images.githubusercontent.com/61055197/92721862-a5a8cd00-f35e-11ea-9711-5d2802ac3173.png)

Search results screen is common across most data objects – with measures (and quotas), the most important point to note is that there is no left-hand side filter capability - there is no room, as there is so much data that need to be returned. Search results table must include:

* View of number of results returned (above and below table)
* Link to export the entire dataset (not just the current page) to CSV
* Button to work with selected measures (both above and below the table)
* Table in GDS table style, but with font size shrunk to 12 point to fit the requisite volume of data.
* Table headers with sort controls, as appropriate (no value in sorting on measure_sid, duties, exclusions, conditions, footnotes, status).
* Tooltip controls on table headers where appropriate – on this form especially useful on the conditions column, which is complex
* For the measure SID column, it must be possible to select all measures, for use in the “work with” functions
* For each measure, click on the measure_sid column value to navigate to the specific measure
* Click on data in the regulation column to navigate to that regulation.
* Click on data in the type (measure type) column to navigate to that measure type.
* Click on data in the additional code column to navigate to that additional code.
* Click on data in the geography and exclusions column to navigate to that geography.
* Click on data in the QON (Quota order number) column to navigate to that quota order number.
* Show status as icon
* Under table show paging – this screen grab has been doctored to show only 10 results: suggestion is 100 results per page for measures.

**Display of complex conditions**

![image](https://user-images.githubusercontent.com/61055197/92722197-21a31500-f35f-11ea-995f-b4d6bf4cd03c.png)

The data in the conditions column is potentially very complicated and needs to be represented on the search results form – especially with Trade Remedies, the duties may be held in the conditions and this is perhaps the critical piece of information being sought.

The colour coding is helpful in separating out the components of a condition, all of which are important to the processing of the data in CDS, Gems and Caesar

For each line in the conditions column, this is what is meant:

* blue – the condition code and sequence number
* purple – the reference price (import price greater than …)
* red – the required certificate
* green – the action code
* black – the applicable duties

Not all elements are likely to occur together – in fact the nature of conditions is such that there will either be a reference price or there will be a requirement for a certificate, not both, as per the example to the left. Taking the first row, against commodity 85 41 40 90 41 and additional code B845, the following data applies:

* Condition 1 of type A, which requires certificate D018, in which case the declared subheading is allowed
* Condition 2 of type A, which states that if no certificate is provided, then the declared subheading is not allowed (i.e. the counterpoint to condition 1)
* Condition 1 of type F, which states that if the net free at frontier price (import price) > 0.35 EUR WAT, then apply the duty 0.000%
* Condition 2 of type F, which states that if the net free at frontier price (import price) > 0.248 EUR WAT, then apply the difference between import price and duty up to 0.350%
* Condition 3 of type F, which states that if the net free at frontier price (import price) > 0.0 EUR WAT, then apply the duty 31.300%

**Extreme conditions**

![image](https://user-images.githubusercontent.com/61055197/92722598-bc035880-f35f-11ea-9072-e088585b422a.png)

**View of tooltips for columns that need explaining**

* Two examples of tooltips where the column data benefits from more explanation – the most important one here is the conditions tooltip, where there is potentially a lot of complex data (as per previous slide).
* Yes, this uses colour to indicate meaning, therefore running into some challenge for colour-blind users, however it is not the only indicator of meaning.

![image](https://user-images.githubusercontent.com/61055197/92722702-e2c18f00-f35f-11ea-818f-a33219791454.png)

**Footnotes column – can also get very busy**

![image](https://user-images.githubusercontent.com/61055197/92722796-07b60200-f360-11ea-893d-81cdfcffa2be.png)

The image to the left shows the 99 footnotes that currently apply to the import of various dual use goods into the EU.

The import control team should eventually review the complexity of this and reduce, however it is unlikely to happen for day one.

### Key user needs
|     As a …    |     I want to...     |     So that …    |     Notes    |
|-|-|-|-|
|     Tariff   Manager    |     view   a list of existing measures    |     I   can select and decide the next appropriate actions to be performed.    |     Must   Have    |
|     Tariff   Manager    |     create   a new (single) measure    |     I   can keep both the Tariff Application and the downstream border systems up to   date with the latest trade position.    |     Must   Have    |
|     Tariff   Manager    |     create   new measures in bulk    |     I   can keep both the Tariff Application and the downstream border systems up to   date with the latest trade position.    |     Must   Have    |
|     Tariff   Manager    |     edit   the properties of an existing measure      -description     -start   date     -end   date     -duties     -geographical   areas     -etc.    |     I   can update the changes imposed and also be sent to the relevant external   systems.     |     Must   Have    |
|     Tariff   Manager    |     terminate   an existing measure, either individually or in bulk    |     the   measure will not be imposed on the relevant external systems.    |     Must   Have    |
|     Tariff   Manager    |     have   a workflow process    |     All   measure changes can be validated and approved before being sent to CDS.     |     Must   Have    |
|     Tariff   Manager    |     have   a search filter     |     I   can find the measures I need quickly.    |     Must   Have    |

### Key business rules 

|     #    |     Rule    |     Notes    |
|-|-|-|
|     ME1    |     The combination of measure type + geographical area +   goods nomenclature item id + additional code type + additional code + order   number + reduction indicator + start date must be unique.    |     Required – extremely high priority     This is actually an understatement of the business rule.   There must be no crossover in dates (start or end date) of measures that shar   the same context (as described by the fields to the left). It is more than   just the start date. This and ME32 can be handled together: develop ME32 and   ME1 falls into place.    |
|     ME2    |     The measure type must exist.    |     Required – low priority     Measure types will need to be selected from a dropdown   (typeahead), but this should be checked nonetheless    |
|     ME3    |     The validity period of the measure type must span the   validity period of the measure.    |     Required – low priority     Any date related business rule should be avoided by the   Tariff managers simply not end-dating things – there is no real need to   end-date a measure type, and this should be reasserted.    |
|     ME4    |     The geographical area must exist.    |     Required – low priority     As per the measure type, this should be avoided by   selecting from a list, however this should be checked.    |
|     ME5    |     The validity period of the geographical area must span the   validity period of the measure.    |     Required – low priority     As per the measure type check, this is required, but can   be avoided by not end-dating geographical areas (which is unnecessary).    |
|     ME6    |     The goods code must exist.    |     Required – high priority     Required – this should be checked on first entering the   commodity codes (goods code, commodity code, good nomenclature item id are   all synonymous)    |
|     ME7    |     The goods nomenclature code must be a product code; that   is, it may not be an intermediate line.    |     Required – high priority     This means that the commodity code must exist with a product   line suffix of “80” and not any other value which would reflect the fact that   the commodity is an intermediate heading and nothing more.    |
|     ME8    |     The validity period of the goods code must span the   validity period of the measure.    |     Required – high priority     This is one of the more critical rules – commodity   codes do start and end on a regular basis and there must be no commodity   codes that terminate before the end date of the assigned measure(s).     This applies equally to open-ended measures on   commodity codes that are end-dated. If a commodity code is being end-dated,   and there will be a requirement to do so, then any measures against that   commodity code must also be terminated.    |
|     ME88    |     The level of the goods code, if present, cannot exceed the   explosion level of the measure type.    |     Required – medium priority     This is primarily aimed at export control measures,   which are set at 8-digits rather than at the 10-digits that are reserved for   import measure types. Explosion level is set against the measure type, and   not the measure itself. If the user attempts to assign a measure to a   10-digit commodity when the explosion level is set to 8, then ME88 will be   triggered (see page earlier in deck re: explosion level).    |
|     ME16    |     Integrating a measure with an additional code when an   equivalent or overlapping measures without additional code already exists and   vice-versa, should be forbidden.    |     Required – high priority     This mostly impacts trade remedies, but also EU   additional code types (most of which will not carry forward), such as route   of ingress additional codes (see separate guide). What this means is that, if   there are measures set up against a combination of a commodity code and an   additional code, then it is not permitted to set up a measure against just   that commodity code (without the additional code).     For instance – a Trade Remedy is in place, where this   has involved creating an anti-dumping measure against a commodity code   (0102030405) and an additional code (C233 – Shanghai Industries). The duty   has been set to 25% (punitive specifically against Shanghai Industries).     It must not be possible to set up a measure for the   same time period, of the same type against just comm code 0102030405 with no   additional code. Border systems do not like ambiguity. Instead, the   additional codes presented for that context must cover the full universe of   options – e.g. residual (All other companies A999, B999, C999) codes are set   up for Trade Remedies.    |
|     ME115    |     The validity period of the referenced additional code must   span the validity period of the measure    |     Required – medium priority     As with all similar rules, this needs to be checked but   should rarely if ever come up, as Tariff Managers should not be end-dating   additional codes.    |
|     ME25    |     If the measure’s end date is specified (implicitly or   explicitly) then the start date of the measure must be less than or equal to   the end date.    |     Required – low priority     Should be checked as soon as the dates are entered into   the application. End date will in almost all circumstances by empty (Null)   for measures.    |
|     ME32    |     There may be no overlap in time with other measure   occurrences with a goods code in the same nomenclature hierarchy which   references the same measure type, geo area, order number, additional code and   reduction indicator. This rule is not applicable for Meursing additional   codes.    |     Required – extremely high priority     This is the mother of all business rules and the one   that is likely to trip DDaT and Tariff Managers up more than any other. This   is an extension of the previously described ME1 to all commodity codes in the   upward hierarchy and all commodity codes in the downward hierarchy.     Therefore it is critical that the development team   works out a way of identifying a commodity’s hierarchy from the available   data. There is no concept of parent / child relationship in the database,   rather a list of sequential numbers and indents which infer the hierarchy.     This business rule is detailed on the next pages and in   the section on import control measures. There are 40+ import control   measures, all of which do broadly one of two things: prohibit goods entirely   from being traded, or require that certain provisions are taken (e.g.   documentation). There are so many measure types precisely to avoid ME32.     See next page for details…    |

**ME32 and Jams, fruit jellies, marmalades**

![image](https://user-images.githubusercontent.com/61055197/92740913-0b548380-f376-11ea-8bb2-de09cf9d80fa.png)

* As a tariff manager, I have been asked to create a new measure for ERGA OMNES of type “Import control” at level 4 “with a sugar content exceeding 30% by weight” – 
* There is already a measure of type “Import control” at level 8 “Fruit purees obtained by sieving then brought to the boil in a vacuum, the texture and chemical composition of which have not been changed by the heat treatment”
* ME32 says no
* I can either rejig the measures in the entire hierarchy to suit to new measure OR …
* I can invent a new measure type “Import control for sieved fruit puree” … which is what the EU has done, and which we will also need to do in the future.

[have not included from page 60-88]
[have not included create new measures section in this section]