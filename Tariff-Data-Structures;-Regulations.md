# Measure generating regulations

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

## Regulations in the UK

We use `base_regulation tables`. 

A base regulation introduces new tariff and commercial measures. They do not originate from, or depend on other regulations. Base regulations, unless suspended, are valid from their entry into force to their end, or they can be open-ended. Measures under these regulations have the same validity, unless they are specifically suspended.



## Regulation groups

Every base regulation on the system references a single regulation group. 

The regulation group represents a way of categorising regulations according to their purpose: it is much more than just a neat way of grouping regulations together: the groups mean something and if the tariff manager selects the wrong group, then the associated measures may not behave in the expected way.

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


## Linking to regulations

The process of ‘ratifying’ a piece of legislation differs depending on the type of legislation involved. The majority of regulations that will impact the usage of the UK tariff are published as secondary legislation (statutory instruments or SIs). This applies to the setting of the MFN duties, managing annual quotas, trade agreements etc.

The only real outlier is with Trade Remedies anti-dumping (AD) and anti-subsidy (AS) regulation – these are typically published as Taxation Notices (tertiary legislation).

Using Taxation Notices instead of SIs makes a difference to the naming convention but also the timing. An SI can take months to go from 1st reading in the House of Commons through to execution – depending on whether it is an [affirmative or negative procedure](https://www.parliament.uk/about/how/laws/secondary-legislation/statutory-instruments-commons/), whereas a public notice that underpins AS/AD duties can be decided overnight on the say-so of the Secretary of State. In practice the tariff management team are likely to receive ~1 week notice for implementing anti-subsidy and anti-dumping duties.

There is an additional point to bear in mind with the types of regulations. Most regulations will eventually lodge somewhere on legislation.gov.uk, whereas public notices will be published as flat HTML pages on gov.uk.

This is important when defining the URL where the original document can be found (online), linked to from the UK Trade Tariff Service.


## Draft regulations

Draft regulations are unique, inasmuch as they are ‘live’ but the measures that are associates with them do not take effect – they have no executive power and will not show up as active measures in the border systems or on the trade tariff service

Draft regulations are identified by the prefix ‘C’.

Draft regulations are especially useful for measures whose start date / legislative underpinning has not yet been decided, but out of expedience, it is necessary to start with measure data entry. If a draft regulation is not used, then any measures created on the Tariff Application will be ‘live’ and visible on the Trade Tariff Service, even if the user needs to move the time forward to see them.

### Approved flag

A regulation can either be “approved” or “not approved”. If a regulation is “not approved”, none of the measures that link to it will be active at the border, regardless of their validity dates. So the “approved” flag is like an on/off switch for all of the measures associated with a regulation.

The use case is that sometimes it is appropriate to prepare and send new policy to border systems in advance before the legislation has been written or formally accepted by Parliament. In these cases, a draft regulation in a “not approved” state can be sent with all of the measures that it creates, and then when the legislation is signed off by Parliament the regulation can be simply updated to be “approved” and all of the measures become live.

(The advantage of doing this over just not sending the measures until it is signed is that allows traders and other users to see what the changes _will be_ when they are signed off by Parliament without any risk that they will accidentally be applied at the border.)

The approved flag is hence not related to the “status” field or the tariff workflow – it is possible to have a “published” regulation that is “not approved”, or a “unpublished” regulation that is “approved”.

The approved flag follows the following rules:

* Only “draft regulations” can be “not approved”. A “draft regulation” is any regulation with an ID that starts with a “C”. Other types of regulations must always be “approved”.
* The approved flag can only be switched from “not approved” to “approved”. Once a regulation has been “approved”, it cannot subsequently be updated to be “not approved”. 