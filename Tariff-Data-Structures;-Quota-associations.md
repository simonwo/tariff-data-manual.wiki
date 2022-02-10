# Quota associations

> A quota association links quotas together. 

If 2 quotas are linked, when a trader claims against one it has an impact on the other.  

Quota associations define the link between one main quota and one or more sub-quotas. These are sometimes referred to as parent and child quotas. 

Quota associations link 2 or more quota definitions. Quota definitions are the time periods during which the quota is available.

![image](https://user-images.githubusercontent.com/61055197/94258407-b479ad00-ff24-11ea-9b48-e47abe1aa68a.png)

## Where quota associations are used

Product areas where quota associations are used include:

* lamb, sheep and goat meat
* beef 
* orange juice 
* clothing

## How the data is structured

The following diagram shows the data model for quota associations.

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
A quota association links to a main definition (parent quota) and a sub-definition (child). These definitions define the quota order number. 

The association will last as long as the definitions. In most cases, the definitions of the main and sub-quota are the same length.


## How quota types are defined

Each quota association has a relation type and a co-efficient. 

### Relation types

There are 2 relation types:

1. Equivalent - equal to the main quota
2. Normal 

#### Equivalent (EQ)

EQ is used to relate quota order numbers where volume or weight is to be interpreted differently via a co-efficient.

For example, the sheep and goat meat WTO quota. Details of the trade in sheep and goat meat are set out in [the Customs (Tariff Quota) (EU Exit) Regulations](https://www.legislation.gov.uk/uksi/2020/1432) on GOV.UK.

Equivalence associations are used in this set of quotas because there are 3 types of products to be traded. Each of these is represented by multiple commodities whose imports are to be treated differently, depending on the product.

When determining quota allocations, 1kg of meat off the bone counts less than 1kg of meat on the bone.

The table on page 6 of the [reference document](https://www.gov.uk/government/publications/reference-documents-for-the-customs-tariff-quotas-eu-exit-regulations-2020) shows the effect and implementation of EQ quota associations.

The UK is allowed to import 228,254 tonnes of meat from New Zealand annually. The notes in the volume column are instrumental. 'Carcass weight' illustrates you need to do a calculation to determine what makes up a tonne.

In this case, bone-in carcases are counted as 1 tonne, boneless mutton/sheep counts as 1.81 tonnes and boneless lamb counts as 1.67 tonnes. These values are reflected in the co-efficients on the printed regulation and in the quota associations table in the database.

#### Normal (NM)

NM is used where weight or volume is the same across each related definition. A maximum weight/volume is applied to specific commodity codes in the sub-quota.

For example, a function known as ‘quota of quotas’ applies to Nicaragua and El Salvador. It applies a maximum import volume across multiple quotas.

There is a single quota (or quota of quotas) which a master volume is assigned to. 

This is a blanket quota showing a maximum threshold: there are no commodities applied to the master quota. Traders are not expected to reference the quota order number on their declarations.

The quota then has a NM type relationship with the 34 individual quotas that are afforded a threshold by the main quota. Quota volumes are applied to the individual quotas.

The main quota limits the volume of imports, and each sub-quota applies a maximum volume to each commodity.

### Co-efficients

Where a quota has been over–subscribed, the Rural Payments Agency applies a reduction co-efficient. This is the standard approach for dividing up the available quota.

The following rules apply:

* the value assigned to the co-efficient field is always 1.00 where the relation type is ‘NM’
* the values assigned to the co-efficient field are always something other than 1.00 where the relation type is ‘EQ’

## Business rules

Read the business rules for quota associations in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/quotas.html).
