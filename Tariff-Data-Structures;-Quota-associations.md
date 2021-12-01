# Quota associations

> A quota association is used to link together one main quota and one or more sub quotas, so that drawing down on one quota will have an impact on another. 

## What are quota associations?

* A quota association is used as a mechanism to link together quotas in such a way that the drawing down on that quota by a trader will then have an impact on another.
* The detail of the trade instruments that necessitate and make use of this function are described in detail below.
* The quota association links together two or more quotas’ definitions, which are the time-bound periods for which the volume is available.
* The association defines the link between one and only one main quota and one or more sub quotas. These are sometimes referred to respectively as parent and child quotas, though main and sub are the terms used in the data specification.

![image](https://user-images.githubusercontent.com/61055197/94258407-b479ad00-ff24-11ea-9b48-e47abe1aa68a.png)

## Where are quota associations used?

There are a number of key product areas where quota associations are used.

* Lamb, sheep and goat meat (WTO quota)
* Beef (WTO quota)
* Orange juice (Israel)
* Clothing (C. America quota of quotas)

## Data structures

The data model, if not the underlying concepts for quota associations, is simple.

```dbml
Table "Quota association" {
    main_quota_definition_sid int [fk]
    sub_quota_definition_sid int [fk]
    relation_type varchar(2)
    coefficient decimal
}

Table "Quota definition" {
    quota_definition_sid int [pk]
    quota_order_number_sid int [fk]
    validity_start_date date
    validity_end_date date
    volume decimal
    initial_volume decimal
    monetary_unit varchar(3) [fk, null]
    measurement_unit varchar(3) [fk, null]
    measurement_unit_qualifier varchar(1) [fk, null]
    maximum_precision int
    quota_critical bool
    quota_critical_threshold int
    description varchar(500)
}

Table "Quota order number" {
    quota_order_number_sid int [pk]
    quota_order_number varchar(6)
    validity_start_date date
    validity_end_date date
}

Ref: "Quota association".main_quota_definition_sid > "Quota definition".quota_definition_sid
Ref: "Quota association".sub_quota_definition_sid > "Quota definition".quota_definition_sid
Ref: "Quota definition".quota_order_number_sid > "Quota order number".quota_order_number_sid
```
* an association links to a single main (parent) quota definition and a single sub (child) definition: these definitions define the quota order number, which is a property of the definition as well as the time extent: the association will last as long as the definitions. In most cases, the definitions of main and sub quota are equally long.
* an association then has a relation type, defined below, and a coefficient, also explained below.

## Two relation types: equivalent and normal

There are two relation type values that are used to define quota associations: EQ (equivalent to main quota) and NM (normal). The two relation types define the two main uses of quota associations.

Quota associations are used:

* to provide the opportunity to spread a quota balance across multiple order numbers and to apply a weighting to the weight or volume of the individual products (relation type EQ). The weighting is defined in the corresponding `coefficient` field.
* to apply a maximum quota volume to subsidiary products (or periods) within a parent group’s volume (relation type NM)
* to allow goods to be traded evenly across multiple in-year definition periods and for balances to be transferred into a future period.

These different types were first introduced in 2010. The following rules apply:

  * the value assigned to the coefficient field is always 1.00 where the relation type is “NM”.
  * the values assigned to the coefficient field is always something other than 1.00 where the relation type is “EQ”.

Therefore, EQ is used to relate quota order numbers where volume or weight is to be interpreted differently via a simple co-efficient.

NM is used where weight or volume is the same across each related definition, however a maximum weight / volume is applied to specific commodity codes in the sub-quota, or in the case of beef WTO quotas, to allow balance to be shared equitably across an entire year.

### Key examples - Equivalence associations (EQ)

#### Sheep and goat meat – WTO quota

* The details of the trade in sheep and goat meat are set out in the [Customs (Tariff Quota) (EU Exit) Regulations](https://www.legislation.gov.uk/uksi/2020/1432).
* The reason why equivalence associations are used in this set of quotas is that there are three types of products to be traded (each represented by multiple commodities) whose imports are to be treated different, depending on what product they are.
* It is considered that 1kg of meat off the bone is to count less than 1kg of meat on the bone when determining quota allocations.

<table>
  <thead>
    <tr>
      <th>Quota Number</th>
      <th>Commodity Code</th>
      <th>Country of Origin</th>
      <th>Quota Duty Rate</th>
      <th>Quota Volume</th>
      <th>Date Quota Opens</th>
      <th>Date Quota Closes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="16">05.2013<br>(Co-efficient = 1.00)<br></td>
      <td>0204100000</td>
      <td rowspan="26">New Zealand</td>
      <td rowspan="26">Zero</td>
      <td rowspan="26">114,205,000 (kg)<br>(carcass weight)</td>
      <td rowspan="26">01 January</td>
      <td rowspan="26">31 December</td>
    </tr>
    <tr><td>0204210000</td></tr>
    <tr><td>0204220000</td></tr>
    <tr><td>0204300000</td></tr>
    <tr><td>0204410000</td></tr>
    <tr><td>0204420000</td></tr>
    <tr><td>0204501100</td></tr>
    <tr><td>0204501300</td></tr>
    <tr><td>0204501500</td></tr>
    <tr><td>0204501900</td></tr>
    <tr><td>0204503100</td></tr>
    <tr><td>0204505100</td></tr>
    <tr><td>0204505300</td></tr>
    <tr><td>0204505500</td></tr>
    <tr><td>0204505900</td></tr>
    <tr><td>0204507100</td></tr>
    <tr>
      <td rowspan="5">05.2109<br>(Co-efficient = 1.67)<br></td>
      <td>0204230011</td>
    </tr>
    <tr><td>0204230091</td></tr>
    <tr><td>0204431000</td></tr>
    <tr><td>0204503910</td></tr>
    <tr><td>0204507910</td></tr>
    <tr>
      <td rowspan="5">05.2110<br>(Co-efficient = 1.81)<br></td>
      <td>0204230019</td>
    </tr>
    <tr><td>0204230099</td></tr>
    <tr><td>0204439000</td></tr>
    <tr><td>0204503990</td></tr>
    <tr><td>0204507990</td></tr>
  </tbody>
  </table>

* The above table is from page 6 of the [reference document](https://www.gov.uk/government/publications/reference-documents-for-the-customs-tariff-quotas-eu-exit-regulations-2020) and shows the effect and implementation of quota associations (EQ type).
* The UK is allowed to import 228,254 tonnes of meat from New Zealand annually. The notes in the volume column are instrumental – “carcass weight” illustrates there is a calculation to undertake for goods of various different types in order to determine “what constitutes a tonne”.
* In this case bone-in carcases are counted as 1 tonne, boneless mutton / sheep counts as 1.81 tonnes and boneless lamb counts as 1.67 tonnes. These values are reflected in the coefficients on the printed regulation and also in the quota associations table in the database.

### Key examples - Normal associations (NM)

#### Central America "quota of quotas"

* Applicable to Nicaragua and El Salvador, a function known as a ‘quota of quotas’ has been implemented to apply a maximum import volume across multiple quotas.
* The intent is expressed as follows: "For the tariff quotas with quota order numbers from 09.7105 to 09.7138, the global yearly quota volume may not exceed the following number of items (pairs) for the respective calendar year", with a table beneath it expressing the maximum overall volume across multiple quotas.
* There is a single quota (or quota of quotas) to which a master overall volume is assigned.
* Crucially, this is purely a blanket quota exercising a maximum threshold: there are no commodities applied to the master quota: traders are also not expected to reference the quota order number on their declarations.
* The quota then has a `NM` type relationship with the 34 individual quotas that are afforded a threshold by the main quota.
* Quota volumes are applied to the individual quotas, as are related commodities.

The main quota therefore limits the maximum volume of imports, and each sub quota applies a maximum volume to each commodity.

## Business rules

Business rules for quota associations can be found in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/quotas.html).



























