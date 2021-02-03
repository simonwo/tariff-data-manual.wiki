# Quota blocking

> Unlike suspensions, blocks don’t prevent declarations being made against a quota, instead they temporarily block quota allocations from being taken, so demand for a quota can be assessed. Quota blocking periods are applicable only to First Come First Serve quotas.

> Please read the discussion on blocking quotas before reading this - the introduction to quotas is useful and the concepts are very similar.

**Why are quotas blocked?**

* Quota blocks are placed on quotas for a limited period of time to prevent allocations from being taken.
* Unlike suspensions, which effectively invalidate a quota (as if it does not exist and is suspended in law), all a blocking period does is to prevent allocations from being made: it does not prevent declarations from being made against a quota: it just postpones any allocation decision.
* A quota blocking period usually coincides with the start of a definition period, though not always; for instance, a common blocking reason is to protect the re-opening of a quota after significant returns
* This effect of a quota blocking period is to give HMRC an opportunity to assess the demand for a quota and potentially give an opportunity for them to make subjective decisions on allocations, e.g. to prevent a single large business from using up an entire allocation before smaller players have got their act together.
* 277 of the 455 blocking periods created in 2019 coincided with the start of definition period.
* In these cases, it is most likely that the block will last c. 2 or 3 weeks

![image](https://user-images.githubusercontent.com/61055197/94176716-687d2880-fe90-11ea-9828-4bb36fe20c4e.png)

**Quota blocking reasons**

Unlike with suspensions, where the Tariff Manager can only enter descriptive text to describe a suspension period, blocking periods include a field which describe the reason for the blocking period.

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

Options 1 and 3 are the most common – option 1 actually seems more by design that just accidental late publication

**Logical model of a quota blocking period**

![image](https://user-images.githubusercontent.com/61055197/94176888-a67a4c80-fe90-11ea-9b23-328f3d15931d.png)

A quota starts on Jan 1st and runs throughout the year
The decision is taken to place a block on the quota for the first 15 days, to allow HMRC to make an assessment on potential usage of the quota, by taking allocation requests, but not actually allocating / decrementing the opening balance
This gives smaller traders and new entrants an opportunity to take advantage of the reduced rate

**Simplified quotas data model (as applies to blocking periods)**

![image](https://user-images.githubusercontent.com/61055197/94176946-bb56e000-fe90-11ea-93c9-0d1911caa7b7.png)

**Quota blocking data object in detail**

As with suspension periods, the quota blocking object is not one of the more complex objects in the database: there are few fields, in fact there are only three that you need to actively define.

![image](https://user-images.githubusercontent.com/61055197/94177037-df1a2600-fe90-11ea-9bb5-a972e1814a40.png)

|    <br>Field                        |    <br>Description                                                                                                                                                                      |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|    <br>quota_blocking_period_sid    |    <br>Unique   identifier, automatically generated by the application when a new suspension   period is created – you do not create this yourself                                      |
|    <br>quota_definition_sid         |    <br>The   quota definition to which the suspension is to be attached – you do not need   to enter the ID of the definition: you select it from a list (as will be   demonstrated)    |
|    <br>blocking_start_date          |    <br>The   start date of the suspension blocking period – i.e. 00:00 at the start of the   chosen day                                                                                 |
|    <br>blocking_end_date            |    <br>The   end date of the suspension blocking period – i.e. 00:00 at the end of the   chosen day                                                                                     |
|    <br>blocking_periods_type        |    <br>One   of the 8 options noted previously – largely options 1 or 3                                                                                                                 |
|    <br>description                  |    <br>An   optional field, up to 500 characters in length, that helps to define the   blocking period and the reasons for it.                                                          |

![image](https://user-images.githubusercontent.com/61055197/94177095-f35e2300-fe90-11ea-85ca-2be70cf3bbc8.png)


**A blocking period must fit within a definition period**

The critical point is that a quota blocking period is defined against a quota definition period: the blocking period MUST NOT straddle the boundary of the definition – in the rare occasion you need to straddle a boundary, create 2 blocking periods

![image](https://user-images.githubusercontent.com/61055197/94177179-12f54b80-fe91-11ea-9a95-59fd7fdaac68.png)

### Managing blocking periods on TAP

[Not yet sure if this will go in a different section so I have omitted this from this page for now - This section is covered in pages 11-19 in the powerpoint]

### Key user needs 

|    <br>As a …               |    <br>I want to...                                                      |    <br>So that …                                                                                |    <br>MoSCoW         |
|-----------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-----------------------|
|    <br>UK Tariff Manager    |    <br>view a list of all active quota   blocking periods                |    <br>I can select and decide the next   appropriate actions to be performed.                  |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>create a new quota blocking period                                |    <br>I can present it on the system for   future blocking purposes.                           |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>select a quota definition period                                  |    <br>I can assign it to the correct blocking   period.                                        |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>only view & select future quota   definition period               |    <br>the system won’t fail business rules.                                                    |    <br>Should Have    |
|    <br>UK Tariff Manager    |    <br>edit an active quota blocking period                              |    <br>I can reassign the blocking period   accurately.                                         |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>delete an active quota blocking period                            |    <br>the system will not block a quota   incorrectly.                                         |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>have a workflow process                                           |    <br>All quota blocking changes   can be validated and approved before being sent to CDS.     |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>have the system validate relevant   business rules accordingly    |    <br>It won’t cause errors when validated in   CDS.                                           |    <br>Should Have    |

### Key business rules 

|    <br>#                          |    <br>Rule                                                                                                                           |    <br>Notes           |    <br>MoSCoW                                                                                              |
|-----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|------------------------|------------------------------------------------------------------------------------------------------------|
|    <br> Quota Blocking Period     |                                                                                                                                       |                        |    <br>                                                                                                    |
|    <br>QBP1                       |    <br>The quota definition SID must   exist.                                                                                         |    <br>Required        |    <br>Must Have                                                                                           |
|    <br>QBP2                       |    <br>The start date of the quota   blocking period must be later than or equal to the start date of the quota   validity period.    |    <br>Required        |    <br>Must   Have<br>     - User will need a valid quota   period initially before it can be blocked.     |
|    <br>QBP3                       |    <br>The end date of the quota   blocking period must be later than the start date of the quota blocking   period.                  |    <br>Required        |    <br>Must   Have<br>     - User can’t start blocking a   quota before it starts.                         |
|    <br> Quota unblocking event    |                                                                                                                                       |                        |    <br>                                                                                                    |
|    <br>QUBLE1                     |    <br>The quota definition SID must   exist.                                                                                         |    <br>Required        |    <br>Must   Have                                                                                         |
|    <br>QUBLE2                     |    <br>There may be only one unblocking   event with the same occurrence timestamp for a given quota.                                 |    <br>Not Required    |    <br>Wont Have<br>     - User can put an earlier end date   to the initial quota blocking period.        |






