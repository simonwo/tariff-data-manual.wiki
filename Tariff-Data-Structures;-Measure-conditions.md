# Measure conditions

## What measure conditions are
 
Measure conditions specify when there are conditions that must be met. For example, when documentation is required, such as veterinary documents.
 
Not all measures apply in all circumstances. Approximately half of all measures are usable by traders only under certain conditions.
 
In the Tariff, the conditions for a commodity code are listed under the 'conditions' column. 
 
## How conditions are structured
 
The following diagrams illustrate the primary data fields associated with a measure condition. 

```dbml
Table "Measure Conditions" {
  measure.condition.sid int [pk]
  measure.sid int [fk]
  condition.code varchar(1)
  component.sequence.number int [note: "The sequence in which the conditions are to be listed – is most important with sequentially listed condition types, such as V (Entry Price System). Note that the sequence starts from 1 for each condition code (so that to get final order, sort both by condition code and component sequence number)"]
  condition.duty.amount float [null] [note: "Requirement: used to store a trigger price or volume"]
  condition.monetary.unit.code varchar(3) [fk, null, note: "Requirement: used to store a trigger price or volume"]
  condition.measurement.unit.code varchar(3) [fk, null, note: "Requirement: used to store a trigger price or volume"]
  condition.meausrement.unit.qualifier.code varchar(1) [fk, null, note: "Requirement: used to store a trigger price or volume"]
  action.code varchar(2) [fk]
  certificate.type.code varchar(1) [fk, null, note: "Requirement: used to store a document to be provided"]
  certificate.code varchar(3) [fk, null, note: "Requirement: used to store a document to be provided"]
}

Table "Measures" {
  measure.sid int [pk]
}

Ref: "Measure Conditions"."measure.sid" > "Measures"."measure.sid"

Table "Measure Condition Components" {
  measure.condition.sid int [pk, fk]
  duty.expression.id int [pk, fk]
  duty.amount float [null, note: "Action: used to store a duty to be applied"]
  monetary.unit.code varchar(3) [fk, null, note: "Action: used to store a duty to be applied"]
  measurement.unit.code varchar(3) [fk, null, note: "Action: used to store a duty to be applied"]
  meausrement.unit.qualifier.code varchar(1) [fk, null, note: "Action: used to store a duty to be applied"]
}

Ref: "Measure Condition Components"."measure.condition.sid" > "Measure Conditions"."measure.condition.sid"
```

|    Field                                                 |    Data type                       |    Description                                                                                                                                                     |
|--------------------------------------------------------------|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|    oid                                                   |    integer   (PK)                  |    primary   key of the individul record – see document on keys                                                                                                    |
|    measure_condition_sid                                 |    integer                         |    Unique   identifier for the measure condition                                                                                                                   |
|    measure_sid                                           |    integer   (FK)                  |    Foreign   key to the measure table via its unique identifier. A condition is only ever   related to a single measure and not shared across multiple measures    |
|    condition_code                                        |    varchar(255)                    |    Despite   the 255 character length, this is actually a 1-digit character code, as per   slide “Condition codes currently in use” above                          |
|    component_sequence_number                             |    integer                         |    The sequence in which the conditions are to be listed – is most important with sequentially listed condition types, such as V (Entry Price System). Note that the sequence starts from 1 for each condition code (so that to get final order, sort both by condition code and component sequence number).        |
|    condition_duty_amount                                 |    float                           |    The   trigger price that causes a give condition to take effect                                                                                     |
|    condition_monetary_unit_code                          |    varchar(255)   (FK)             |    The   monetary unit of that trigger price                                                                                                                       |
|    condition_measurement_unit_code              |    varchar(3)   (FK)       |    The   measurement unit of that trigger price                                                                                                                    |
|    condition_measurement_unit_qualifier_code    |    varchar(1)   (FK)               |    The   measurement unit qualifier of that trigger price                                                                                                          |
|    action_code                                           |    varchar(255)   (FK)             |    The   action to take in response to a condition being met                                                                                           |
|    certificate_type_code                                 |    varchar(1)   (FK)               |    The   type of certificate required (if needed)                                                                                                                  |
|    certificate_code                                      |    varchar(3)   (FK)               |    The   specific certificate required (if needed)                                                                                                                 |

## How conditions are linked 
 
The following diagram is a simplified view of the relationships of the measure conditions with other data entities. Focus on measure conditions, measures and measure condition components, as the rest are foreign key tables.

