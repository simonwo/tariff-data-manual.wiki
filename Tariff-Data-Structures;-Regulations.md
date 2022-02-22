# Measure generating regulations

Every measure entered into the tariff database must be associated with a regulation. 

This is so there's a ‘legal base’ for all tariff and regulatory activity. Without this, measures cannot be traced back to why they were created. 

The need for a regulation is built into the schema for TARIC files. It is a mandatory field for the measure table.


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

Each regulation may have any number of measures associated with it. Every measure is associated with just one measure-generating regulation. 

## Base regulations

A base regulation introduces new tariff and commercial measures. They do not originate from, or depend on, other regulations. Unless they are suspended, base regulations are valid from their entry into force to their end, or they can be open-ended. 

Measures under these regulations have the same validity, unless they are specifically suspended.

## Grouping regulations 

Every base regulation on the system refers to a single regulation group.

Regulation groups categorise regulations according to their purpose. 

Tariff managers must select the correct regulation group. If they select the wrong group, associated measures may not work properly.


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


## Draft regulations
 
Draft regulations are unique in that they're live but the measures that are associated with them do not take effect. They have no executive power and will not show up as active measures in the border systems or in the UK tariff. 
 
Draft regulations are identified by the prefix C.
 
Draft regulations are useful for measures where the start date has not yet been decided but it's necessary to start data entry. 
 
### Sending draft regulations before they're approved
 
Sometimes it is necessary to send new policy to border systems before the legislation has been accepted by Parliament. 
 
In this case, a draft regulation can be sent with a 'not approved' flag. 
 
None of the measures linked to a 'not approved' regulation will be active at the border. 
 
When the legislation is signed off by Parliament the regulation can be given an 'approved' flag. At this point, all the measures become live. 
 
The following 2 rules apply:
 
1. Only draft regulations can be 'not approved'. A draft regulation is any regulation with an ID that starts with C. Other types of regulations must always be 'approved'.
 
2. The approved flag can only be changed from 'not approved' to 'approved'. Once a regulation has been approved, it cannot be changed back. 
