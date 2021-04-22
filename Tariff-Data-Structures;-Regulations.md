# Measure generating regulations

> Every measure must be associated with a measure generating regulation, the regulation ensures that there is a legal basis for all tariff and regulatory activities. 

### Introduction to measure generating regulations

Every measure entered into the Tariff database must be associated with a regulation. The purpose of this is to ensure that there is a ‘legal base’ for all tariff and regulatory activity, without which the measures could not be traced back to the initial purpose for their existence.

The requirement for a regulation is built into the the schema for TARIC files and is a mandatory field for the measure table. 

```dot
graph G {
  node [shape=box]

  measure1 [label="Measure"];
  measure2 [label="Measure"];
  measure3 [label="Measure"];

  Regulation -- measure1;
  Regulation -- measure2;
  Regulation -- measure3;

  conditions1 [label="Conditions"]
  conditions2 [label="Conditions"]
  conditions3 [label="Conditions"]

  measure1 -- conditions1;
  measure2 -- conditions2;
  measure3 -- conditions3;

  components1 [label="Components"]
  components2 [label="Components"]
  components3 [label="Components"]

  conditions1 -- components1;
  conditions2 -- components2;
  conditions3 -- components3;
}
```  

Each regulation may have any number of measures associated with it and every measure is associated with just one measure-generating regulation. This terminology “measure-generating” is critical, as there is another regulation that is associated with measures’ terminations, which is called the “justification regulation”.

## Regulations in the EU
The EU has instituted an incredibly complicated data schema for regulations, which is perhaps suited to European law-making but much less so to the UK. In addition to this structure being inappropriate from a policy perspective, it is also technically über-complex.

Instead of being able to link to a single regulations table to list all regulations, there are multiple tables, notably `base_regulations` and `modification_regulations`. This leads to extremely inefficient data calls, but is necessary to match the EU’s law making.

### Base regulations
A base regulation introduces new tariff and commercial measures. They do not originate from, or depend on other regulations. Base regulations, unless suspended, are valid from their entry into force to their end, or they can be open-ended. Measures under these regulations have the same validity, unless they are specifically suspended.

### Modification regulations
This regulation amends a base regulation. It can affect the tariff and commercial aspects of the updated regulation but it does not extend nor close the regulation itself. If the modification regulation has no end date of validity, its end date is defined by the end date of the regulations it modifies.

### Prorogation regulations
Prorogation regulations have no validity period of their own but extend the validity end date of a base or modification regulation. This means that the measures falling under the prorogued regulation are prorogued as well.

A prorogation regulation can extend several regulations at different dates and a regulation can be extended several times.
If a regulation has been prorogued, its published end date does not take into account the prorogation and is different from its effective end date. Prorogation regulations are also called "extension regulations".

### Complete abrogation regulation
This regulation abrogates a base, modification or FTS regulation. The abrogated regulation and its related measures are considered as "never existed". This is the equivalent of cancelling a legal act. It is seldom used. It can be used, for instance, in the case of an erroneous publication. A complete abrogation regulation has no validity period.

### Explicit Abrogation regulation
This regulation abrogates a base, modification or full temporary stop regulation at a given date. It puts an end date to an open-ended regulation or brings the already existing end date of the regulation further back in time. The end date applies by definition to all measures under the abrogated regulation; unless these measures have a specific end dates.

If a regulation has been abrogated, its published end date does not take into account the abrogation and is different from its effective end date. An explicit abrogation regulation has no validity period; it ends the validity period of a measure-generating regulation or an FTS regulation.

### Full Temporary Stop regulation
A FTS regulation suspends the applicability of a regulation for a period of time. This means that all the measures within the regulations are suspended as long as the FTS is valid. Once the FTS is abrogated or reaches its validity end date, all the measures of the suspended regulation become applicable again.

### Partial Temporary Stop regulation
If only some measures of a regulation must be suspended, a FTS regulation cannot be used as it suspends all the measures of the regulation. In this case, a PTS regulation is used to suspend specific measures within the regulation.
PTS regulations are not introduced as independent TARIC objects, only their reference and their validity periods are introduced in the measures they suspend.

## Regulations in the UK
We are only using the `base_regulation tables` and not any of the others. This is because all of the other functionality offered by the EU’s Taric tables:

* is not equally represented in UK legal practices (i.e. we do not follow the same practices in initiating laws)
* can be achieved via other means
* is performance-damaging (i.e. requiring complex join logics)
* brings 200+ business rules that are not required

