# Additional codes

Additional codes are used when a 10-digit commodity code is not enough to identify a traded product, for example for trade remedy purposes, most additional codes identify the companies that the trade is coming from.

## Introduction to additional codes

Usually, the 10-digits of the commodity code hierarchy are sufficient to identify the product being traded.

Sometimes 10-digits are not enough and an extra 4 or 8-characters needed to communicate sufficient information to describe the trade.  These extra digits are known as additional codes.

![image](images/additional-codes-diagram.svg)

Commodity codes are only ever 10-digits. Additional codes are managed separately and could be applied to multiple commodity codes.

## How additional codes are used

Additional codes show:

* anti-dumping and anti-subsidy duties – a code that identifies a company that is subject to punitive measures
* pharmaceutical products – a code that identifies an imported good has a reduced duty because it is for pharmaceutical use
* the route goods take into the UK and how different tariff or regulatory treatment apply
* works of art – to identify items stolen, for example from Syria and Iraq as a result of military conflict

Additional codes are made up of 4-digits, which are split into 2 parts: 

![image](https://user-images.githubusercontent.com/61055197/93085607-b6727f00-f68d-11ea-8e91-6da831303f6e.png)

## How additional codes work

Additional codes are made up of a code type and a 3-digit ID (which can also include letters) when joined together form the unique ID of the additional code. 

Numeric IDs from 001 to 999 can be reused across multiple additional code type IDs.

For example, the additional code C233 is constructed of a type (C) and a specific ID (233) – the entire additional code is known as C233.

Numeric IDs are unique only when they are used with a character code.

## How additional code apply

Additional codes can only be applied to particular types of measures. Types 8, A, B and C can only be used with trade remedies.

![image](https://user-images.githubusercontent.com/61055197/93088912-72ce4400-f692-11ea-962f-066d5ab58746.png)


![image](https://user-images.githubusercontent.com/61055197/93092034-d22e5300-f696-11ea-8230-d14b200a0016.png)

## Additional codes, additional code types data entities

![image](https://user-images.githubusercontent.com/61055197/93092047-d8243400-f696-11ea-808c-e40c6ce953cd.png)



## Key business rules – additional codes
|     #    |  |  |     Rule    |  |  |     Notes    |
|-|-|-|-|-|-|-|
|     Core   additional code type rules    |  |  |  |  |  |  |
|     CT1    |     The additional code type must be unique.    |  |  |  |     Required     We are providing the opportunity to create new additional   code types, as these will be required to extend with regard to Trade Remedies   when additional code type ‘C’ runs out.    |  |
|     CT2    |     The Meursing table plan can only be entered if the   additional code type has as application code "Meursing table additional   code type".    |  |  |  |     Not required     This field should not be exposed in the interface – value   should always be Null    |  |
|     CT3    |     The Meursing table plan must exist.    |  |  |  |     Not required     This field should not be exposed in the interface – value   should always be Null    |  |
|     CT4    |     The start date must be less than or equal to the end date.    |  |  |  |     Required     Simple data comparison (if required) – however the   creation pages for all objects such as additional codes will not feature an   end date function – the edit screens will though.    |  |
|     Delete   an additional code type     We can   sidestep all of these by not allowing for the deletion of additional code   types – highly recommended.    |  |  |  |  |  |  |
|     CT6    |     The additional code type cannot be deleted if it is   related with a non-Meursing additional code.    |  |  |  |     Not Required     We should not permit deletion of additional code types    |  |
|     CT7    |     The additional code type cannot be deleted if it is   related with a Meursing Table plan.    |  |  |  |     Not Required     We should not permit deletion of additional code types –   The Meursing plan is 99% certain to become a thing of the past in any case.    |  |
|     CT9    |     The additional code type cannot be deleted if it is   related with an Export refund code.    |  |  |  |     Not Required     We should not permit deletion of additional code types –   ERNs are also dead objects    |  |
|     CT10    |     The additional code type cannot be deleted if it is   related with a measure type.    |  |  |  |     Not Required     We should not permit deletion of additional code types    |  |
|     CT11    |     The additional code type cannot be deleted if it is   related with an Export Refund for Processed Agricultural Goods additional   code.    |  |  |  |     Not Required     We should not permit deletion of additional code types –   ERNs are also dead objects    |  |
|     #    |     Rule    |  |  |  |     Notes    |  |
|     ACN1    |     The combination of additional code type + additional code   + start date must be unique.    |  |  |  |     Required     Additional codes are uniquely identified by their   additional code type and additional code fields, which in conjunction, at any   given time are unique. However code combinations can be reused over time,   hence the use of the additional code SID field – an internal identifier to   identify specific instances of these combinations, as they may be reused.   Therefore this must be checked.     In actual fact, the rule is written incorrectly here.   There must be no overlap in time between two codes both identified with the   same additional code type and additional code – you need to check for this   overlap, which is not permitted, rather than just the coincidence of the   validity start date.    |  |
|     ACN2    |     The referenced additional code type must exist and have as   application code "non- Meursing" or "Export Refund for   Processed Agricultural Goods”.    |  |  |  |     Required     See earlier in this document for more info on   additional code type application codes. The most crucial piece is to ensure   that the additional code type actually exists.    |  |
|     ACN3    |     The start date of the additional code must be less than or   equal to the end date.    |  |  |  |     Required     Simple date comparison, which will be impacted when an   additional code is being edited – there is no option to enter an end date on   creation.    |  |
|     ACN4    |     The validity period of the additional code must not   overlap any other additional code with the same additional code type +   additional code + start date.    |  |  |  |     Required (but see ACN1)     This is a cack-handed way of explaining ACN1 – the two   can be delivered in conjunction by using the business rule explained against   ACN1 above    |  |
|     ACN12    |     When the additional code is used to represent an   additional code line table component then the validity period of the   additional code must span the validity period of the component.    |  |  |  |     Not required     Used for complex Meursing code applications – we are   expecting to not use Meursing codes / table.    |  |
|     ACN13    |     When an additional code is used in an additional code   nomenclature measure then the validity period of the additional code must   span the validity period of the measure.    |  |  |  |     Required     This will be most frequently used in Trade Remedies   (anti-dumping and anti-subsidy measures). As always, this is best countered   by not putting an end date on an additional code, but should be checked   anyway.    |  |
|     ACN17    |     The validity period of the additional code type must span   the validity period of the additional code.    |  |  |  |     Required     As above, we should simply never end-date additional   codes, but strictly–speaking, this is required.    |  |
|     #    |     Rule    |  |  |  |     Notes    |  |
|      Footnote   association    |  |  |  |  |  |  |
|     ACN6    |  |     The footnotes that are referenced must exist.    |  |     Not required     There is no means of publicly viewing footnotes associated   with additional codes, therefore the feature is redundant    |  |  |
|     ACN7    |  |     The start date of the footnote association must be less   than or equal to the end date of the footnote association.    |  |     Not required     There is no means of publicly viewing footnotes associated   with additional codes, therefore the feature is redundant    |  |  |
|     ACN8    |  |     The period of the association with a footnote must be   within (inclusive) the validity period of the additional code.    |  |     Not required     There is no means of publicly viewing footnotes associated   with additional codes, therefore the feature is redundant    |  |  |
|     ACN9    |  |     The period of the association with a footnote must be   within (inclusive) the validity period of the footnote.    |  |     Not required     There is no means of publicly viewing footnotes associated   with additional codes, therefore the feature is redundant    |  |  |
|     ACN10    |  |     When the same footnote is associated more than once with   the same additional code then there may be no overlap in their association   periods.    |  |     Not required     There is no means of publicly viewing footnotes associated   with additional codes, therefore the feature is redundant    |  |  |
|     ACN11    |  |     The referenced footnote must have a footnote type with   application type = "non-Meursing additional code footnotes".    |  |     Not required     There is no means of publicly viewing footnotes associated   with additional codes, therefore the feature is redundant    |  |  |
|      Additional   code description and description periods    |  |  |  |  |  |  |
|     ACN5    |  |     At least one description is mandatory. The start date of   the first description period must be equal to the start date of the   additional code. No two associated description periods may have the same   start date. The start date must be less than or equal to the end date of the   additional code.    |  |     Required    On creating the additional code in the first instance, the first   description must commence on the same start date as the additional code. On   editing the description, this will need to be checked. We must not allow   users to delete the first applicable description.    |  |  |
|      Delete   an additional code    |  |  |  |  |  |  |
|     ACN14    |  |     An additional code cannot be deleted if it is used in an   additional code nomenclature measure.    |  |     Required     The new project should consider not allowing additional   codes to be deleted – there will scarcely be a requirement to do so.    |  |  |
|     ACN15    |  |     An additional code cannot be deleted if it is used in an   additional code line table component.    |  |     Not Required     This refers specifically to Meursing code additional codes   – we will not be providing the capability to manage this relationship, but   most importantly, as above: we should consider not allowing additional codes   to be deleted.    |  |  |