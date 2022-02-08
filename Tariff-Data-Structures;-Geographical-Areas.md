# Geographical areas

## What geographical areas are
 
A geographical area is the area a [measure](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/measures.html#measures) applies to.
 
All measures must be assigned to a geographical area. 
 
A [quota](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/quotas.html#quotas) may be assigned to more than one geographical area. 
 
A geographical area can be:

* a single country
* a country group
* a region

## Defining country groups
 
A country group may refer to a globally understood trading entity, such as [CARIFORUM](https://www.trade-tariff.service.gov.uk/geographical_areas/1033) or [the Generalised Scheme of Preferences](https://www.gov.uk/government/publications/trading-with-developing-nations).
 
Sometimes a trade measure may apply to several countries which are not part of a trading entity. Instead of applying the measure to each individual country, it is easier to create a country group containing these countries. The measure can then be applied to the whole group.
 
### Grouping countries to apply specific elements of trade policy
 
Sometimes countries are grouped together to be able to apply specific elements of a trade policy. 
 
For example, the country group [Silk or cotton handloom products](https://www.trade-tariff.service.gov.uk/geographical_areas/2300) allows the execution of rules on hand loomed products.


## How geographical areas are identified

An identifier for a country group geographical_area_id is structured depending on the type of area.
 
The geographical area_code field dictates what type of geographical area is involved:

| Type          | Area code | 
|:-------------:|:---------:|
| Country       | 0         |
| Country group | 1         |
| Region        | 2         |

For all countries and regions, the code is a 2-digit upper-case alphabetical string. 

For regions (unincorporated states) the code is typically a 2-digit string beginning with X, followed by the first letter of the country. 

For country groups, the code is an alpha-numeric string of 4-digits. These 4-digit strings are almost always numeric. For example 1011 is for [all countries](https://www.trade-tariff.service.gov.uk/geographical_areas/1011). Some legacy groups do contain letters. For example F006 is for [countries subject to phytosanitary certificates](https://www.trade-tariff.service.gov.uk/geographical_areas/F006).

## Membership of geographical areas

Geographical areas that represent country groups (area code 1) are designed to include member countries. A geographical area group can only contain regions or countries (area codes 0 and 2), not other geographical area groups. A geographical area’s membership of a country group has a start date and where required an end date.

There are a few cases where membership of geographical areas change. For example, countries move in and out of Generalised System of Preferences (GSP) tiers from year to year as they progress or decline economically.

Steel safeguards are assigned to country groups created specifically for the purpose of applying punitive duties against large numbers of countries - these groups tend to change from year to year.

## Excluding countries from geographical areas
 
All measures are assigned to one geographical area.
 
If the geographical area is a country group, one or more members of the group can be excluded from the measure. This is done by including them in the measure_excluded_geographical_areas table.
 
The excluded country must be a member of that group.
 
Both the excluded_geographical_area and geographical_area_id fields refer to the excluded country, not the group.

## How quotas relate to geographical areas
 
All quotas must be represented both as measures and within the structures related to quotas.
 
With licensed quotas, these are only represented by quotas.

## Business rules

Read the business rules that apply to geographical areas in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/geographical_areas.html).