|     Regulation type              |     Alternative |
|----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     Modification   tables        |     UK   law will see a brand new piece of legislation coming in to replace an   existing regulation: we will simply use a new base regulation                                                                                                                                                                                                                                                                                                                   |
|     Prorogation   regulations    |     We   will in most cases, unless explicitly required to do otherwise, leave   regulations and measures open-ended. The case for prorogation is therefore   massively watered down. Even if a measure is explicitly end-dated, the   measure’s end dates can simply be extended. We have checked with the European   Commission and there is no difference between modifying the end dates of a   measure and proroguing the measure-generating regulation.    |
|     Complete   abrogations       |     A   complete abrogation can only take place on a future regulation: if the   measures belonging to a regulation have already started, then it is not   possible to ‘just pretend they never existed’. If the regulation and any   associated measures are in the future, then they can just be deleted to   achieve the same aim. A complete abrogation is only ever used to correct an   error.                                                             |
|     Explicit   abrogations       |     While   an explicit abrogation signals an earlier than expected end to a regulation,   this is a) infrequent as we will not be applying end dates to regulations in   general and b) replaced by simply terminating the associated measures.                                                                                                                                                                                                                 |
|     Full   & temporary stops     |     The   policy intent that sits behind these simply does not exist in the UK – there   is no recourse to temporarily pause a regulation. The only similar case on   point concerns the use of quota suspensions: these can be achieved by apply   quota suspension periods – see document on managing quotas.                                                                                                                                                  |

## Regulation groups
Every base regulation on the system (and we will only care in the future about base regulations) references a single regulation group. Modification regulations do not themselves have regulation groups – instead they reference the regulation group of the parent base regulation.

The regulation group represents a way of categorising regulations according to their purpose: it is much more than just a neat way of grouping regulations together: the groups mean something and if the tariff manager selects the wrong group, then the associated measures may not behave in the expected way.

There is a correlation table, listed on pages 124++ of the Taric user guide (revision 2) that links regulation group identifiers to the fields that need to be declared in Box 36 (Preference) on the SAD form, and by extension the measure types that can be used in those regulations.
The correlation tables allow traders to make specific declarations against the correct preferential duty / quota e.g. enter 100 to claim against a tariff preference.

The first thing to point out about this table is that it should be taken ever so slightly with a pinch of salt – it is wrong in a lot of places (though probably right at the time of writing), as will be evidenced below.