![image](https://user-images.githubusercontent.com/61055197/93780436-10d88600-fc20-11ea-94b2-9b5b3738f6d3.png)

## Condition codes
 
A condition code identifies what condition must be fulfilled for the action to be carried out.
 
Some condition codes refer to a minimum or maximum import price. This is known as a reference price or trigger price. 
 
There are 2 main types of condition code:
 
1. Is the documentation correct
2. Is the price higher than a reference price

|    Does the trader have the right documentation?    |                                                                     |
|---------------------------------------------------------|---------------------------------------------------------------------|
|    A                                                |    Presentation   of an anti-dumping/countervailing document    |
|    B                                                |    Presentation   of a certificate/licence/document             |
|    C                                                |    Presentation   of a certificate/licence/document             |
|    H                                                |    Presentation   of a certificate/licence/document             |
|    Q                                                |    Presentation   of an endorsed certificate/licence            |
|    Y                                                |    Other   conditions                                           |
|    Z                                                |    Presentation   of more than one certificate                  |

|    Is the price higher than a reference price?    |                                                                                                                                                                  |
|-------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|    E                                              |    The   quantity or the price per unit declared, as appropriate, is equal or less   than the specified maximum, or presentation of the required document    |
|    I                                              |    The   quantity or the price per unit declared, as appropriate, is equal or less   than the specified maximum, or presentation of the required document    |
|    F                                              |    The   net free at frontier price before duty must be equal to or greater than the   minimum price (see components)                                        |
|    L                                              |    CIF   price must be higher than the minimum price (see components)                                                                                        |
|    M                                              |    Declared   price must be equal to or greater than the minimum price/reference price (see   components)                                                    |
|    R                                              |    Ratio   "net weight/supplementary unit" is equal to or higher than the   condition amount                                                                 |
|    U                                              |    Ratio   "declared value/supplementary unit" should be higher than the   condition amount                                                                  |
|    V                                              |    Import   price must be equal to or greater than the entry price (see components)                                                                          |

## Action codes
 
Action codes identify the type of action that will be taken in response to a condition code.
 
The following table lists the action codes that can be associated with a condition. The action code is mandatory – there is no value in a condition if no subsequent action is taken.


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

### Action codes that go together
 
Many of the action codes are part of an action code pair. The smaller of the 2 is usually the negative action. The larger is the complementary positive action.
 
The following table shows the pairs of action codes that always go together. 


|    Pair                       |    Description                                                                                                                        |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
|    04   is paired with 24     |    The   entry into free circulation is not allowed / Entry into free circulation   allowed                                           |
|    05   is paired with 25     |    Export   is not allowed / Export allowed                                                                                           |
|    06   is paired with 26     |    Import   is not allowed / Import is allowed                                                                                        |
|    07   is paired with 27     |    Measure   not applicable / Apply the mentioned duty                                                                                |
|    08   is paired with 28     |    Declared   subheading not allowed / Declared subheading allowed                                                                    |
|    09   is paired with 29     |    Import   / export not allowed after control / Import/export allowed after control                                                  |
|    14   is paired with 34     |    The   exemption / reduction of the anti-dumping duty is not applicable / Apply   exemption / reduction of the anti-dumping duty    |
|    16   is paired with 36     |    Export   refund not applicable / Apply export refund                                                                               |

## How conditions are used

Conditions on a measure are generally set up into a few separate configurations, documented by this flow diagram:

```dot
digraph "Conditions" {
  node [shape=rect]

  q_cert_change [label="Does the duty rate change\ndepending on use of a certificate?"]
  q_one_duty [label="Does every certificate or exemption\napply the same duty?"]
  a_use_measure_duty [label="Set the single duty on the measure.\nUse action 'Apply mentioned duty' on certificates/exemptions."]
  a_use_condition_duty [label="Do not set a duty on the measure.\nUse action 'Apply the amount of the action' and\nset duty individually for each certificate or price."]
  q_negative_case [label="Does a different duty apply\nif no certificate is supplied or for lowest reference price?"]
  a_set_negative_duty [label="Use action 'Apply the amount of the action' and\nset duty to be applied."]
  a_measure_not_applicable [label="Use action 'Measure not applicable' for negative case."]
  a_import_export [label="Do not set any duties.\nUse action 'import/export allowed' for each certificate or exemption.\nUse action 'import/export not allowed' for negative case."]
  q_reference_price [label="Does the duty change depending on\nthe price of the imported goods?"]
  q_import_export [label="Is the trade prevented if a\ncertificate or exemption is not supplied?"]
  a_no_condition_required [label="Conditions aren't required for this measure"]

  q_cert_change -> q_one_duty [label="Yes"]
  q_cert_change -> q_import_export [label="No"]
  q_one_duty -> a_use_measure_duty [label="Yes"]
  q_one_duty -> a_use_condition_duty [label="No"]
  a_use_measure_duty -> q_negative_case
  a_use_condition_duty -> q_negative_case
  q_negative_case -> a_measure_not_applicable [label="No"]
  q_negative_case -> a_set_negative_duty [label="Yes"]
  q_import_export -> a_import_export [label="Yes"]
  q_import_export -> q_reference_price [label="No"]
  q_reference_price -> a_use_condition_duty [label="Yes"]
  q_reference_price -> a_no_condition_required [label="No"]
}
```

## Grouping condition codes
 
Conditions are grouped together according to their condition code. 
 
Within that group, the individual conditions are grouped together in an 'or' relationship. 
 
In the following diagram, one of the 2 conditions in condition set B needs to be provided, alongside one of the 2 conditions in condition set E. 


![image](https://user-images.githubusercontent.com/61055197/93788967-2b632d00-fc29-11ea-8ebf-af4fafc689d7.png)


## Condition codes in detail
 
### Condition code A: Presentation of an anti-dumping/countervailing document
 
Condition code A modifies the circumstances of an anti-dumping or anti-subsidy duty depending on the conditions stated.
 
There are 3 scenarios in which this condition code is used. Two of these have two related and opposite action codes:

* Scenario 1 – apply conditional duties depending on supply of document
* Scenario 2 – determine if the trade can go ahead
* Scenario 3 - determine applicability of exemption/reduction of the anti-dumping duty

Scenario 1 – apply conditional duties depending on supply of document
 
This is the most common application of conditional duties for trade remedy-related measures. The applicable duty can be conditional on the supply of a document - if the document is supplied, the duty is reduced.
 
Scenario 2 – determine if the trade can go ahead at all
 
This scenario features a pair of action codes which are always supplied together and are opposites of each other.
 
This scenario is not currently in use.
 
Scenario 3 – determining applicability of exemption/reduction of the anti-dumping duty
 
As with scenario 2, this features a pair of conditions with complementing action codes that are always found together. Though not completely defunct, this scenario is used only 3 times in current measures by the EU.
 
Anti-dumping duty will be waived or reduced according to the legislation. 


### Condition codes B, C and H: Presentation of a certificate/licence/document
 
Codes C and H are used when multiple sets of condition using the same mechanic need to be applied to the same measure.
 
Codes B, C and H need a certificate or other document to be presented in order for the requirement to be fulfilled.
 
Condition codes C and H are identical to condition code B. There is no obvious reason why C or H might be used instead of B. 

### Condition code E
 
This condition code is a combination of a quantitative restriction and a need for a document. A trade will be allowed if the volume of goods is either of the following:
 
* lower than the defined threshold weight (or other unit)
* a document is provided that permits the trade in a larger volume of goods

The criteria that define these 2 conditions are set in the measure condition data as is shown in the following 2 examples.

![image](https://user-images.githubusercontent.com/61055197/93797793-9b2ae500-fc34-11ea-9fd0-7d12b8d3f17e.png)

### Condition code I
 
These condition codes are currently used only with measure types 751 and 755 (import and export control of waste).
 
They work the same way as condition code E.
 
Type I is only ever used in conjunction with type E to present a send condition set of the same type. It is never used on its own, as is shown in the following diagram.

![image](https://user-images.githubusercontent.com/61055197/93797871-b269d280-fc34-11ea-90fd-3bc10f0322e0.png)

### Condition code F
 
These conditions allow duties to be charged against imported goods subject to anti-dumping or anti-subsidy duties that are dependent upon the unit price of the import.
 
It is used less often than condition code A, which also applies conditions to the trade of goods subject to an anti-dumping or anti-subsidy duty. 
 
There are 119 instances of condition code F being used and more than 17,000 instances of condition code A. 
 
The following shows measure 3571830 on commodity 2933610000 (melamine). There are 2 F-type conditions, which are dependent on the import price and the duties are set accordingly.
 
What these conditions say is if the good is imported at a price of higher than €1153 per tonne, then apply zero additional punitive duty (condition 1). If the import of the good is at a lower price, apply the difference between the import price and the punitive duty. This sets a minimum import.

![image](https://user-images.githubusercontent.com/61055197/93797978-d75e4580-fc34-11ea-8b9e-1f889fbadd51.png)

### Condition code L: CIF price must be higher than the minimum price 
 
Condition code L is always applied to measures of type 652 in the TARIC (additional duty based on CIF price). It is no longer used in the UK.

### Condition code M
 
Condition code M is used in 2 circumstances. The first is in managing supplied credibility checks of the following type:

* 430 Control of particulars of the declaration (suspicious value/net weight or value/supplementary unit)
* 483 Declaration of subheading submitted to restrictions (value)

A credibility check is a mechanism that is employed in a border system to attempt to reduce errors in declarations. It does this by enforcing a check on the weight versus item count ratio of a declaration, for example.
 
430 and 483 are measures (along with 431) are used to ensure that discrepancies are avoided.
 
The second circumstance deals with Trade Remedies. The existing conditions of this type are against measure type ID 552 (definitive anti-dumping duty). There's no reason why these would not also be assigned to measure types 551, 553 and 554. 
 
In the following examples there are 2 conditions which behave more or less the same as condition type F, where the applicable punitive duty is dependent on the declared price.

![image](https://user-images.githubusercontent.com/61055197/93821534-970fbf00-fc56-11ea-9ded-0909e536e23d.png)

### Condition code Q: Presentation of an endorsed certificate/licence
 
Condition type Q is used in all cases where a measure is put in place to represent a licensed quota. And in all cases it refers to the single licence Y100 (special entries on the import licence AGRIM). It is only used for licensed and origin quotas in measures of the following type:

* 122 Non preferential tariff quota
* 123 Non preferential tariff quota under end-use
* 142 Tariff preference
* 143 Preferential tariff quota

### Condition code R
 
This is used to apply conditions to credibility checks to ensure the weight looks right against the number of declared goods. The supplementary unit identifies what additional unit beyond the KGM weight must be supplied by the trader on declaring their import.

### Condition code U
 
This is used to apply conditions to credibility checks to ensure the declared value looks right against the number of declared goods. The supplementary unit identifies what additional unit beyond the kilogramme weight must be supplied by the trader on declaring their import.

### Condition code V – The Entry Price System
 
The Entry Price System (EPS) is a complex mechanism to apply tiered duties to 31 agricultural products, mostly fruit. The UK does not use the EPS.
 
The following example shows the EPS in action for the third country duty for cherry tomatoes. The duties that are applicable depend on the import price: the cheaper the import, the more expensive the duty. The purpose of this is to protect domestic growers in Europe from influxes of very cheap goods.

![image](https://user-images.githubusercontent.com/61055197/93823127-359d1f80-fc59-11ea-91c2-5c72639d322e.png)

In the following example, each row is a price threshold: if the import price falls below a given threshold, then the duty from the row below is charged.

![image](https://user-images.githubusercontent.com/61055197/93823436-b825df00-fc59-11ea-8bea-46fc0806bdb8.png)

### Condition code Y: Other conditions
 
These miscellaneous conditions are linked to in a similar way that certificates are referenced - using the certificate type code and certificate code fields. Some examples of conditions that are referenced by condition code Y are as follows:

* Y019 Request for preferential treatment for Iceland
* Y021 Request for EEA preferential treatment
* Y034 Derogation from export prohibition by virtue of Article 4.1 of Council Regulation (EU) 2017/1509
* Y037 Goods exempted from the prohibition – biathlon equipment

None of the conditions linked to via the condition code ‘Y’ utilise the price threshold fields.

### Condition code Z: Presentation of more than one certificate
 
At the moment this condition code is only used on national P and R measures. 
 
The following are the measure types where Z is used:

* ATT Attestation Document (horticulture and potatoes)
* CEX DCMS Open General Export Licence
* COE Home Office Controlled Drugs (export)
* COI HMI Conformity Certificate (fruit and veg) issued in UK
* EQC Certificate of Conformity
* HOP Home Office Precursor Chemical Authorisation
* PRE Home Office Precursor Chemicals
* PRT Home Office Controlled Drugs (import)

There is no reason why this condition code should be used in preference to B, C or H. 
 
There are occasions where the Z type is used, but only one positive condition is included. 

## Business rules 

Read the business rules for measure conditions in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/measures.html).