Every measure entered into the tariff database must be associated with a regulation. 

This is so there's a 'legal base' for all tariff and regulatory activity. Without this, measures cannot be traced back to why they were created. 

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

Measures under these regulations have the same validity, unless they are given explicit, earlier end-dates.

### In the UK Tariff

The UK Tariff from 2021 onwards only uses open-ended base regulations, and always specifies end dates on measures explicitly. It does not use other types of regulations (e.g. modification regulations as found in the EU Tariff).

## Grouping regulations 

Every base regulation refers to a single regulation group. 

Regulation groups categorise regulations according to their purpose. They also control what preference codes will be able to use the measure. If regulations are put into the wrong group, associated measures may not be usable by traders.


| Group | Description                                           |
| ----- | ----------------------------------------------------- |
| CIT   | CITES                                                 |
| DNC   | Third country duties (MFNs)                           |
| DUM   | Trade remedies (Anti-dumping and anti-subsidy duties) |
| FTA   | FTA (preferences and quotas)                          |
| KON   | Non-preferential quotas (WTO, ATQ and safeguards)     |
| MLA   | Import and export restrictions                        |
| PRF   | Preferential duties outside of FTAs                   |
| PRS   | Import and export prohibitions                        |
| SPG   | Generalised system of preferences (GSP)               |
| SUS   | Tariff suspensions and reliefs                        |
| TXC   | Retaliatory and safeguard duties                      |
| UTS   | Supplementary units                                   |
| VAU   | Unit price (SPV), standard import value (SIV)         |



## Draft regulations

Sometimes it is necessary to send new policy to border systems before the legislation has been accepted by Parliament. In this case, a "draft regulation" is used.
 
Draft regulations are identified by the prefix C in their regulation ID.
 
Draft regulations are useful for measures where the start date has not yet been decided but it's necessary to start data entry, or to get measures onto systems whilst legislation is being laid. Typically, draft regulations are replaced at a later date when the legislation has been laid.
 
### Sending draft regulations before they're approved
 
A draft regulation can be sent with a 'not approved' flag. Unapproved draft regulations are unique in that the measures that are associated with them do not take effect. They have no executive power and will not show up as active measures in the border systems or in the UK tariff. 
 
When the legislation is signed off by Parliament the regulation can be given an 'approved' flag. At this point, all the measures become live. 
 
The following 2 rules apply:
 
1. Only draft regulations can be 'not approved'. Other types of regulations must always be 'approved'.
2. The approved flag can only be changed from 'not approved' to 'approved'. Once a regulation has been approved, it cannot be changed back. 
