# Geographical areas

> All measures must be assigned to a geographical area - the area to which a measure applies - and a geographical area may contain single or multiple countries. 

### Introduction to geographical areas
* All measures must be assigned to a single geographical area entity.
* This entity, derived from the geographical_areas view may itself be:
  - a single country (like Namibia)
  - a group of countries (like Cariforum [a Caribbean trading bloc])
  - a region – which is a slight misnomer, meaning as it does a country that has yet to be 
 fully incorporated, like Kosovo, which remains partially recognised.
* A quota though may be assigned to multiple geographical area entities. While this is the case in the EU, the UK is trying to abandon this, for example there is a wine quota (09.1530) in use for the West Balkan countries1 that is going to be split into 6 individual quotas post-implementation period.
* A geographical area that is defined as being a country group will have one or more countries (or regions) designated as members of that country group.

**Identifying geographical areas**

* An identifier for a country group (geographical_area_id) is structured depending on the type of area in question.
* The geographical code field dictates what type of geographical area is involved:
   - 0 Country
   - 1 Country group
   - 2 Region
* For all countries and regions, the code is a 2-digit upper-case alphabetical string
   - For countries, this is based on the international standard (ISO_3166-1) (https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)
   - For regions, i.e. unincorporated states, the code is typically a 2-digit string beginning with X, followed by the first letter of the country. e.g. as an upshot of the splintering of the former Yugoslavia, Serbia and Kosovo were formed as ‘regions’, not countries: Serbia = XS, Kosovo = XK. Even though Serbia is now a fully recognised sovereign state, it remains a region (practical implications of flipping; Kosovo is still officially considered to be a part of Serbia by over half the world).
* For country groups, the code is an alpha-numeric string of 4-digits.
   - For country groups set up by the EU, these 4-digit strings are always numeric, e.g. 1001 = Erga Omnes (whole world)
   - For nationally setup groups (historically managed by HMRC), the groups are alpha-numeric, for example F006 (Phytosanitary certificates)


**About country groups**

The last example on the previous page (F006 Phytosanitary certificates) shows that the country groups do not have to align to an enshrined globally understood trading entity like EU (1011), CARIFORUM (1033) or GSP LDC (2005).

Because the meat and drink of Taric and TAP is to produce measures, which can be connected to just one single geographical area, it is often simpler just to create a group of countries and apply the measure to the group and not the individual countries.

This can often be at the expense of making total sense however. For example, to execute the regulations associated with handloomed products, a group has been set up to accommodate the countries to which a quota applies for such products – the name of the group is “Silk or cotton handloom products”.

