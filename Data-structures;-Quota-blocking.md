# Quota blocking

> Quota blocks stop quota allocations being taken for a limited time. 
 
Quota blocks are put in place to allow HMRC to assess the demand for a quota and make decisions about how to allocate it. 
 
Claims can still be made against a quota during a quota block, but the allocation decision will be delayed. This is unlike [quota suspensions](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/quota-suspensions.html#quota-suspensions), which are not available to traders to claim against. 
 
Quota blocks are only applicable to first come, first serve quotas. Learn more [about quotas](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/quotas.html#quotas).

## How long quota blocks last
 
Usually a quota block lasts for 2 or 3 weeks.
 
For example, a quota starts on 1 January and runs until 31 December.  The decision is taken to place a block on the quota for the first 15 days. This allows HMRC to make an assessment on potential usage by taking allocation requests but not actually allocating the balance. This gives smaller traders and new entrants an opportunity to take advantage of the reduced rate.

## Why quotas are blocked

The following table shows the reasons for quota blocks.


|    <br>ID    |    <br>Reason                                                                                                                         |    <br>Count    |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------|-----------------|
|    <br>1     |    <br>Block   the allocations for a quota due to a late publication.                                                                 |    <br>1637     |
|    <br>2     |    <br>Block   the allocations for a quota after its reopening due to a volume increase.                                              |    <br>82       |
|    <br>3     |    <br>Block   the allocations for a quota after its reopening due to the reception of quota   return requests.                       |    <br>1665     |
|    <br>4     |    <br>Block   the allocations for a quota due to the modification of the validity period   after receiving quota return requests.    |    <br>7        |
|    <br>5     |    <br>Block   the allocations for a quota on request of a MSA.                                                                       |    <br>3        |
|    <br>6     |    <br>Block   the allocations for a quota due to an end-user decision.                                                               |    <br>69       |
|    <br>7     |    <br>Block   the allocations for a quota due to an exceptional condition.                                                           |    <br>178      |
|    <br>8     |    <br>Block   the allocations for a quota after its reopening due to a balance transfer.                                             |    <br>8        |


## How the data is structured

![image](https://user-images.githubusercontent.com/61055197/94176946-bb56e000-fe90-11ea-93c9-0d1911caa7b7.png)

### Quota blocking data object in detail 

There are only 3 fields you must define in the database.


![image](https://user-images.githubusercontent.com/61055197/94177037-df1a2600-fe90-11ea-9bb5-a972e1814a40.png)

|    <br>Field                        |    <br>Description                                                                                                                                                                      |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|    <br>quota_blocking_period_sid    |    <br>Unique   identifier, automatically generated                                    |
|    <br>quota_definition_sid         |    <br>The   quota definition to which the suspension is to be attached     |
|    <br>blocking_start_date          |    <br>The   start date of the suspension blocking period – i.e. 00:00 at the start of the   chosen day                                                                                 |
|    <br>blocking_end_date            |    <br>The   end date of the suspension blocking period – i.e. 00:00 at the end of the   chosen day                                                                                     |
|    <br>blocking_periods_type        |    <br>One   of the 8 options noted previously – largely options 1 or 3                                                                                                                 |
|    <br>description                  |    <br>An   optional field, up to 500 characters in length, that helps to define the   blocking period and the reasons for it.                                                          |

### Where quota blocks are used in the Tariff 
 
A quota blocking period usually coincides with the start of a definition period. 
 
A blocking period must also fit within a definition period. It must not straddle the boundary of the definition. If you need to straddle a boundary, you must create 2 blocking periods.

![image](https://user-images.githubusercontent.com/61055197/94177179-12f54b80-fe91-11ea-9a95-59fd7fdaac68.png)


## Business rules 

Read the business rules for quotas in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/quotas.html).