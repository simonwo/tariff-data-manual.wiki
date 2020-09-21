# Measures conditions

### Introduction to measure conditions

* Not all measures apply in all circumstances – approximately half of all the measures on the EU database are usable by traders only under certain conditions – for example, the presentation of a document.
* The screen grab to the right (top) show ‘bison carcasses’ on the UK Trade Tariff Service.
* The highlighted column indicates all the conditions that apply to the import of the good under certain circumstances.
* Below shows the detail of the condition for veterinary control – an EU wide measure that ensures that animal product is checked by the relevant professionals before ingress to the EU to protect against lower standards.
* The pages below identify
  * the nature of conditions (what data they require)
  * the types of conditions
  * etc ...

![image](https://user-images.githubusercontent.com/61055197/93779091-83486680-fc1e-11ea-8e12-695e654b9516.png)

Any comment re: the difference between the EU and UK tariffs needs to be considered in the context of the NI Protocol, which means that the EU tariff continues to apply to a part of the EU’s customs territory.Even if we do not use the condition code in the UK, DIT needs to be aware of its function.

**Anatomy of a condition**

![image](https://user-images.githubusercontent.com/61055197/93779468-f2be5600-fc1e-11ea-951a-f4944b9eb40a.png)

The diagram to above illustrates the primary data fields associated with a measure condition, as follows:

|    <br>Field                                                 |    <br>Data type                       |    <br>Description                                                                                                                                                     |
|--------------------------------------------------------------|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|    <br>oid                                                   |    <br>integer   (PK)                  |    <br>primary   key of the individul record – see document on keys                                                                                                    |
|    <br>measure_condition_sid                                 |    <br>integer                         |    <br>Unique   identifier for the measure condition                                                                                                                   |
|    <br>measure_sid                                           |    <br>integer   (FK)                  |    <br>Foreign   key to the measure table via its unique identifier. A condition is only ever   related to a single measure and not shared across multiple measures    |
|    <br>condition_code                                        |    <br>varchar(255)                    |    <br>Despite   the 255 character length, this is actually a 1-digit character code, as per   slide “Condition codes currently in use” above                          |
|    <br>component_sequence_number                             |    <br>integer                         |    <br>The   sequence in which the conditions are to be listed – is most important with   sequentially listed condition types, such as V (Entry Price System).         |
|    <br>condition_duty_amount                                 |    <br>float                           |    <br>The   trigger price that causes a give condition to take effect – see below                                                                                     |
|    <br>condition_monetary_unit_code                          |    <br>varchar(255)   (FK)             |    <br>The   monetary unit of that trigger price                                                                                                                       |
|    <br>condition_measurement_<br>     unit_code              |    <br>varchar(3)   (FK)<br>   <br>    |    <br>The   measurement unit of that trigger price                                                                                                                    |
|    <br>condition_measurement_<br>     unit_qualifier_code    |    <br>varchar(1)   (FK)               |    <br>The   measurement unit qualifier of that trigger price                                                                                                          |
|    <br>action_code                                           |    <br>varchar(255)   (FK)             |    <br>The   action to take in response to a condition being met – see below                                                                                           |
|    <br>certificate_type_code                                 |    <br>varchar(1)   (FK)               |    <br>The   type of certificate required (if needed)                                                                                                                  |
|    <br>certificate_code                                      |    <br>varchar(3)   (FK)               |    <br>The   specific certificate required (if needed)                                                                                                                 |

**Conditions - relationships**

![image](https://user-images.githubusercontent.com/61055197/93780436-10d88600-fc20-11ea-94b2-9b5b3738f6d3.png)

* This is a simplified view of the relationships of the measure_conditions with other data entities, for example all description tables are omitted.
* Of the tables noted here, pay special attention to measure_conditions, measures and measure_condition_components, as the rest are just foreign key tables.
* It is key to understand the apparent duality of some of the fields in the measure_conditions and measure_condition_components tables (as highlighted by the marquees on the diagram).

### Condition codes

**Condition codes currently in use**

A condition code identifies what sort of condition is to be fulfilled in order for the action to be carried out. The table below identifies the condition codes that are currently in use (12.01.20) in the EU Tariff. This is not all possible condition codes – there are a number that have been used in the past that are no longer in use. The highlighted rows are those that are in use most frequently, and, importantly are likely to be used most frequently in the UK tariff.

![image](https://user-images.githubusercontent.com/61055197/93781194-066abc00-fc21-11ea-9aad-4691067d9f91.png)

**Measure conditions and condition components**

![image](https://user-images.githubusercontent.com/61055197/93781575-6cefda00-fc21-11ea-859e-6d27c3c1cd0e.png)

* Going back to the list of condition codes, there are a number of condition codes which make reference to a minimum or maximum import price, otherwise known as a reference price (or trigger price). These are highlighted in blue to the left.
* The most frequent & volatile example of this in the EU tariff is condition type V – this is used to manage the Entry Price System (detailed later).

![image](https://user-images.githubusercontent.com/61055197/93781509-5b0e3700-fc21-11ea-9229-629cd227fe9b.png)

* In this case, and the other condition codes that follow the same pattern, the fields in the measure condition code table (that start condition_) represent the trigger price: the fields in the measure_condition_components table represent the duties that will be payable a a result of the trigger condition having been met.
* Example overleaf …

**Conditions and condition components – cherry tomatoes**

If there is a complex mechanism to be demonstrated, it is a fair bet that it can be highlighted using cherry tomatoes, which attract most complexities - tomatoes plus another c. 30 commodities are subject (in the EU) to the Entry Price System.

![image](https://user-images.githubusercontent.com/61055197/93781973-e687c800-fc21-11ea-96bb-1f5ec52a3bbe.png)

In the diagram above (taken from the Trade Tariff Service), the measure condition trigger fields are highlighted in the red marquee.

The payable duty amounts are highlighted in blue – if the trigger condition is met (in this case if a consignment of tomatoes comes into the country at a price lower than or equal to a given threshold (trigger price), then the duty charged will be increased.

**Boiling it down, there are only really 2 condition mechanics**

|    <br>Does the trader have the right documentation?    |                                                                     |
|---------------------------------------------------------|---------------------------------------------------------------------|
|    <br>A                                                |    <br>Presentation   of an anti-dumping/countervailing document    |
|    <br>B                                                |    <br>Presentation   of a certificate/licence/document             |
|    <br>C                                                |    <br>Presentation   of a certificate/licence/document             |
|    <br>H                                                |    <br>Presentation   of a certificate/licence/document             |
|    <br>Q                                                |    <br>Presentation   of an endorsed certificate/licence            |
|    <br>Y                                                |    <br>Other   conditions                                           |
|    <br>Z                                                |    <br>Presentation   of more than one certificate                  |

|    <br>Is the price higher than a reference price?    |                                                                                                                                                                  |
|-------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|    <br>E                                              |    <br>The   quantity or the price per unit declared, as appropriate, is equal or less   than the specified maximum, or presentation of the required document    |
|    <br>I                                              |    <br>The   quantity or the price per unit declared, as appropriate, is equal or less   than the specified maximum, or presentation of the required document    |
|    <br>F                                              |    <br>The   net free at frontier price before duty must be equal to or greater than the   minimum price (see components)                                        |
|    <br>L                                              |    <br>CIF   price must be higher than the minimum price (see components)                                                                                        |
|    <br>M                                              |    <br>Declared   price must be equal to or greater than the minimum price/reference price (see   components)                                                    |
|    <br>R                                              |    <br>Ratio   "net weight/supplementary unit" is equal to or higher than the   condition amount                                                                 |
|    <br>U                                              |    <br>Ratio   "declared value/supplementary unit" should be higher than the   condition amount                                                                  |
|    <br>V                                              |    <br>Import   price must be equal to or greater than the entry price (see components)                                                                          |

The different varieties of condition code are really just variations on two themes:
* is documentation right?
* is the price > x?

### Action codes

* If the condition code identifies the type of condition that has to be met, then the action code identifies the type of action that will be taken in response.
* The table to the right lists the action codes that can be associated with a condition
* The action code is mandatory – there is no value in a condition if there is no action to be taken on the back of it.
* The list to the right is initially daunting – it is simplified when one observes that most action codes have a positive / negative variant: most action codes come in pairs

| ID | Description                                                                                                                           |
|----|---------------------------------------------------------------------------------------------------------------------------------------|
| 01 | Apply the amount of the action (see components)                                                                                       |
| 02 | Apply the difference between the amount of the action (see components) and the price at import                                        |
| 03 | Apply the difference between the amount of the action (see components) and CIF price                                                  |
| 04 | The entry into free circulation is not allowed                                                                                        |
| 05 | Export is not allowed                                                                                                                 |
| 06 | Import is not allowed                                                                                                                 |
| 07 | Measure not applicable                                                                                                                |
| 08 | Declared subheading not allowed                                                                                                       |
| 09 | Import/export not allowed after control                                                                                               |
| 10 | Declaration to be corrected - box 33, 37, 38, 41 or 46 incorrect                                                                      |
| 11 | Apply the difference between the amount of the action (see components) and the free at frontier price before duty                     |
| 12 | Apply the difference between the amount of the action (see components) and the CIF price before duty                                  |
| 13 | Apply the difference between the amount of the action (see components) and the CIF price augmented with the duty to be paid per tonne |
| 14 | The exemption/reduction of the anti-dumping duty is not applicable                                                                    |
| 15 | Apply the difference between the amount of the action (see components) and the price augmented with the countervailing duty (3,8%)    |
| 16 | Export refund not applicable                                                                                                          |
| 24 | Entry into free circulation allowed                                                                                                   |
| 25 | Export allowed                                                                                                                        |
| 26 | Import allowed                                                                                                                        |
| 27 | Apply the mentioned duty                                                                                                              |
| 28 | Declared subheading allowed                                                                                                           |
| 29 | Import/export allowed after control                                                                                                   |
| 30 | Suspicious case                                                                                                                       |
| 34 | Apply exemption/reduction of the anti-dumping duty                                                                                    |
| 36 | Apply export refund                                                                                                                   |                                    

**Action codes that go together**

Many of the action codes are actually part of an action code pair. The smaller of the two is usually the negative action and the larger is the complementary positive action (e.g. x is not allowed vs x is allowed).

The following pairs of action codes always go together:

|    <br>Pair                       |    <br>Description                                                                                                                        |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
|    <br>04   is paired with 24     |    <br>The   entry into free circulation is not allowed / Entry into free circulation   allowed                                           |
|    <br>05   is paired with 25     |    <br>Export   is not allowed / Export allowed                                                                                           |
|    <br>06   is paired with 26     |    <br>Import   is not allowed / Import is allowed                                                                                        |
|    <br>07   is paired with 27     |    <br>Measure   not applicable / Apply the mentioned duty                                                                                |
|    <br>08   is paired with 28     |    <br>Declared   subheading not allowed / Declared subheading allowed                                                                    |
|    <br>09   is paired with 29     |    <br>Import   / export not allowed after control / Import/export allowed after control                                                  |
|    <br>14   is paired with 34     |    <br>The   exemption / reduction of the anti-dumping duty is not applicable / Apply   exemption / reduction of the anti-dumping duty    |
|    <br>16   is paired with 36     |    <br>Export   refund not applicable / Apply export refund                                                                               |

**Example of a pos / neg dual action code**

* These codes are typically used for restrictions that require some sort of documentation (certificate or license), although they may be used in all kids of circumstance (e.g. setting tiered duties for Trade Remedies).
* Here is an example on the UK Trade Tariff Service of a pair of conditions with pos / neg action codes – the positive being condition 1, the negative condition 2.

![image](https://user-images.githubusercontent.com/61055197/93787405-58fba680-fc28-11ea-956c-b8de9fb412bf.png)

|    <br>                                             |    <br>Condition 1    |    <br>Condition 2    |
|-----------------------------------------------------|-----------------------|-----------------------|
|    <br>measure_condition_sid                        |    <br>1248652        |    <br>1248653        |
|    <br>measure_sid                                  |    <br>3604666        |    <br>3604666        |
|    <br>condition_code                               |    <br>B              |    <br>B              |
|    <br>component_sequence_number                    |    <br>1              |    <br>2              |
|    <br>condition_duty_amount                        |    <br>null           |    <br>null           |
|    <br>condition_monetary_unit_code                 |    <br>null           |    <br>null           |
|    <br>condition_measurement_unit_code              |    <br>null           |    <br>null           |
|    <br>condition_measurement_unit_qualifier_code    |    <br>null           |    <br>null           |
|    <br>action_code                                  |    <br>27             |    <br>7              |
|    <br>certificate_type_code                        |    <br>Y              |    <br>null           |
|    <br>certificate_code                             |    <br>085            |    <br>null           |

* Condition code B means “Presentation of a certificate/licence/document” and is common to both conditions.
* There is no trigger price (hence 4 * null fields across both conditions).
* Action codes are complementary (27 and 7) – the 27 is the positive and the 7 is the negative.
* The certificate required to effect the positive action is Y085

**AND / OR logic for condition codes**

* Conditions are grouped together according to their condition code.
* Within that group, the individual conditions are grouped together in an OR relationship, for example, in the conditions associated with the B condition code to the right, only one of the three noted goods needs to be provided, however it must be provided alongside one of the other conditions from block E being met (provision of a document or the weight of the imported good being below 2kg).
* In this way, an additional tier is added to the logical condition model via the condition code grouping.

![image](https://user-images.githubusercontent.com/61055197/93788967-2b632d00-fc29-11ea-8ebf-af4fafc689d7.png)

![image](https://user-images.githubusercontent.com/61055197/93788939-23a38880-fc29-11ea-9aa4-4496f37639f9.png)

**Volumes of conditions**

* Do not underestimate the complexity of measure conditions – there are up to 26 conditions on measures, as per the example here on commodity code 0308110000 (Aquatic invertebrates other than crustaceans and molluscs, live, fresh, chilled, frozen, dried, salted or in brine; smoked aquatic invertebrates other than crustaceans and molluscs, whether or not cooked before or during the smoking process; flours, meals and pellets of aquatic invertebrates other than crustaceans and molluscs, fit for human consumption)against the EU (measure_sid 3566626)
* In this case, the conditions are aligned against 2 condition codes:
  * within condition code B and E respectively, any of the positive conditions will result in an acceptance of the trade.
  * at least one condition needs to be fulfilled within each of the two condition code groups.
* The intellectual knowledge of certification is a huge challenge in DIT, Defra and HMG as a whole - over the implementation period, significant effort in DIT and Defra should be expended in looking to understand certification.

![image](https://user-images.githubusercontent.com/61055197/93791467-2d7abb00-fc2c-11ea-82af-8f6faa45858a.png)

### Detailed overview of condition codes

Condition code A – Scenario 1

![image](https://user-images.githubusercontent.com/61055197/93797165-c6f99b00-fc33-11ea-95e9-0c8e087d419b.png)

* This condition code is used to modify the circumstances of an anti-dumping or anti-subsidy duty depending on the conditions stated.
* There are three scenarios in which this condition code is used, two of which have 2 related (and opposite action codes)
 * Scenario 1 – apply conditional duties depending on supply of document
 * Scenario 2 – determine if the trade can go ahead
 * Scenario 3 - determining applicability of exemption/reduction of the anti-dumping duty

Scenario 1 – apply conditional duties depending on supply of document
This is by far the most common application of conditional duties for trade remedy-related measures
The applicable duty can be conditional on the supply of a document: if the document is supplied then the duty is reduced
This scenario is executed by:
setting multiple (usually two) measure conditions with condition code A
then assigning action code 01, which states ”Apply the amount of the action”
and to each condition then assigning an applicable duty
The documents used in the EU, presumably to be followed in the UK are as follows:
D005 - Commercial invoice within the framework of undertakings
D008 - Invoice with a signed declaration
D017 - Commercial invoice within the framework of undertakings and Export Undertaking Certificate
D018 - Invoice for transactions which are not exempted from countervailing/anti-dumping duties

**Condition code A – Scenario 2**

Scenario 2 – determine if the trade can go ahead at all
Features a pair of action codes which are always supplied together and are opposites of each other
08 - Declared subheading not allowed
The trade will be rejected in CDS
This is always associated with no document being specified, therefore not presented with the trade
28 - Declared subheading allowed
This is always associated with a document being specified, therefore presented with the trade and hence, the trade being permitted
There is only one certificate that has been used in conjunction with this condition code / action code permutation
D020 - Commercial invoice and mill certificate as defined in Regulation 2015/1953
This scenario is not currently in use, but it has been used in the past

Condition code A – Scenario 3

Scenario 3 – determining applicability of exemption/reduction of the anti-dumping duty
As with scenario 2, this features a pair of conditions with complementing action codes that are always found together
Though not completely defunct, this is used only three times in current measures by the EU
The two action codes are:
34 - Apply exemption/reduction of the anti-dumping duty
14 - The exemption/reduction of the anti-dumping duty is not applicable
This basically means that the antidumping duty will be waived entirely or reduced according to the legislation. There are no conditional duties set however, therefore it is not 100% clear where the duty calculation will get its raw data from
The conditions should be applied in the sequence 34 then 14, i.e. positive followed by negative
There is only one current certificate in use that is used with this condition code / action code combination
D008 - Invoice with a signed declaration

> Conditions B, C and H are identical in meaning 

> C and H are used when multiple condition sets using the same mechanic need to be applied to the same measure.

Condition codes B, C & H

![image](https://user-images.githubusercontent.com/61055197/93797576-530bc280-fc34-11ea-8075-759993263d62.png)

* Codes B, C and H require a certificate or other document to be presented in order for the requirement to be fulfilled.
* Condition codes C & H are identical to condition code B, and there is no overt reason as to why C / H might be used instead of B – they are however sometimes used alongside code B.
* Commodity code 8418690091 provides the answer as to why there are two types of condition that are ostensibly identical, i.e. there is a desire to apply multiple conditions sets to the same measure (in this case Import control of fluorinated greenhouse gases).
* If just B had been used, it would not have been possible to apply the AND logic of the two condition groups.
* H is used only 41 times (Jan 2020); C is used c. 5,000 times whereas B is vastly more prevalent (c. 24,000 occurrences).


![image](https://user-images.githubusercontent.com/61055197/93797534-45eed380-fc34-11ea-8123-3dd56caaba5b.png)

**Condition code E**

![image](https://user-images.githubusercontent.com/61055197/93797650-6c147380-fc34-11ea-9127-79c54dfd1288.png)

* This condition code is a combination of a quantitative restriction plus a documentation requirement, i.e. a trade will be allowed provided the volume of goods is lower than the defined threshold weight (or other unit), or a document is provided that permits the trade in a larger volume of goods.
* The criteria that define these two conditions are set in the measure condition data.

![image](https://user-images.githubusercontent.com/61055197/93797793-9b2ae500-fc34-11ea-9fd0-7d12b8d3f17e.png)

**Condition code I**

![image](https://user-images.githubusercontent.com/61055197/93797859-aed64b80-fc34-11ea-9716-a0c6df520ece.png)

* These condition codes are currently used uniquely with measure types 751 and 755 (import and export control of waste)
* They are functionally identical to condition code E (see above).
* Type I is only ever used in conjunction with type E to present a send condition set of the same type, never on its own

![image](https://user-images.githubusercontent.com/61055197/93797871-b269d280-fc34-11ea-90fd-3bc10f0322e0.png)

**Condition code F**

![image](https://user-images.githubusercontent.com/61055197/93797962-cf9ea100-fc34-11ea-9f04-8637fdf12c11.png)

* These conditions allow duties to be charged against imported goods subject to Trade Remedies (Anti dumping or anti subsidy duties) that are dependent upon the unit price of the import.
* This is significantly less commonly used than condition code A, which is also used to apply conditional logic to the trade of a good subject to an AD / AS duty, but remains an option for the TRA: there are 119 such conditions against 17,000 + of type A.
* In the example to the right on measure 3571830 on commodity 2933610000 (melamine), there are two F-type conditions, which are dependent on the import price: the duties are set accordingly.
* What these conditions say is:
 * if the goods is imported at a price of higher than €1153 per tonne, then apply zero additional punitive duty (condition 1)
 * BUT if the import of the good is at a lower price, apply the difference between the import price and the punitive duty
* This essentially sets a minimum import 

![image](https://user-images.githubusercontent.com/61055197/93797978-d75e4580-fc34-11ea-8b9e-1f889fbadd51.png)
