# Geographical areas

> All measures must be assigned to a geographical area (the area to which a measure applies) and a geographical area may contain a single or multiple countries.

## Introduction to geographical areas

All measures must be assigned to a single geographical area entity. This entity, derived from the `geographical_areas` view may itself be:

* a single country (like Namibia)
* a group of countries (like [Cariforum](https://www.trade-tariff.service.gov.uk/geographical_areas/1033), a Caribbean trading bloc)
* a region – a country that has yet to be fully incorporated, like Kosovo, which remains partially recognised.
 
A quota may be assigned to multiple geographical area entities. A geographical area that is defined as being a country group will have one or more countries (or regions) designated as members of that country group.

## Identifying geographical areas

An identifier for a country group `geographical_area_id` is structured depending on the type of area.
 
The geographical `area_code` field dictates what type of geographical area is involved:

| Type          | Area code | 
|:-------------:|:---------:|
| Country       | 0         |
| Country group | 1         |
| Region        | 2         |

For all countries and regions, the code is a 2-digit upper-case alphabetical string. For countries, this is based on the [international standard ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)

For regions (unincorporated states) the code is typically a 2-digit string beginning with `X`, followed by the first letter of the country. 

For country groups, the code is an alpha-numeric string of 4-digits. These 4-digit strings are almost always numeric. For example `1011` is for [all countries](https://www.trade-tariff.service.gov.uk/geographical_areas/1011). Some legacy groups do contain letters; for example `F006` is for [countries subject to phytosanitary certificates](https://www.trade-tariff.service.gov.uk/geographical_areas/F006).

## Country groups

The previous example (F006 Phytosanitary certificates) shows that the country groups do not have to align to a globally understood trading entity like EU (1011), CARIFORUM (1033) or GSP LDC (2005).

It is sometimes simpler to create a group of countries and apply a trade measure to that group and not the individual countries. Some geographical areas are created to implement specific elements of trade policy. For example, to execute the regulations associated with handloomed products, a group called ["Silk or cotton handloom products"](https://www.trade-tariff.service.gov.uk/geographical_areas/2300) has been set up to accommodate the countries to which a quota applies for such products.

## Geographical area membership

Geographical areas that represent country groups (area code `1`) are designed to include member countries. A geographical area group can only contain regions or countries (area codes `0` and `2`), not other geographical area groups. A geographical area’s membership of a country group has a start date and where required an end date.

There are a few cases where membership of geographical areas change. For example, countries move in and out of Generalised System of Preferences (GSP) tiers from year to year as they progress or decline economically.

Steel safeguards are assigned to country groups created specifically for the purpose of applying punitive duties against large numbers of countries - these groups tend to change from year to year.

## Exclusions

* All measures are assigned to precisely one geographical area.
* If the geographical area is a country group, then it is possible to exclude one or more members of that country group from the measure via inclusion in the `measure_excluded_geographical_areas` table.
* The excluded country must be a member of that group.
* Note: both the `excluded_geographical_area` and `geographical_area_id` fields refer to the excluded country, not the group.

## Relationship of quotas to geographical areas

* All quotas need to be represented both as measures and within the structures related to quotas.
* With licensed quotas, these are only represented by quotas.
* The relationship of geographical areas to quotas needs to be reflected in both the measures and quotas structures (except for licensed quotas).
* Therefore both the relationship of quotas to their origins and measures to the related geographical areas needs to be managed and synchronised in the data creation.

### Key business rules

Business rules that apply to geographical areas can be found in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/geographical_areas.html).