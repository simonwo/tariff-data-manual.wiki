# Additional codes

> Additional codes are used when the 10-digit commodity code is not enough to identify the product that is being traded, for example, for trade remedy purposes, most additional codes identify the companies that the trade is coming from. 

### Introduction to additional codes 
**What is an additional code?**

* As detailed in the training manual on goods nomenclature (commodity codes), in most cases, the 10 digits of the EU commodity code hierarchy are fully sufficient to identify the product that is being traded.
* However, there are certain scenarios where the 10-digits are not enough and an additional 4 digits are required (and sometimes 8) to communicate sufficient information to describe the trade.
* This is where additional codes come in.

![image](https://user-images.githubusercontent.com/61055197/93084648-4e6f6900-f68c-11ea-8a65-5981fae25376.png)

* Additional codes may be appended to a commodity code to make the number of (effective) digits up to 14, or possibly 18.
* Importantly though, there is no such thing as a 14-digit commodity code: commodity codes can be augmented by additional codes, but the two entities are managed completely separately: a single additional code can and usually is appended to multiple commodity codes through the medium of measures; similarly a single commodity code can have an association with multiple additional codes, again through measures applied to a given combination of commodity and additional code.

**What are additional codes used for?**

* Additional codes are now used to manage:

  * **Meursing codes** – for sugar, flour and milk duties associated with complex agricultural products
  * **Anti-dumping & anti-subsidy duties** – to identify the specific company to which a punitive measure is attached
  * **Pharma products** – to identify that the end use of an imported good is for pharmaceutical purposes, and therefore attracts a reduced duty
  * **Differentiating product states / uses / origins** (e.g. waste chemicals, underwear [!])
  * **Route of ingress** – to identify the route goods (wheat & other cereals) take into EU and to apply different tariff or regulatory treatment
  * **Works of art** – to identify items stolen from Syria and Iraq as a result of wartime activity

* Each of the above uses are discussed in detail on the following slides.
* Additional codes are made up of 4 digits, which are split into two parts:
![image](https://user-images.githubusercontent.com/61055197/93085607-b6727f00-f68d-11ea-8e91-6da831303f6e.png)

**Structure of additional codes and additional code types**

* Much like certificates and footnotes, additional codes are made up of a type and then a specific ID, which, when concatenated, form the unique ID of the additional code.	.
* For example, the additional code C233 is constructed of a type (C) and a specific footnote ID (233) – the entire additional code is known as C233.
* The numeric IDs, running from 001 to 999 can be reused across multiple additional code type IDs.
* While the schema allows for us to use alphanumeric digits for additional codes, not just numeric, these are almost never used and never by the EU – there are 7 national additional codes that are used by HMRC for VAT and excise.
* The use of the alphanumeric codes may be of great importance to the Northern Ireland protocol, subject to the way in which the solution progresses.
* Additional code type IDs are always single alphabetical characters (those set by the EU) or single numeric characters (set as national additional code by the UK).

![image](https://user-images.githubusercontent.com/61055197/93088912-72ce4400-f692-11ea-962f-066d5ab58746.png)

**Overview of existing additional code types**


|     ID    |     Description    |     AC count    |
|-|-|-|
|     2    |     Tariff   preference    |     5    |
|     3    |     Prohibition/Restriction/Surveillance    |     118    |
|     4    |     Restrictions    |     51    |
|     7    |     Agricultural   Tables (Meursing)    |     504   ***    |
|     8    |     Anti-dumping/countervailing    |     188    |
|     A    |     Anti-dumping/countervailing    |     265    |
|     B    |     Anti-dumping/countervailing    |     920    |
|     C    |     Anti-dumping/countervailing    |     483    |
|     V    |     VAT    |     3    |
|     X    |     EXCISE    |     66    |

***Meursing additional codes are special cases and stored in a different database table from the other additional codes

* The table above lists all of the additional code types which are currently in use, supporting active additional codes.
* The table below shows all of the additional code types on the database (in use or not)
* Additional code types cannot be reused if they are not terminated – we will need to create new additional code types for the UK to cater for UK-specific future anti-dumping and anti-subsidy cases.
* See section on Trade Remedies later in this document.

|     ID    |     Description    |
|-|-|
|     2    |     Tariff   preference    |
|     3    |     Prohibition/Restriction/Surveillance    |
|     4    |     Restrictions    |
|     6    |     Agricultural   Tables (non-Meursing)    |
|     7    |     Agricultural   Tables (Meursing)    |
|     8    |     Anti-dumping/countervailing    |
|     9    |     Export   Refunds    |
|     A    |     Anti-dumping/countervailing    |
|     B    |     Anti-dumping/countervailing    |
|     C    |     Anti-dumping/countervailing    |
|     D    |     Dual   Use    |
|     F    |     Reference   prices fishery products    |
|     P    |     Refund   for basic products    |
|     V    |     VAT    |
|     X    |     EXCISE    |

**Pivot table on usage of additional codes vs measure types**

![image](https://user-images.githubusercontent.com/61055197/93089409-26cfcf00-f693-11ea-880b-cecb21ae9e06.png)

### Type 2 - Preference codes
There are only two remaining reasons in the EU tariff for using preference type additional codes – when the UK takes over ownership, there will be just one.

|     Code(s)    |     Description & notes    |
|-|-|
|     2   500     2   501    |     These   two codes are used to differentiate between the duties applicable to imported   goods which may or may not be subject to reduced duties for pharmaceutical   products. In the EU, this is legislated for in Annex I of the "Combined   Nomenclature", Part Three, Section II (pharmaceutical products).          In   the UK these additional codes will persist, though the specific legislative   mechanism for persisting them remains to be decided.    |
|     2   550     2   551     2   552     2   553    |     These   codes are used in the EU to apply differential duties to goods (wheat,   sorghum and other cereal goods) dependent upon their route of ingress into   the European Union.          These   will not be persisted into the UK tariff: a) because we are not carrying   forward the operationalising of the agricultural policy to apply variable   duties on cereals (though we are retaining the right to revert if required)   and b) the routes are not relevant to a newly-independent UK.    |

### Type 3 – P & R codes
These codes are on the surface vey similar to those used under additional code type 4 – it is not clear why one might be used in opposition to the other.


|     Code(s)    |     Description & notes    |
|-|-|
|     3   200     3   202     3   203     3   204     3   205     3   206     3   207     3   208     3   249    |     These   additional codes are used to differentiate between specific states of certain   chemical compounds: if the product is in a certain state, then a different   export code restriction applies, as explained in the footnote:          “The   surveillance does not apply to mixtures and natural products which contain   scheduled substances and which are compounded in such a way that the   scheduled substances cannot be easily used or extracted by readily applicable   or economically viable means, to medicinal products as defined in point 2 of   Article 1 of Directive 2001/83/EC of the European Parliament and of the   Council and to veterinary medicinal products as defined in point 2 of Article   1 of Directive 2001/82/EC of the European Parliament and of the Council.”          The   purpose of the these codes is to provide the ability to slice multiple   commodities according to their intrinsic properties.    |
|     3   601     3   602     3   603    |     I   kid you not – this group of additional codes is to apply additional   restrictions to the import of pants and bras from North Korea. The additional   code provides an additional slide over the top of the existing commodities   without creating multiple new comm codes.    |

### Type 4 – Restriction codes
Think of this type of additional codes as a means of differentiating between:
potential multiple uses of goods, where splitting all the codes would be inadvisable, complex, confusing, or impossible
a way of differentiating origin / specifics, even if via several intermediary steps

|     Code(s)    |     Description & notes    |
|-|-|
|     4   008 – 4 099     |     These   codes have been instituted as a means of instituting temporary controls   (restrictions) on goods that have been plundered following the chaos in Iraq   and Syria, for example after the destruction of Palmyra. Rather than   permanently splitting existing commodity codes, typically (but not   exclusively) in chapters 97 and 98 (works of art) etc., the European   Commission has created additional codes to determine origin of goods, even if   they have passed through multiple trades prior to the entry into the EU. For   this reason, many of the controls apply not just to Iraq and Syria, but also   to Erga Omnes / All third countries (1011, 1008 respectively).          Chapters   97 and 98 are very shallow – in some cases, the definitions only go down to   HS4 without any further cleaving of codes – the EU cannot introduce codes at   6 digits, even if that was desirable, so the choice would have been: create a   very few additional codes to designate source OR create a large number of   10-digit codes to represent permanent splits.    |
|     4   115 to 4 118    |     Used   to apply controls to waste materials and ozone-depleting substances    |
|     4   200 to 4 212    |     Used   to differentiate the skins and furs of wild cats (e.g. lynxes) as well as   other mammals sometimes (illegally) used for their fur (e.g. otters &   pine martens)    |

### Type 7 - Meursing codes
* Introduced in 1988 by the European Commission. Traders hate them, but we have to keep Meursing classifications or change our WTO commitments.
* They apply to bakery and confectionery products, etc. classed as “composite agrigoods”. Meursing allows extra set of import duties to be charged depending on how much of 4 agricultural ingredients are used to make the product: milk fat, milk proteins, starch or glucose, or various forms of sugar.
* The result used to be tens of thousands of categories of composite agrigoods for the purposes of charging import duties. To find the specific 'recipe' and the duties applicable, you look it up in the Meursing table (right).
* Executed in the tariff as a combination of primary measures, such as tariff preferences, with complex duty expression combinations, which are then expanded when the trader select the ‘additional code’ for the specific ‘recipe’ of their product.
* The best description of Meursing codes and their use is drawn up by Trade expert Peter Unghpakorn on his trade beta blog: https://tradebetablog.wordpress.com/2016/08/18/eu-tariff-biscuit-annex1/

![image](https://user-images.githubusercontent.com/61055197/93089955-fe94a000-f693-11ea-9d21-dea3986661fa.png)

![image](https://user-images.githubusercontent.com/61055197/93089966-048a8100-f694-11ea-8c7c-650e12fe3132.png)

**Future of Meursing codes**

* The Meursing code is a staple of EU agrifood trade.
* The UK policy however is to abandon Meursing codes as an agricultural policy, due to the fact that it is universally disliked by trade and policy (Defra) alike – the tax-raising reasons for it having come into existence in the first place are not UK policy.
* However, as with much of the Northern Ireland protocol, there are additional implications for UK government and Northern Ireland traders with NI remaining in a special relationship with the EU’s Customs Union.
* Initial thoughts are that the impact of the NI protocol will not be felt for GB traders, but NI traders will continue to need to apply Meursing codes to imports of specific types if the good is considered to be at risk of being further transported to the EU.
* At the very least, this requires DIT policy and DDaT to retain some knowledge of the Meursing challenge, even if the majority of the UK will not be subject to the controls

**Application of a Meursing code in detail – Waffles and wafers**

* Let’s take “waffles and wafers - with a water content exceeding 10% by weight”, commodity code 1905320500.
![image](https://user-images.githubusercontent.com/61055197/93090892-4f58c880-f695-11ea-932f-23fcf0c80bb9.png)
* The third country duty reads as follows:9.00% + EA MAX 20.7% + ADFM
* This is a complex compound duty involving both a ceiling and a pair of Meursing-related placeholders. These placeholders come in three forms, which, in the EU are labelled:
* EA – Agricultural component 
* ADFM – Additional duty on flour
* ADSZ – Additional duty on sugar (not shown here, but the principle applies)
* The labels are based on French and German abbreviations (élément agricole, farine / mehl; sucre / Zucker)
* The next section shows the breakdown – and what traders have to do

![image](https://user-images.githubusercontent.com/61055197/93091003-74e5d200-f695-11ea-9b1c-2483f0b74b13.png)

**Unpicking complex agricultural duties**

* The waffle duty 9.00% + EA MAX 20.7% + ADFM is made up of 4 measure components – please review the training manual on measure components for a detailed view of these.

|     Duty expression ID    |     Duty amount    |     Commentary    |
|-|-|-|
|     01    |     9.00    |     Ad valorem duty    |
|     12    |     -    |     Meursing placeholder –   agricultural component    |
|     17    |     20.7    |     Ceiling ad valorem ( … up to a   maximum of …)    |
|     27    |     -    |     Meursing placeholder – additional   duty on flour    |

* The first thing to notice is that the Meursing placeholders have no duties assigned to them – it is not possible to assign duty amounts to these measure components; they operate as placeholders that are filled in only when traders declare the content of the various delicious ingredients.
* The trader goes to (for example) the gov.uk URL below, enters the component %ages and then is eventually presented with a 4-digit code, such as 7364.
* Duties are then assigned specifically against the Meursing additional code 7364, totally independent of the hundreds of commodities that are subject to them – this is unique in the tariff database, where duties are usually against combinations of commodity codes and additional codes - not with Meursings.


![image](https://user-images.githubusercontent.com/61055197/93091323-d312b500-f695-11ea-8ec4-a1b1d8c15452.png)
https://www.gov.uk/additional-commodity-code

**Implications for Tariffs project**

* Although it is theoretically possible that the UK will need to manage Meursing additional codes and their associated duties in the future, it is highly unlikely
* Recommendation would be that no interface functionality is constructed to allow for managing Meursing codes themselves, as it is hugely complex.
* Theoretically, if we wanted to just change the duties associated with the Meursing additional codes, this is possible: it is a matter of assigning duties direct to an additional code, rather than to a combination of commodity codes and additional codes.

**Meursing table and the reduction indicator**

* There is one Meursing table but multiple layers of tariffs assigned against it
* The “reduction indicator” is assigned to the tariff measure on the commodity code and to the duty assigned to the additional code. The border system picks the indicator that matches to select the right duty.
* In use with multiple preferential agreements that reference composite agrigoods.
* Japan goes to town on the usage of reduction indicators, forcing the EU to change its Taric schema to accommodate another three reduction tables.
* By the end of the implementation period, be aware of two facts:
* we will have done away with the concept of Meursing codes in the UK, therefore the reduction indicator will be irrelevant
* we will not have a trade agreement with Japan
* BUT:
* we will need to honour the NI protocol, meaning Meursings will apply to imports of at risk goods from RoW and GB to NI, meaning DIT and DDaT need to continue to be aware of their presence.

![image](https://user-images.githubusercontent.com/61055197/93091623-3ef51d80-f696-11ea-9455-20db4881edc6.png)

### Type 8, A, B, C – Anti-subsidy / anti-dumping codes
A Trade Remedy is explained elsewhere, but the important thing to note is that, for the two types of trade remedy that are by some distance the most abundant, Anti-dumping duties and Anti-subsidy duties, the punitive import duties are set against specific exporting companies that are deemed to have acted unlawfully, not against entire countries.

Essentially, a company is proven to have been dumping1 its goods on an overseas market (e.g. the European Union or the United Kingdom), or to have been receiving unlawful state subsidy to undercut international competitors, and this activity is found to have been damaging businesses in those overseas nations. In such cases, the nation or bloc’s Trade Remedies body, such as our own Trade Remedies Authority, is entitled to investigate and impose punitive duties specifically against the companies that have been proven to have acted unlawfully.

In the case of Trade Remedies, the 4-digit additional code is set to represent the company from which the good is imported, or in some cases, a multitude of companies that have been found guilty of the same infraction.

> By way of example:
> Code C316 refers to Bengang Steel Plates Co., Ltd (Benxi, Liaoning)
> Code C333 refers to all of:
> * Aeolus Tyre Co., Ltd;
> * Aeolus Tyre (Taiyuan) Co., Ltd;
> * Qingdao Yellow Sea Rubber Co., Ltd;
> * Pirelli Tyre Co., Ltd
> To create a punitive trade remedy duty against a the import of “flat rolled steel” from “Bengang Steel Plates”, you assign a 552 measure against commodity code 7225990092 and additional code C316.

When the European Commission first set up the Taric database to cater for all trade eventualities, they were somewhat guilty of short-sightedness when it came to Trade Remedies.

They set up the additional type code ‘8’ in 1972 to deal with all future companies implicated in Trade Remedy cases. To be fair, this lasted until 1999, when the 1,000 possible permutations within the ‘8 ‘ type code (000 to 999) were exhausted. They then moved on to using ‘A’. In 2013, they moved on to ‘B’ and in ‘2015’ to ‘C’. By 2019, type ‘C’ was already half used up, so the expectation would be that they will move on to another additional code type within the next 2 years.

‘D’ is already used for dual use codes, albeit it is currently dormant.

In preparing for the multiple abortive stabs at EU Exit, the project team has (via scripts) created an additional set of additional code types (‘E’ and ‘F’) to cater for the inevitable expansion and deviation.

Additional codes, according to the Taric schema may be alphabetical, as well as numeric – alpha characters have never been used by the EU, but there is no reason why we could not use them in the future in the UK.

> Additional codes used in Trade Remedies measures are essentially meaningless beyond Tariff – there is literally no reference against any international database of companies, nor any attempt to make the data set atomic and ‘cleansed’

> You are likely to find multiple instances of the same company cropping up in the database on multiple occasions.

> Be careful about the shenanigans that companies get up to evade punitive duties – most often by setting up subsidiaries in overseas nations with similar names: these are not the same company, nor the same additional code, but they may have very similar company names.

**Additional codes cannot be applied universally …**
There is an additional many to many table within the tariff database that determines which additional code types can be used against which measure types. Currently there are 74 permutations of additional codes against measure types: there is little surprising about the alignment – e.g. you can only assign additional codes of type 8, A, B or C to measure types that are associated with Trade Remedies.

![image](https://user-images.githubusercontent.com/61055197/93092034-d22e5300-f696-11ea-8230-d14b200a0016.png)

**Additional codes, additional code types data entities**

![image](https://user-images.githubusercontent.com/61055197/93092047-d8243400-f696-11ea-808c-e40c6ce953cd.png)

## Screen designs
[LEAVING THIS SECTION OUT AS NOT YET DECIDED WHERE THIS SECTION SHOULD BE PLACED IN THE MANUAL - REFER TO PAGES 28 - 45 ON POWERPOINT SLIDES]

## Key user needs – additional codes
|     As a …    |     I want to ...     |     So that …    |     Notes    |
|-|-|-|-|
|     UK Tariff Manager    |     view a list of existing additional code   types    |     I can select and decide the next   appropriate actions to be performed.     |     Must Have    |
|     UK Tariff Manager    |     create a new additional code type    |     I can present it on the system and to   be assigned to selected additional codes.     |     Must Have    |
|     UK Tariff Manager    |     edit the description / start date of an   existing additional code type    |     I can update the changes imposed and   also be sent to the relevant external systems.     |     Must Have    |
|     UK Tariff Manager    |     terminate an existing additional code   type    |     I won’t accidentally select a retired   additional code type(s) on the system.    |     Could Have    |
|     UK Tariff Manager    |     view a list of all additional code(s)    |     I can have a consolidated view of all   existing additional codes.     |     Must Have    |
|     UK Tariff Manager    |     view a list of additional code   associated with a given additional code    type    |     I can have a consolidated view of all   assigned additional codes.     |     Should Have    |
|     UK Tariff Manager    |     create a new additional code     |     I can present it on the system and to   be assigned to selected measures.     |     Must Have    |
|     UK Tariff Manager    |     edit the description of an existing   additional code     |     I can update the changes imposed and   also be sent to the relevant external systems.     |     Must Have    |
|     UK Tariff Manager    |     terminate an existing additional code     |     I won’t accidentally select a retired   additional code(s) on the system.    |     Could Have    |
|     UK Tariff Manager    |     have a workflow process    |     All certificate changes can be   validated and approved before being sent to CDS.     |     Must Have    |
|     UK Tariff Manager    |     have the system validate relevant   business rules accordingly    |     It won’t cause errors when validated in   CDS.     |     Should Have    |
|     UK Tariff Manager    |     have a search filter     |     I can find the additional codes I need   quickly.    |     Must Have    |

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