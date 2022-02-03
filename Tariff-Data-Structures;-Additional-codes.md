# Additional codes

## What additional codes are
 
Goods are usually identified by their 10-digit [commodity code](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/nomenclature.html#commodity-codes). 
 
Sometimes a commodity code is not enough to identify the product being traded. When this happens, extra digits are needed. These extra digits are called additional codes.
 
Additional codes can be applied to more than one commodity code.
 
## What additional codes show
 
Additional codes identify:

* whether a company is subject to punitive measures, such as anti-dumping duties
* products which have reduced duties because they are for pharmaceutical use
* the route goods take into the UK and how different tariff or regulatory treatments apply
* stolen works of art, for example from Syria or Iraq as a result of military conflict

## How additional codes work
 
Additional codes are 4 digits combining the following 2 elements:

* a code type
* a 3-character ID (which can also include letters)

The additional code type defines the additional code that is being addressed. 
 
For example, the additional code C233 is made up of type C and specific ID 233.
 
Numeric IDs from 001 to 999 can be reused across multiple additional code type IDs. Numeric IDs are unique only when they are used with a character code.

## How additional codes apply

Additional codes can only be applied to particular types of measures. Types 8, A, B and C can only be used with trade remedies.

![image](https://user-images.githubusercontent.com/61055197/93088912-72ce4400-f692-11ea-962f-066d5ab58746.png)


![image](https://user-images.githubusercontent.com/61055197/93092034-d22e5300-f696-11ea-8230-d14b200a0016.png)

### Additional code types data entities

![image](https://user-images.githubusercontent.com/61055197/93092047-d8243400-f696-11ea-808c-e40c6ce953cd.png)


## Business rules 

Read the business rules for additional codes in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/additional_codes.html).