![](https://user-images.githubusercontent.com/4951176/100004743-daee8400-2dbf-11eb-93b2-96823b3c3738.png)

The marqueed line here shows that if a trader were to enter the term 123 into Box 36 of their declaration, then they would be able to take advantage of measure type 122 (non-preferential quota)  (as well as 464, which is just a notification that the product has been submitted to end use).

It also shows that those measures must have been entered against a regulation of type KON (non-preferential quotas). This IS enforced and tariff managers need to be aware of this when setting up regulations, otherwise the intended effect of the measure may not be achieved.

The regulation group data point is very sensitive – we should not build tools to allow tariff managers to modify this data, however we should review and adjust the content of the data, as it is critical to put across the genuine meaning, which is sometimes obfuscated in the EU’s descriptions.

|     Group    |     Proposed UK description                                    |
|--------------|----------------------------------------------------------------|
|     CIT      |     CITES                                                      |
|     DNC      |     Third   country duties (MFNs)                              |
|     DUM      |     Trade remedies (Anti-dumping and   anti-subsidy duties)    |
|     FTA      |     FTA   (preferences and quotas)                             |
|     KON      |     Non-preferential   quotas (WTO, ATQ and safeguards)        |
|     MLA      |     Import   and export restrictions                           |
|     PRF      |     Preferential   duties outside of FTAs                      |
|     PRS      |     Import and export prohibitions                             |
|     SPG      |     Generalised   system of preferences (GSP)                  |
|     SUS      |     Tariff   suspensions and reliefs                           |
|     TXC      |     Retaliatory   and safeguard duties                         |
|     UTS      |     Supplementary   units                                      |
|     VAU      |     Unit   price (SPV), standard import value (SIV)            |

## Regulation role types
These are used purely for the purposes of linking regulations in the TARIC application.

Changing the end date of a regulation is identical to prorogating / abrogating in terms of its impact on the border systems and so we will not need to use them. However, they are used to illustrate the link between regulations and those that replace them (abrogation) and to show the justification for extending (prorogating).

Extreme case with regard to variable duties – for VD for rice / cereals, whenever there is a change, the EU puts in place a new regulation and abrogates the previous. UK legislation will deliver the power to modify rapidly-changing duties without need for new legislation. In most cases, our regulations will not have end dates, so this is largely a moot point.

|     ID    |     Description                                                                                   |
|-----------|---------------------------------------------------------------------------------------------------|
|     1     |     Base   regulation                                                                             |
|     2     |     Provisional   anti-dumping/countervailing duty                                                |
|     3     |     Definitive   anti-dumping/countervailing duty                                                 |
|     4     |     Modification                                                                                  |
|     5     |     Prorogation                                                                                   |
|     6     |     Complete   abrogation                                                                         |
|     7     |     Explicit   abrogation                                                                         |
|     8     |     Regulation   which temporarily suspends all another regulation (FTS - Full Temporary Stop)    |

## Linking to regulations
The process of ‘ratifying’ a piece of legislation differs depending on the type of legislation involved. The majority of regulations that will impact the usage of the UK tariff are published as secondary legislation (statutory instruments or SIs). This applies to the setting of the MFN duties, managing annual quotas, trade agreements etc.

The only real outlier is with Trade Remedies anti-dumping (AD) and anti-subsidy (AS) regulation – these are typically published as Taxation Notices (tertiary legislation).

Using Taxation Notices instead of SIs makes a difference to the naming convention but also the timing. An SI can take months to go from 1st reading in the House of Commons through to execution – depending on whether it is an [affirmative or negative procedure](https://www.parliament.uk/about/how/laws/secondary-legislation/statutory-instruments-commons/), whereas a public notice that underpins AS/AD duties can be decided overnight on the say-so of the Secretary of State. In practice the tariff management team are likely to receive ~1 week notice for implementing anti-subsidy and anti-dumping duties.

There is an additional point to bear in mind with the types of regulations. Most regulations will eventually lodge somewhere on legislation.gov.uk, whereas public notices will be published as flat HTML pages on gov.uk.

This is important when defining the URL where the original document can be found (online), linked to from the UK Trade Tariff Service.

Pre-EU-Exit, the UK Trade Tariff Service has links out to the EU regulations that underpin a measure. Clicking on the regulation link in the lightbox navigates the user to the EUR-LEX website which houses all EU documents. There are no fields in the core regulation schema that define the URL of the regulation: this is inferred from various properties that are consistent across all regulations and made possible by the fact that all regulations are housed on EUR-LEX according to a predefined URL structure.

The EUR-LEX URL is defined according to the values stored in two fields which are of critical importance to the EU, but will be largely meaningless to the UK:
* `officialjournal_number`
* `officialjournal_page`
* ...as well as the year of the regulation

![](https://user-images.githubusercontent.com/4951176/100005358-ba72f980-2dc0-11eb-9bab-262081bb1295.png)

To note – the diagram above shows two regulations that are applicable to a measure. This is (first) the modification regulation R1006/11 overlaid on top of the original base regulation R2658/97.

This shows that the regulation’s box official journal number is L 282 and the official journal page is 0001. The year of the regulation is 2011. These three fields are then inserted into a boilerplate URL structure as follows:

    http://eur-lex.europa.eu/search.html?whOJ=NO_OJ%3D282,YEAR_OJ%3D2011,PAGE_FIRST%3D0001&DB_COLL_OJ=oj-l&type=advanced&lang=en

This then gives a search result on EUR-LEX which surfaces the necessary OJ entry according to the criteria specified against that regualtion.

### In the UK
Clearly the OJ journal and page and the URL on EUR-LEX are of no value to future UK legislation URLs. An alternative means of providing the data to the Trade Tariff Service needs to be implemented, as follows:

1. We populate the “OJ” data going into UK regulations as follows:
    * `officialjournal_number` = "1"
    * `officialjournal_page` = "1"
2. Two additional fields, that are not in the EU’s core regulation schema are required:
    * `public_identifier` – the regulation descriptor, as will appear on the Trade Tariff Service 
    * `url` – the URL that is linked to from the regulation / legal base link.
3. These are then combined into the `information_text` field in the XML, separated by pipe characters (`|`):
    `<oub:information.text>Regulation title|Public identifier|https://url</oub.information.text>`

## Identifying regulations
Under EU jurisdiction, the identification of the legal act is composed of four elements:

|     Char(s)    |     Usage                                                                                                                                                                                                                |
|----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     1          |     To   contain the alphabetic regulation type identifier as listed below.                                                                                                                                              |
|     2-3        |     To   contain a 2-digit reference to the year (e.g. 21, 22).                                                                                                                                                          |
|     4-7        |     To   contain a sequential identifier starting at 0000. Ideally this would, where   possible equate to the public identifier of the regulation (e.g. for statutory instrument SI 2012/1312, this would be 1312).                                            |
|     8          |     The suffix: this is used to split regulations logically although they have been published as one piece of legislation (for instance, for supporting different validity periods within the one regulation or allowing the same publication to be used in mutliple regulation groups). The value here is usually “0”, but documents in EU legislation can be very complex, and this digit may extend through the numerical digits.    |

In the tariff database, to translate regulation identifiers into database IDs, it’s necessary to transpose the characters as follows:

![](https://user-images.githubusercontent.com/4951176/100006275-27d35a00-2dc2-11eb-8177-08b7ee9a4a94.png)

The UK and the EU have very different ways of managing legislation, meaning that the way in which the EU has decided to structure its regulation IDs is not suited to the UK: we do not distinguish between regulations, decisions, agreements etc, therefore the prefix convention is less than useful to the UK.

In fact, the only prefix definition that we will carry forward is ‘C’: this is used to denote a draft regulation, i.e. one where the measures do not yet take legal effect. This is the only one of 6 subdivisions of regulations that has actual functional effect: the others are labels only.

The table identifies how the UK will structure its regulation identifiers – please note: this is an internal identifier only. It is not intended to be displayed to members of the public. Thr `public_identifier` field is used to provide a public facing identifier for the regulation. It is critical that every regulation is provided a regulation identifier of exactly 8 digits (not 7 not 9).

|     Prefix    |     Usage                                   |
|---------------|---------------------------------------------|
|     C         |     Draft   regulation                      |
|     P         |     Preferential   Trade Agreement / FTA    |
|     U         |     Unilateral   preferences (GSP)          |
|     S         |     Suspensions   and reliefs               |
|     X         |     Import   and Export control             |
|     N         |     Trade   remedies                        |
|     M         |     MFN                                     |
|     Q         |     Quotas                                  |
|     A         |     Agri   measures                         |

### Example – Trade agreement regulation in 2 parts (P2113720 / P2113721)

This would be referenced with a public identifier of 2021 No. 1372.

|     Char(s)    |     Meaning                                                                   |
|----------------|-------------------------------------------------------------------------------|
|     P          |     Preferential   Trade Agreement / FTA                                      |
|     21         |     from   2021                                                               |
|     1372       |     The   unique identifier of the SI                                         |
|     0          |     Document   part 0 (maybe used for tariff preference measures & quotas)    |

|     Char(s)    |     Meaning                                                   |
|----------------|---------------------------------------------------------------|
|     P          |     Preferential   Trade Agreement / FTA                      |
|     21         |     from   2021                                               |
|     1372       |     The   unique identifier of the SI                         |
|     1          |     Document   part 1 (maybe used for supplementary units)    |

## Draft regulations
Draft regulations are unique, inasmuch as they are ‘live’ but the measures that are associates with them do not take effect – they have no executive power and will not show up as active measures in the border systems or on the trade tariff service

Draft regulations are identified by the prefix ‘C’ – we are continuing to use these draft regulations in the UK tariff because of the special properties that they have.

Draft regulations are especially useful for measures whose start date / legislative underpinning has not yet been decided, but out of expedience, it is necessary to start with measure data entry. If a draft regulation is not used, then any measures created on the Tariff Application will be ‘live’ and visible on the Trade Tariff Service, even if the user needs to move the time forward to see them.

### Approved flag
A regulation can either be “approved” or “not approved”. If a regulation is “not approved”, none of the measures that link to it will be active at the border, regardless of their validity dates. So the “approved” flag is like an on/off switch for all of the measures associated with a regulation.

The use case is that sometimes it is appropriate to prepare and send new policy to border systems in advance before the legislation has been written or formally accepted by Parliament. In these cases, a draft regulation in a “not approved” state can be sent with all of the measures that it creates, and then when the legislation is signed off by Parliament the regulation can be simply updated to be “approved” and all of the measures become live.

(The advantage of doing this over just not sending the measures until it is signed is that allows traders and other users to see what the changes _will be_ when they are signed off by Parliament without any risk that they will accidentally be applied at the border.)

The approved flag is hence not related to the “status” field or the tariff workflow – it is possible to have a “published” regulation that is “not approved”, or a “unpublished” regulation that is “approved”.

The approved flag follows the following rules:

* Only “draft regulations” can be “not approved”. A “draft regulation” is any regulation with an ID that starts with a “C”. Other types of regulations must always be “approved”.
* The approved flag can only be switched from “not approved” to “approved”. Once a regulation has been “approved”, it cannot subsequently be updated to be “not approved”. 