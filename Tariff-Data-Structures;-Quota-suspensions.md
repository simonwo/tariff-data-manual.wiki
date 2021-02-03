# Quota suspensions

> Quota suspensions invalidate a quota; during the suspension period the suspended First Come First Serve (FCFS) quotas are unavailable to traders.

**Background to Quotas**

* A quota provides an opportunity for an importer to import goods at a rate that is lower than the prevailing MFN (or preferential rate) until the specified volume of goods has run out (or exhausted).
* Once the volume has exhausted, the quota is no longer available and the out-of-quota-rate is then payable.
* A quota can be managed via two regimes, as follows: First Come First Served (FCFS) and Licensed.

![image](https://user-images.githubusercontent.com/61055197/94132397-28e61a80-fe57-11ea-9f14-9ab5fd34d051.png)

> Quota suspensions are applicable only to First Come First Serve quotas

**What are quota suspensions?**

* Quota suspensions are functions that are enabled in legal text to allow for First Come First Serve quotas to be made effectively unavailable to traders for a given period of time, for a number of reasons – these reasons are typically written into the initial legal text, such that there is no requirement to legislate to bring in the suspension.
* Some typical reasons are as follows:
  * The administrative costs of running the quota mean that there is no value in doing so while the MFN rate is equal to or lower than the in-quota rate – for example, the image to the below is a fragment of EU regulation “2016/1219, amending Council Regulation (EC) No 499/96 as regards Union tariff quotas for certain fish and fishery products originating in Iceland” – the footnote explains why the quota is suspended from 15 Feb to 15 June.
  * e.g. for fishing quotas, a quota is applicable only while overall catch volumes do not exceed a given amount.

![image](https://user-images.githubusercontent.com/61055197/94133161-35b73e00-fe58-11ea-8e5f-5c80d579475a.png)

**Logical model of a quota suspension**

![image](https://user-images.githubusercontent.com/61055197/94136249-90529900-fe5c-11ea-9565-43f42f1f9f9c.png)

* Using the herrings example from the previous page, quota 09.0792 runs annually from January 1st to December 31st and is applied to commodity code 0303510000.
* The MFN is 15.00% all year round, except for the period between Feb 15th and June 15th, where it is 0.00% (tariff free)
* The EU has chosen to suspend the quota for the period where the MFN is zero, as there is no value in running a quota when there is no material gain to be made for the trader in applying for quota usage during that period.

**When is a quota not a quota?**

A quota suspension can be thought of as an antidote to a quota; a nullification of its effects; during the period of the suspension, it is as if the quota is not there; a trader cannot request an allocation against that quota and it is invisible on the Trade Tariff Service, as follows:

For 1st July 2019, after the suspension, the quota is visible [https://www.trade-tariff.service.gov.uk/commodities/0303510010?currency=EUR&day=1&month=7&year=2019#import](https://www.trade-tariff.service.gov.uk/commodities/0303510010?currency=EUR&day=1&month=7&year=2019#import)

![image](https://user-images.githubusercontent.com/61055197/94136322-aceed100-fe5c-11ea-923a-67bb22db98da.png)

For 1st March, during the suspension, the quota is hidden[https://www.trade-tariff.service.gov.uk/commodities/0303510010?currency=EUR&day=1&month=7&year=2019#import](https://www.trade-tariff.service.gov.uk/commodities/0303510010?currency=EUR&day=1&month=7&year=2019#import)

It is important to note however that there a many ways to skin a cat: in this example, the EU has also made the quota measures last from 16th June to 14th Feb and not all year long.

**Simplified quotas data model (as applies to suspension periods)**

![image](https://user-images.githubusercontent.com/61055197/94136612-17a00c80-fe5d-11ea-8089-bdc32b48108b.png)

**A quota order number is made up of many quota definition periods**

When setting up quotas, it’s important to understand that a single quota order number record is made up of many definition periods: these periods may be of any length (no longer than a year, with the most typical lengths being annual and quarterly, as well as a number of custom periods, especially re: agricultural goods & seasonal marketing periods).

![image](https://user-images.githubusercontent.com/61055197/94136529-f9d2a780-fe5c-11ea-8260-8f3c10b010bc.png)

**Quota suspension data object in detail**

The quota suspension object is not one of the more complex objects in the database: there are few fields, in fact there are only three that you need to actively define.

![image](https://user-images.githubusercontent.com/61055197/94136623-1cfd5700-fe5d-11ea-9315-1d1f408a6ba2.png)

|    <br>Field                          |    <br>Description                                                                                                                                                                                                                                                      |
|---------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|    <br>quota_suspension_period_sid    |    <br>Unique   identifier, automatically generated by the application when a new suspension   period is created – you do no create this yourself                                                                                                                       |
|    <br>quota_definition_sid           |    <br>The   quota definition to which the suspension is to be attached – you do not need   to enter the ID of the definition: you select it from a list (as will be   demonstrated)                                                                                    |
|    <br>suspension_start_date          |    <br>The   start date of the suspension blocking period – i.e. 00:00 at the start of the   chosen day                                                                                                                                                                 |
|    <br>suspension_end_date            |    <br>The   end date of the suspension blocking period – i.e. 00:00 at the end of the   chosen day                                                                                                                                                                     |
|    <br>description                    |    <br>An   optional field, up to 500 characters in length, that helps to define the   suspension and the reasons for it: the EU has been deeply unhelpful /   non-descriptive in its suspension descriptions and we may choose to be more   expressive post-EU Exit    |

![image](https://user-images.githubusercontent.com/61055197/94136641-238bce80-fe5d-11ea-8f68-25a487b7e7a1.png)

**A suspension period must fit within a definition period**

The critical point is that a quota suspension is defined against a quota definition period: the suspension period MUST NOT straddle the boundary of the definition – in the rare occasion you need to straddle a boundary, create 2 suspension

![image](https://user-images.githubusercontent.com/61055197/94136831-6a79c400-fe5d-11ea-90c2-ebcf8a9a45d9.png)

**Dates on TAP**

* A reminder from the main training manual that there is a peculiarity that should be surfaced with regard to dates on TAP.
* Most objects on the database are bookended by start dates and end dates.
* For measures, quota definitions, geographical areas and most other data objects, these dates are referred to in the database as “validity start and end dates”.
* Quota suspensions periods and blocking periods are also bookended, but they break the otherwise universal rule in terms of naming fields, choosing instead:
   * suspension_start_date and suspension_end_date
   * blocking_start_date and blocking_end_date
* For all of these date ranges, the same rules apply, namely:
   * we work on dates and not times: a single day is the smallest unit of time
   * for start dates, the actual ‘start’ is defined as being 00:00 at the start of the day
   * for end dates, the actual ‘end’ is defined as being 00:00 at the end of the day
   * therefore, if the start and end dates of a given object are identical, this equates to a whole 24 hours and not to 0 hours
   * THIS CANNOT BE STRESSED ENOUGH, and is critical to the use of suspension periods.

### Managing suspension periods on TAP
[Not yet sure if this will go in a different section so I have omitted this from this page for now - This section is covered in pages 13-19 in the powerpoint]

### Key user needs 

|    <br>As a …               |    <br>I want to...                                                      |    <br>So that …                                                                                  |    <br>MoSCoW         |
|-----------------------------|--------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|-----------------------|
|    <br>UK Tariff Manager    |    <br>view a list of all active quota   suspension periods              |    <br>I can select and decide the next   appropriate actions to be performed.                    |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>create a new quota suspension period                              |    <br>I can present it on the system for   future suspension purposes.                           |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>select a quota definition period                                  |    <br>I can assign it to the correct   suspension period.                                        |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>view & select active quota   definition period                    |    <br>the system won’t fail business rules.                                                      |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>view & edit quota definition period   that has not ended          |    <br>the system won’t fail business rules.                                                      |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>edit a quota suspension period that has   not finished            |    <br>I can reassign the suspension period   accurately.                                         |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>delete a quota suspension period that   has not started           |    <br>the system will not suspend a quota   incorrectly.                                         |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>have a workflow process                                           |    <br>All quota suspension changes can be   validated and approved before being sent to CDS.     |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>have the system validate relevant   business rules accordingly    |    <br>It won’t cause errors when validated in   CDS.                                             |    <br>Should Have    |

### Key business rules 

|    <br>#                            |    <br>Rule                                                                                                |    <br>Notes           |    <br>MoSCoW                                                                                                              |
|-------------------------------------|------------------------------------------------------------------------------------------------------------|------------------------|----------------------------------------------------------------------------------------------------------------------------|
|    <br> Quota Suspension Period     |                                                                                                            |                        |    <br>                                                                                                                    |
|    <br>QSP1                         |    <br>The quota definition SID must   exist.                                                              |    <br>Required        |    <br>Must Have                                                                                                           |
|    <br>QSP2                         |    <br>The validity period of the quota   must span the quota suspension period.                           |    <br>Required        |    <br>Must   Have<br>     -    User will need an active quota in order for suspension period   to be assigned to   it.    |
|    <br> Quota unsuspension event    |                                                                                                            |                        |    <br>                                                                                                                    |
|    <br>QUSE1                        |    <br>The quota definition SID must   exist.                                                              |    <br>Required        |    <br>Must   Have                                                                                                         |
|    <br>QUSE2                        |    <br>There may be only one   unsuspension event with the same occurrence timestamp for a given quota.    |    <br>Not Required    |    <br>Won’t Have<br>     - User can put an end date to the   suspension period which will create the same behaviour.      |