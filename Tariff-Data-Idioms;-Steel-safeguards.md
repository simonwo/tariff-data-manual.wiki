Instances where the policy team will need to manually modify the tariff when the quotas are done.
Policy team might need help.
Matt has a process for this – Training manual Policy 07 steel safeguards, slide 13.

Steel safeguards aim to prevent dumping of steel-based products by placing a cap on the volume of steel that can be imported. The cap is fine-grained and is controlled on a quarterly basis.

A safeguard set-up is made up of a punitive duty that applies to all imports and then a quota that can override that duty for a set quarterly import volume. Once the quota is exhausted, the punitive duty applies and the import of steel products is strongly abated.

The override behaviour is not possible using the regular tariff rules and preference codes have to be used to allow the override to happen. 

## Categories

Products to which safeguards are applied are split into several categories. 

| Number | Products                                                   | Post-exhaustion quotas |
|--------|------------------------------------------------------------|------------------------|
| 1      | Non Alloy and Other Alloy Hot Rolled Sheets and Strips     | Individual             |
| 2      | Non Alloy and Other Alloy Cold Rolled Sheets               | Shared                 |
| 4A     | Metallic Coated Sheets                                     | Shared                 |
| 4B     | Metallic Coated Sheets                                     | Individual             |
| 5      | Organic Coated Sheets                                      | None                   |
| 6      | Tin Mill Products                                          | Shared                 |
| 7      | Non Alloy and Other Alloy Quarto Plates                    | Shared                 |
| 12     | Non Alloy and Other Alloy Merchant Bars and Light Sections | Shared                 |
| 13     | Rebars                                                     | Shared                 |
| 14     | Stainless Bars and Light Sections                          | Shared                 |
| 15     | Stainless Wire Rod                                         | Shared                 |
| 16     | Non Alloy and Other Alloy Wire Rod                         | None                   |
| 17     | Angles Shapes and Sections of Iron or Non Alloy Steel      | Shared                 |
| 19     | Railway Material                                           | Shared                 |
| 20     | Gas Pipes                                                  | None                   |
| 21     | Hollow Sections                                            | Shared                 |
| 25A    | Large Welded Tubes                                         | Shared                 |
| 25B    | Large Welded Tubes                                         | Shared                 |
| 26     | Other Welded Pipes                                         | Shared                 |
| 27     | Non Alloy and Other Alloy Cold Finished Bars               | None                   |
| 28     | Non Alloy Wire                                             | Shared                 |

One quota then applies for each category for each quarter such that all the products in that category draw down from the same volume.

For each product in a category therefore receives one measure for the safeguard and then another measure for that category's quota.


## Geography

Not all countries are subject to measures – certain developing countries are exempt. The group "Countries subject to safeguard measures (5050)" therefore does not include them.

There is also a list of countries that are exempt only for certain categories:

| Category | Brazil | China | India | Saudi Arabia | Thailand | Turkey | Ukraine | UAE | Vietnam |
|---------:|:------:|:-----:|:-----:|:------------:|:--------:|:------:|:-------:|:---:|:-------:|
|     1    |        |       |       |              |          |    X   |         |     |         |
|     2    |    X   |       |   X   |              |          |        |    X    |     |    X    |
|    4A    |        |       |   X   |              |          |    X   |         |     |         |
|    4B    |        |   X   |   X   |              |          |    X   |         |     |         |
|     5    |        |       |       |              |          |        |         |     |         |
|     6    |        |   X   |       |              |          |        |         |     |         |
|     7    |    X   |       |       |              |          |        |    X    |     |         |
|    12    |        |   X   |       |              |          |    X   |         |     |         |
|    13    |        |       |       |              |          |    X   |    X    |     |         |
|    14    |        |       |   X   |              |          |        |         |     |         |
|    15    |        |       |       |              |          |        |         |     |         |
|    16    |        |       |       |              |          |        |         |     |         |
|    17    |        |       |       |              |          |        |         |     |         |
|    19    |        |       |       |              |          |        |         |     |         |
|    20    |        |       |   X   |              |          |    X   |         |  X  |         |
|    21    |        |       |       |              |          |    X   |         |  X  |         |
|    25A   |        |       |       |       X      |          |        |         |     |         |
|    25B   |        |       |       |              |          |    X   |         |     |         |
|    26    |        |   X   |   X   |              |          |    X   |         |  X  |         |
|    27    |        |   X   |       |              |          |    X   |         |     |         |
|    28    |        |   X   |       |              |     X    |    X   |         |     |         |

Where the country has an "X" then it **is subject** to safeguards in that category. Where the country has a blank then it **is exempt** from safeguards in that category.

Some of the big exporters in each category get quotas of their own. As well as there being a quota for "all countries" there can also be separate quotas for individual geographies. These big exporters are therefore exempt from the all countries quota.

## Quarterly behaviour

Safeguard quotas are defined on a quarterly basis, with "quarter 1" being from July–August and the next quarters continuing from there.

The same quota order numbers are used across each quarter but the volume is refreshed, apart from in quarter 4 which has special behaviour:

* Quotas for specific countries retain their quota order number in Q4 (so these quota order numbers are used all year).
* Quotas for "all countries" get a new quota order number in Q4 because of the exhaustion mechanism below.

### Post-exhaustion

When the quota for a specific country is exhausted in Q4, a "post-exhaustion" quota opens which uses a completely separate quota order number. The country may shares this post-exhaustion quota with the other countries listed specifically apart from in categories 1 and 4B where it will have a post-exhaustion quota of its own.

The "post-exhaustion" quota is linked to the "all countries" quota for Q4 and can draw down from the all countries volume. The maximum volume they can draw may be capped at some percentage of the all countries volume (but this cap does not mean they are entitled to that volume).

For example, if the all countries volume has an initial volume of 1,000 tonnes, the post-exhaustion quota can be given a volume of 700 tonnes so that it only has 70% of the volume available. If all the other countries have used 400 tonnes then there will only be 600 tonnes left in the shared quota despite the volume of the country-specific post-exhaustion quota being 700 tonnes. The country would therefore only be able to use a maximum of 600 tonnes.

The "post-exhaustion" mechanism isn't used for categories 5, 16, 20 and 27 - once the country-specific quotas are used there is no further volume available.

### Volume carry-over

Any remaining volume left in quota pots in Q3 is automatically added on to quota volumes in Q4 (this is handled by downstream border systems and so doesn't require changes to tariff data).


## Data anatomy
This diagram shows a slightly simplified example of a commodity that is subject to steel safeguards. The key features of this example hypothetical category are:

* India is exempt from the category – and is therefore excluded from both the safeguard measure and quota.
* Turkey is a big exporter – it receives its own quota and is exempt from the "all countries" quota.
* There is only one commodity – bigger categories will have more than one and all will link to the same quotas.

The quota definitions are not shown but would as discussed span a single quarter of the year. The measures are valid for as long as the same quota order number is in use – for categories where a different quota number is used for Q4, they would be valid from Q1 to Q3. The safeguard measure does not have an end date.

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

### Quarter 4 quotas set-up

This diagram shows the way in which Q4 post-exhaustion quotas are associated with all country quotas, with quarter 3 on the left provided for reference.

![steel_safeguards](https://user-images.githubusercontent.com/4951176/122451567-38d2fb00-cfa0-11eb-93ad-511c4155a447.png)