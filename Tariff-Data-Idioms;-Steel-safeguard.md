Steel safeguards aim to prevent dumping of steel-based products by placing a cap on the volume of steel that can be imported. The cap is fine-grained and is controlled on a quarterly basis.

A safeguard set-up is made up of:

* a punitive duty that applies to all imports, 
* a quota that can override that duty for a set quarterly import volume.

Once the quota is exhausted, the punitive duty applies and the import of steel products is strongly abated. There are normally multiple quotas – one for "all countries" and then more for individual countries who are big exporters in that category.

The override behaviour is not possible using the regular tariff rules and preference codes have to be used to allow the override to happen. 

Significant changes were made to the regime in Q1 2021 and a number of categories are no longer subject to safeguard. The old information which applied pre-Q1 2021 is shown on the [old version of this page](https://github.com/uktrade/tariff-data-manual/wiki/Tariff-Data-Idioms;-Steel-safeguard/c6ae2552fba7522c3e2f41ff4b15c53fe8600e7e).

## Categories

Products to which safeguards are applied are split into several categories.

| Number | Products                                                   |
|--------|------------------------------------------------------------|
| 1      | Non Alloy and Other Alloy Hot Rolled Sheets and Strips     |
| 2      | Non Alloy and Other Alloy Cold Rolled Sheets               |
| 4A     | Metallic Coated Sheets                                     |
| 5      | Organic Coated Sheets                                      |
| 13     | Rebars                                                     |
| 20     | Gas Pipes                                                  |
| 21     | Hollow Sections                                            |
| 25A    | Large Welded Tubes                                         |
| 25B    | Large Welded Tubes                                         |
| 26     | Other Welded Pipes                                         |

One quota then applies for each category for each quarter such that all the products in that category draw down from the same volume.

For each product in a category therefore receives one measure for the safeguard and then another measure for that category's quota.


## Geography

Not all countries are subject to measures – certain developing countries are exempt. The group ["Countries subject to safeguard measures (5050)"](https://www.trade-tariff.service.gov.uk/geographical_areas/5050) therefore does not include them.

There is also a list of countries that are exempt only for certain categories:

| Category | Brazil | China | India | Indonesia | Malaysia | Saudi Arabia | Thailand | Turkey | Ukraine | UAE | Vietnam |
|---------:|:------:|:-----:|:-----:|:---------:|:--------:|:------------:|:--------:|:------:|:-------:|:---:|:-------:|
|     1    |        |       |       |           |          |              |          |    X   |         |     |         |
|     2    |    X   |       |   X   |           |          |              |          |        |    X    |     |    X    |
|    4A    |        |       |   X   |           |          |              |          |    X   |         |     |         |
|     5    |        |       |       |           |          |              |          |        |         |     |         |
|    13    |        |       |       |           |          |              |          |    X   |    X    |     |         |
|    20    |        |       |   X   |           |          |              |          |    X   |         |  X  |         |
|    21    |        |       |       |           |          |              |          |    X   |         |  X  |         |
|    25A   |        |       |       |     X     |    X     |       X      |          |        |         |     |         |
|    25B   |        |       |       |           |          |              |          |    X   |         |     |         |
|    26    |        |   X   |   X   |           |          |              |          |    X   |         |  X  |         |

Where the country has an "X" then it **is subject** to safeguards in that category. Where the country has a blank then it **is exempt** from safeguards in that category.

Some of the big exporters in each category get quotas of their own. As well as there being a quota for "all countries" there can also be separate quotas for individual geographies. These big exporters are therefore exempt from the all countries quota.

## Quarterly behaviour

Safeguard quotas are defined on a quarterly basis, with "quarter 1" being from July–August and the next quarters continuing from there.

The same quota order numbers are used across each quarter but the volume is refreshed.

### Post-exhaustion

When the quota for a specific country is exhausted in Q4, the country is added to the "all countries" quota for Q4 and can draw down from the "all countries" volume. There is no maximum volume they can draw out of the remaining balance. 

There is no mechanism in the tariff to express the fact that a country should be added to a quota in response to another quota exhausting – and this is hence handled on a case-by-case basis manually.

### Volume carry-over

Any remaining volume left in quota pots in Q3 is automatically added on to quota volumes in Q4 (this is handled by downstream border systems and so doesn't require changes to tariff data).


## Data anatomy
This diagram shows a slightly simplified example of a commodity that is subject to steel safeguards. The key features of this example hypothetical category are:

* India is exempt from the category – and is therefore excluded from both the safeguard measure and quota.
* Turkey is a big exporter – it receives its own quota and is exempt from the "all countries" quota.
* There is only one commodity – bigger categories will have more than one and all will link to the same quotas.

The quota definitions are not shown but would as discussed span a single quarter of the year. The measures are valid for as long as the same quota order number is in use. The safeguard measure does not have an end date.

```dot
graph "Steel safeguard anatomy" {
    rankdir=LR
    node [shape=box, family=Arial]

    QuotaSpecific [label=<Quota<BR/><FONT POINT-SIZE="12.0">Origin: Turkey (TR)</FONT>>];
    QuotaAll [label=<Quota<BR/><FONT POINT-SIZE="12.0">Origin: Countries subject to safeguards (5050)</FONT>>];
    MeasureSpecific [label=<Measure<BR/><FONT POINT-SIZE="12.0">Type: Non-preferential quota (122)<BR/>Origin: Turkey (TR)</FONT>>];
    MeasureAll [label=<Measure<BR/><FONT POINT-SIZE="12.0">Type: Non-preferential quota (122)<BR/>Origin: Countries subject to safeguards (5050)<BR/>Exclusion: Turkey (TR), India (IN)</FONT>>];
    SafeguardMeasure [label=<Measure<BR/><FONT POINT-SIZE="12.0">Type: Additional duties (safeguard) (696)<BR/>Origin: Countries subject to safeguards (5050)<BR/>Exclusion: India (IN)<BR/>Amount: 25.00%</FONT>>];
    Commodity;
    SafeguardRegulation [label=<Regulation<BR/><FONT POINT-SIZE="12.0">Group: Safeguard (TXC)</FONT>>];
    QuotaRegulation [label=<Regulation<BR/><FONT POINT-SIZE="12.0">Group: Non-preferential quotas (KON)</FONT>>];
 
    Commodity -- MeasureAll;
    Commodity -- MeasureSpecific;
    Commodity -- SafeguardMeasure;
    QuotaAll -- MeasureAll;
    QuotaSpecific -- MeasureSpecific;
    SafeguardMeasure -- SafeguardRegulation;
    MeasureAll -- QuotaRegulation;
    MeasureSpecific -- QuotaRegulation;
    
    {rank=max; Commodity;}
}
```