![](https://user-images.githubusercontent.com/61055197/92506166-eee10b80-f1fc-11ea-9d9a-ef1157fad306.png)

### Geographical area membership
Geographical areas that represent country groups (area code 1) are designed to include member countries

A geographical area group can only contain regions or countries (area codes 0 and 2), not other geographical area groups – any attempt to assign a country group to another country group as a member must not be permitted and cause a business rule failure at HMRC. A geographical area’s membership of a country group is bookended by a start date and potentially and end date, where absolutely required.

While geographical areas are absolutely not a volatile area within the application, and the changes are few and far between, there are a number of use cases where membership does change, albeit infrequently. For example, countries move in and out of GSP tiers from year to year as their progress or decline economically.

Steel safeguards work on country groups created specifically for the purpose of applying punitive duties against large numbers of countries; these groups tend to change from year to year, as we learn more about the impact of the punitive duties on trade flows.

The UK may choose to create country groups to apply specific regulatory controls.

**Relationship of measures to geographical areas**

* All measures are assigned to precisely one geographical area.
* That area may be a country, region (non-incorporated country) or a group of countries.
* If the geographical area is a country group, then it is possible to exclude (one or more) members of that country group from the measure via inclusion in the measure_excluded_geographical_areas table.
* The excluded country must be a member of that group.
* Please note: both the excluded_geographical_area and geographical_area_id fields refer to the excluded country, not the group.

**Relationship of quotas to geographical areas**

* All quotas need to be represented both as measures and within the structures related to quotas.
* With licensed quotas, these are only represented by quotas.
* The relationship of geographical areas to quotas needs to be reflected in both the measures and quotas structures (except for licensed quotas).
* Therefore both the relationship of quotas to their origins and measures to the related geographical areas needs to be managed and synchronised in the data creation.

### Key user needs – geographical area

| As a … | I want to ... | So that … | Notes |
|-|-|-|-|
| Tariff Manager | create a new geographical area of type country or region | I can assign duties or regulatory measures specifically to that country or region | MUST HAVE This will be an extremely infrequent activity; very few new countries spring up. Fields required: -Start date -Geographical area ID -Description -Area code (0 or 2) |
| Tariff Manager | create a new geographical area of type ‘country group’ | I can implement measures or quotas against more than one country via the same action | MUST HAVE Expected to be required up to 10 times a year (max) Fields required: -Start date -Geographical area ID -Description -Area code (1) |
| Tariff Manager | update the description of a country group or country or region | the description best reflects the current status of that country | MUST HAVE Countries change name vey irregularly; in the outset, there are c. 40 changes required for countries whose descriptions are not ISO-compliant. After that, countries change name no more than c. one instance per year Fields required: -Start date -Description |
| Tariff Manager | add a member country or region to a country group from a given start date | the country group can best reflect the policy requirement | MUST HAVE |
| Tariff Manager | terminate a country or region’s membership of a country group | I won’t accidentally assign a retired/incorrect membership. | SHOULD HAVE This id a rare scenario to happen. Can also use end-dates to achieve the same outcome. |
| Tariff Manager | assign measure(s) to a geographical area of any of the given types | Only the correct county/region will be affected. | SHOULD HAVE This can be done through the measure creation initially. |
| Tariff Manager | exclude one or more countries from a measure, where that measure is assigned to a group of countries | Only the correct county will be affected. | MUST HAVE |
| Tariff Manager | assign quota order number(s) to a geographical area of any of the given types | Only the correct quota order number(s) will be affected. | SHOULD HAVE This can be done through the quota creation initially. |
| Tariff Manager | exclude one or more countries from a quota (order number), where that measure is assigned to a group of countries | Only the correct county will be affected. | SHOULD HAVE This can be done through the quota creation initially. |
| Tariff Manager | have a workflow process | All certificate changes can be validated and approved before being sent to CDS. | Must Have |
| Tariff Manager | have the system validate relevant business rules accordingly | It won’t cause errors when validated in CDS. | Should Have |
| Tariff Manager | have a search filter | I can find the geographical areas I need quickly. | Must Have |
### Key business processing rules – geographical areas

| # | Rule | Notes | MoSCoW |
|-|-|-|-|
| GA1 | The combination geographical area id + validity start date must be unique. | Required | Must Have - While it is theoretically possible for there to be two areas with the same ID, and different start dates it has never happened. This rule should nonetheless be checked on the creation and update of a country group |
| GA2 | The start date must be less than or equal to the end date. | Required | Must Have |
| GA3 | At least one description record is mandatory. The start date of the first description period must be equal to the start date of the geographical area. Two descriptions may not have the same start date. The start date of the description must be less than or equal to the end date of the geographical area. | Required | Must Have - As a ‘type 2’ data object where the description can change over time (e.g. Western Samoa), the geographical_area object cannot exist without at least 1 description record & equivalent period record that starts on the same day as the geographical area record. |
| GA4 | The referenced parent geographical area group must be an existing geographical area with area code = 1 (geographical area group). | Not required | Won’t Have - The simplest and best way to deal with any business rules regarding parent geographical areas is to not set them up: TAP should set this field to null for all new geographical areas – the field is redundant, but still has business rules associated with it – to manage memberships, use the geographical_area_memberships many to many table. |
| GA5 | If a geographical area has a parent geographical area group then the validity period of the parent geographical area group must span the validity period of the geographical area. | Not required | Won’t Have - As above |
| Relationship with measures |  |  |  |
| GA6 | Loops in the parent relation between geographical areas and parent geographical area groups are not allowed. If a geographical area A is a parent geographical area group of B then B cannot be a parent geographical area group of A (loops can also exist on more than two levels, e.g. level 3; If A is a parent of B and B is a parent of C then C cannot be a parent of A). | Not required | Won’t Have - As above |
| GA7 | The validity period of geographical area must not overlap any other geographical area with the same geographical area id. | Required This should be handled at the same time as GA1 (above) | Won’t Have |
| GA10 | When a geographical area is referenced in a measure then the validity period of the geographical area must span the validity period of the measure. | Required | Must Have - Unless explicitly required, a geographical area should be left open-ended to avoid this error – there is rarely a need to terminate a country group, especially as there is no public-facing aspect to this: however, in certain cases, e.g. a regularly refreshed pseudo-group (like used for steel safeguards) or countries whose borders have shifted as a result of wars (Serbia and Montenegro), this is still required. It is vital however that end dates are applied sparingly. |
| GA11 | If a geographical area is referenced as an excluded geographical area in a measure then the membership period of the (excluded) geographical area must span the validity period of the measure. | Required | Must Have - As above – this is typically avoided by NOT end-dating geographical areas |
| Relation with geographical area membership |  |  |  |
| GA12 | The referenced geographical area id (member) must exist. | Required | Must Have |
| GA13 | The referenced geographical area id (member) can only be linked to a country or region (area code = 0 or 2). | Required | Must Have |
| GA14 | The referenced geographical area group id must exist. | Required | Must Have |
| GA15 | The membership start date must be less than or equal to the membership end date. | Required | Must Have |
| GA16 | The validity period of the geographical area group must span all membership periods of its members. | Required | Must Have |
| GA17 | The membership period of a geographical area (member) must be within (inclusive) the validity period of the geographical area group (geographical area’s start and end date). | Required | Must Have |
| GA18 | When a geographical area is more than once member of the same group then there may be no overlap in their membership periods. | Required | Must Have |
| GA19 | If the associated geographical area group has a parent geographical area group then all the members of the geographical area group must also be members of the parent geographical area group. | Required | Must Have - But avoid creating parent groups, or terminating existing parent groups |
| GA20 | If the associated geographical area group has a parent geographical area group then the membership period of each member of the parent group must span the membership period of the same geographical area in the geographical area group. | Required | Must Have But avoid creating parent groups, or terminating existing parent groups |
| Delete a geographical area |  |  |  |
| GA21 | If a geographical area is referenced in a measure then it may not be deleted1. | Required | Must Have - Though we should never be deleting geographical areas. |
| GA22 | A geographical area cannot be deleted if it is referenced as a parent geographical area group. | Required | Must Have |
|  Delete a geographical area membership |  |  |  |
| GA23 | If a geographical area is referenced as an excluded geographical area in a measure, the membership association with the measure geographical area group cannot be deleted. | Required | Must Have |
