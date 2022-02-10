# Quota suspensions

> Quota suspensions invalidate quotas.
 
If quotas are suspended they are not available to traders. They do not appear in the Trade Tariff Service.
 
Suspensions are only applicable to first come, first serve quotas. Learn [more about quotas](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/quotas.html#quotas). 

## Why suspensions are used
 
Quota suspensions are used for a variety of reasons. One reason is if the admin costs of running a quota mean there's no benefit in doing so while the [MFN rate](https://uktrade.github.io/tariff-data-manual/documentation/tariff-policy/most-favoured-nation-duties.html#most-favoured-nation-duties) is equal to or less than the in-quota rate.
 
For example, quota 09.0792 runs annually from 1 January to 31 December on commodity code 0303510000.
 
The MFN rate is 15% all year round, except for the period between 15 February and 15 June, where it's 0% (tariff free). 
 
The quota is suspended for the period where the MFN is zero.  This is because a trader will not gain anything by applying to use a quota during this period.

## How the data is structured

![image](https://user-images.githubusercontent.com/61055197/94136612-17a00c80-fe5d-11ea-8089-bdc32b48108b.png)

### Quota suspension data object in detail

There are only 3 fields you must define in the database.

```dbml
Table "Quota suspension" {
    quota_suspension_period_sid int [pk, unique]
    quota_definition_sid int [fk, note: "The quota definition to be suspended"]
    suspension_start_date date [note: "The start date of the suspension period – i.e. midnight at the start of the chosen day"]
    suspension_end_date date [note: "The end date of the suspension blocking period – i.e. midnight at the end of the chosen day"]
    descriptionv varchar(500) [null, note: "Helps to define the suspension and the reasons for it"]
}
```

## Where quota suspensions are used in the Tariff

A quota order number is made up of many definition periods.
 
Definition periods may be of any length. Usually, they last no longer than a year. The most typical lengths are annual and quarterly. 
 
A quota suspension is defined against a quota definition period. 
 
The suspension period must fit within the definition period. It must not straddle the boundary of the definition. If you need to straddle a boundary, you must create 2 suspensions.

![image](https://user-images.githubusercontent.com/61055197/94136831-6a79c400-fe5d-11ea-90c2-ebcf8a9a45d9.png)

## Business rules 

Read the business rules for quota suspensions in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/quotas.html).