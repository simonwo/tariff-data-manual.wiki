# Quotas

> Tariff quotas help regulate the volume of trade between countries. They allow a certain amount of specific goods to be imported at a lower rate of duty. 

## How tariff quotas operate
 
Most tariff quotas operate on a first come, first serve basis. This involves making a limited amount available to traders. Whoever claims against that amount first pays the reduced rate. Once that amount is used up, traders must pay the full (or less preferential) duty rate.
 
Other tariff quotas are licence based. Access to them depends on getting an import licence before importing the goods.
 
When a quota is almost used up it becomes 'critical'. If a quota's status is critical, security must be provided as there is no guarantee a claim will be allowed.
 
Read more [about tariff quotas](https://www.gov.uk/guidance/claiming-tariff-quotas-to-reduce-import-duties) on GOV.UK.

## Types of quota
 
Quotas may be preferential or non-preferential.
 
Preferential quotas are usually made available through [free trade agreements](https://uktrade.github.io/tariff-data-manual/documentation/tariff-policy/free-trade-agreements.html#free-trade-agreements-2). The 2 parties agree on the quotas as part of the negotiations between them. The agreement provides both parties with mutual benefits.
 
In the Tariff, preferential quotas are always assigned to a specific country or to a small group of countries.
 
Non-preferential quotas are aimed at maintaining the balance of trade flows on critical goods. They do this by opening up a specific volume of market access to all overseas nations. 
 
In the Tariff, non-preferential quotas are usually assigned to Erga Omnes or 'all countries (1011)'. 
 
There are very few non-preferential quotas that are available to only one country. 
 
### WTO quotas
 
The UK declares a tariff 'schedule of concessions' to the WTO.  
 
This lists the concessions the UK will give to overseas nations to allow them greater access to UK markets than they would get by adopting the most favoured nation rate alone.
 
In the Tariff, WTO quotas are usually assigned to Erga Omnes or 'all countries (1011)'. 
 
### Autonomous quotas 
 
Autonomous tariff quotas (ATQs) allow limited quantities of a product to be imported at a reduced rate for a specified period.
 
ATQs are shown in the Tariff as 'non-preferential quotas'. 
 
Read [about autonomous quotas (ATQs)](https://www.gov.uk/guidance/duty-suspensions-and-tariff-quotas) on GOV.UK.
 
### Origin quotas
 
About 25% of quotas are origin quotas.
 
Origin quotas allow specific quantities of some goods to get preferential tariff treatment. 
 
The goods must meet certain conditions. For example, a trader must prove the origin of the goods. Read [about rules of origin](https://www.gov.uk/guidance/check-your-goods-meet-the-rules-of-origin) on GOV.UK.
 
### Safeguard quotas
 
Safeguard quotas aim to prevent dumping of products by placing a cap on the volume that can be imported.
 
Read [about safeguard quotas](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-idioms/steel-safeguard.html#steel-safeguard).

### An example: importing lamb

The following example shows a quota associated with the import of lamb on commodity code 0204100010. 

Third country duty (available to all countries) was 12% + £143.00 GBP per 100kg.

<img width="1142" alt="Third country duty for carcases and half carcasses of domestic lamb, fresh or chilled" src="https://user-images.githubusercontent.com/82160410/143476323-b280eaba-1f41-448b-9f91-6abe86f35a23.png">

There was a non-preferential tariff quota (order number 052016) applied to the commodity code. This allowed a certain volume of goods into the UK at 0.00%. The quota ran from 1 January 2021 to 31 December 2021.

<img width="1128" alt="Non preferential tariff quota for carcases and half carcasses of domestic lamb, fresh or chilled" src="https://user-images.githubusercontent.com/82160410/143476669-65098741-cb0b-4a32-83eb-5de631ed1641.png">


The following image shows the opening balance was 22000.0kg and the current balance was 1727.2kg.

<img width="924" alt="Screen Shot 2021-11-25 at 4 39 11 PM" src="https://user-images.githubusercontent.com/82160410/143480188-bd0714bf-08d4-4ed4-80ae-da6481d80b8b.png">

## Defining and grouping quotas

The following diagram shows the relationships between the different types of quotas.

![image](https://user-images.githubusercontent.com/61055197/93910896-a3992380-fcf9-11ea-936c-f6e5c1ea09dc.png)

## How quotas are managed
 
First come, first serve and licensed quotas are managed differently. 

First come, first serve quotas pass through the HMRC systems CHIEF and CDS.

Licensed quotas do not pass through HMRC systems. They are handled by [the Rural Payments Agency](https://www.gov.uk/government/organisations/rural-payments-agency).
 
## How long quotas last for 
 
There are no limits on how long quotas can last for. 
 
In the Tariff, you will find the following types of quota: 

* annual full year quota from 1 January to 31 December and repeating every year
* annual full year quota from another start date, such as 1 July to 30 June, and repeating every year
* part year quota from any date to any other date, such as 14 February to 31 May, and repeating between the same dates every year
* quarterly quota starting on 1 January and repeating in that pattern every year
* quarterly quota starting from another date, lasting 12 months and repeating in that pattern every year
* part year quota split into monthly sections and repeating every year

## How tariff quotas are introduced
 
Usually tariff quotas are brought in over time by a process called 'staging'.
 
Read more [about staging](https://uktrade.github.io/tariff-data-manual/documentation/tariff-policy/free-trade-agreements.html#introducing-the-benefits-of-a-trade-agreement-over-time-staging).
 
## Introductory periods
 
Sometimes quotas are set up with an introductory period. For example, the UK may sign a new trade agreement with another country which contains a quota period. 
 
If the start of the quota period and the implementation of the trade agreement are not the same, an introductory period would be needed.
 
During the introductory period, only a proportion of the total quota balance is available to traders.

## How the data is structured

There are more data objects for first come, first serve quotas than for licensed quotas.

Licensed quotas essentially use just measures not any of the other quota related tables. That is because all the other tables are set up uniquely to manage the set up and decrementing of quota balances.

![image](https://user-images.githubusercontent.com/61055197/94019977-4610df80-fdaa-11ea-982f-dcd1bb0cb840.png)


### The quota order number table

The quota order number table’s quota order number ID is linked to the measures table via the measures table’s order number field (one of many examples where common field names do not match in TARIC).

|    <br>Field                     |    <br>Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|    <br>quota_order_number_sid    |    <br>•A unique sequential numeric   (internal) identifier for the quota.<br>   <br>•There may be more than one   instance of a quota order number ID in the quota order number table, with   different IDs                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|    <br>quota_order_number_id     |    <br>•6-digit numerical field, e.g.   ‘091234’. In all current cases, the quota order number begins with the 2   digits ‘05’.<br>   <br>•If the third digit is ‘4’, then the quota must be a licensed quota.<br>      <br>•Quota order numbers are not a   unique key: it it possible, and is frequently the case that an order number   is set up for a given period of time, then terminated, and restarted again at   a later date, either to reuse the order number for other purposes or because   the policy returns after an intermission.<br>   <br>•Additionally, quota order numbers   are terminated then restarted when the origins or origin exclusions change<br>   <br>•When a quota order number is used   on multiple occasions, a new record with a unique quota_order_number_sid   is created.    |
|    <br>Validity   start date     |    <br>The   date on which a quota is first set up for use. A quota will then have   multiple periods either in-year or across multiple years, potentially with   introductory custom periods before the regular cadence commences                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|    <br>Validity   end date       |    <br>The   date on which the quota order number record terminates – this should, in   nearly every circumstance, be left blank – see pages on origins and origin   exclusions below for the exceptions                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |


### The quota definition table

The quota definition table is the table which defines the cadence of the quota and the volume of the goods that can be imported at reduced rates during each period.

|    <br>Field                     |    <br>Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|    <br>quota_definition_sid      |    <br>•A unique sequential numeric   (internal) identifier for the quota definition.<br>   <br>•There may be more than one   instance of a quota order number ID in the quota order number table, with   different IDs                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|    <br>quota_order_number_id     |    <br>•Foreign key linking to the quota   order numbers table                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|    <br>validity_start_date       |    <br>•The start date of the definition   period – this, along with the end date (below) is the critical date in   defining the active period of the quota definitions, against which the trader   can draw down.<br>   <br>•The quota definition periods   should run alongside the equivalent measures, however:<br>   <br>•The measures and definition   periods are obviously separate tables and provision must be made by the   application programmer to ensure that the measures and the quota definition   periods run concurrently to the same start dates and end dates<br>   <br>•The quota will not operate   without the measure or the definition period                                                                                                   |
|    <br>validity_end_date         |    <br>•End date of the period – see   above                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|    <br>quota_order_number_sid    |    <br>•Foreign key to the SID of the   quota order number                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|    <br>volume                    |    <br>•The current volume of the quota   definition – when DIT first set the volume, it should be set to the initial   volume.<br>   |
|    <br>initial_volume            |    <br>•The initial volume of the quota –   this remains constant in the border systems post-initiation of the definition   period.<br>   <br>•We set the volume and initial   volume to the same figure<br>   <br>•Only the volume decrements in   border systems<br>   <br>•Volume is dependent of the units   (see next slide)                                                                                                                                                                                                                                                                                                                                                                                                                                              |
|    <br>measurement_unit_code                       |    <br>•The primary unit in which the   quota volume is measured<br>   <br>•Usually this will be kilogrammes,   sometimes it is litres, of number of items<br>   <br>   <br>•In terms of operationalising a   quota, it is preferable to use a smaller unit rather than a large one – i.e. a unit of KGM rather than TNE   (tonne), as this allows traders to bring in smaller amounts and account for   them accurately.<br>   <br>•The legislation will often refer   to tonnes    |
|    <br>measurement_unit_<br>     qualifier_code    |    <br>•If the measurement unit needs   further definition, then the measurement unit qualifier code can be used to   provide that additional definition: it is used sparingly. See the document on   measure components for more info, as the concept for quota definitions is the   same.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|    <br>maximum_precision                           |    <br>•This is always set to 3 for current quotas. It determines the number of decimal places that a trader can enter into   their declaration form requesting an allocation (allows for grams of goods to   be imported against a quota measured in kilos)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|    <br>critical_state                              |    <br>•The critical state determines if   a trader needs to pay securities (essentially a deposit) when utilising the   quota.<br>   <br>•There are two states: Yes or No.   If the state is set to Yes, then securities are required; if set to No, then   securities are not required.<br>                                                                                                                                                                                                                                        |
|    <br>critical_threshold                          |    <br>•The criticality threshold   determines the point at which a quota definition / account slips into being   critical. Almost without exception on the entire tariff an without exception   in the last 5 years, the criticality threshold is set to 90.<br>   <br>•This means that once 90% of the   quota volume has been used up, the quota will be automatically changed to   ‘Critical’<br>   <br>•See below for more information on   quota definition states and criticality threshold.                                                                                                                                                                                                                                                                                                                      |
|    <br>monetary_unit_code    |    <br>•In the tariff, there are a few   quotas that are measured according to the total value   of the goods coming into the bloc rather than weight / volume etc.<br>  •The   first of these are silk or fine materials: presumably they are so gossamer   thin that weight is irrelevant and only monetary value is of interest<br>   •It   is an oddity of Taric that, even though there are values in the measurement   unit table that look like they could be used for this purpose, they are not   used in this way (EURO - Euro – for statistic purposes is a valid measurement   unit)<br>   |
|    <br>description           |    <br>•This field has little overt value   and no way of exposing it to the trading public, however it is of value to   populate the field to provide an ‘at a glance’ view of the nature of the   definition.<br>   <br>•It is a weakness of the Taric   data structure that there is no way of defining a ‘description’ of the quota   as a whole.<br>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

The definition table does not contain any information about:

* the commodity codes that are impacted
* the geographical areas from which goods can be imported
* the in quota duties that apply

There are a lot of tables that impact quotas, but the 4 in the figure below do the bulk of the work – the division of labour is noted.

![image](https://user-images.githubusercontent.com/61055197/94042165-20440480-fdc3-11ea-9fa4-1ca0392c15b9.png)

This graphic shows the relationship between quota order numbers and quota definitions (quotas are invented).

Imagine that a brand new regime starts on 1 January. It is a new policy with nothing preceding it.

We want all quotas to start as soon as possible (unless set to specific seasonal periods).

![image](https://user-images.githubusercontent.com/61055197/94042307-4c5f8580-fdc3-11ea-8c27-fe9550714d24.png)


## Assigning quotas to geographical areas

A quota can be assigned either to an individual country or to a group of countries. 

It is also common to exclude countries from a country group.

Read more [about geographical areas](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/geographical-areas.html#geographical-areas).

### Managing geography

A first come, first serve quota only works when the full set of quota tables and measure tables are all set up and synchronised. It is important to understand a few points around the geography of these 2 entities in order to create the right data. 
 
Geography has to be set correctly against both the measure and the quota order number. 

While the measures table has a 1-2-1 relationship with geographical areas, the quota order number table can relate to multiple origins via the many-to-many linking table ‘quota order number origins’.

![image](https://user-images.githubusercontent.com/61055197/94044265-d3156200-fdc5-11ea-9918-cf3f3e81f83f.png)

### Quota order number origins and exclusions table

Any entries made in these two quota origin-related tables must also be matched by entries in the measures and measure_excluded_geographical_areas tables.


|    <br>Field                            |    <br>Notes                                                                                                                                                            |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|    <br>quota_order_number_origin_sid    |    <br>•A unique sequential numeric   (internal) identifier for the quota origin.<br>   <br>•There may be more than one origin   assigned to a quota order number ID    |
|    <br>quota_order_number_sid           |    <br>•Foreign key to the SID of the   order number to which the origin links                                                                                          |
|    <br>geographical_area_id             |    <br>•ID (e.g. NO for Norway) to which   the origin applies                                                                                                           |
|    <br>validity_start_date              |    <br>•Date from which the origin   applies to the quota order number                                                                                                  |
|    <br>validity_end_date                |    <br>•Date to which the origin applies   to the quota order number                                                                                                    |
|    <br>geographical_area_sid            |    <br>•Foreign key to the SID of the   geographical area to which the origin links                                                                                     |


|    <br>Field                             |    <br>Notes                                                                               |
|------------------------------------------|--------------------------------------------------------------------------------------------|
|    <br>quota_order_number_origin_sid     |    <br>•Foreign key to the SID of the   origin from which the country is to be excluded    |
|    <br>excluded_geographical_area_sid    |    <br>•Foreign key to the SID of the   excluded geographical area                         |


### Strategies for managing origins and exclusions

Quota order number origins have start dates and end dates.

Quota order number origins do not have start dates and end dates.

If you want to alter the quota order number origin exclusions for a quota, and you do not want it to happen immediately, you cannot just add the exclusion to the origin: it will take effect immediately, which is almost certainly not the requirement. In this case, there are 2 options:

* either end the origin and start another origin
* or end the quota order number and start another quota order number with a new origin

### Quota exception periods and events

Eight additional tables are linked to the definition tables (see the figure below). The two period tables (highlighted in red in the figure) are useful – these are discussed in the relevant documents (blocking and suspending quotas).

![image](https://user-images.githubusercontent.com/61055197/94045308-3358d380-fdc7-11ea-9430-87a185c8d29f.png)

## Business rules

Read the business rules for quotas in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/quotas.html).