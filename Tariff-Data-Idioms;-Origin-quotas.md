Origin quotas are preferential quotas that relax the rules of origin for a commodity up to a specified import volume. A certificate condition is often attached to the quota for this purpose, and the rate is the same as the non-quota preference. They are sometimes called _derogations_.

## Example of an origin quota

In the [EU-South Korea trade agreement](https://eur-lex.europa.eu/LexUriServ/LexUriServ.do?uri=OJ:L:2011:127:1344:1414:EN:PDF), there is a rule of origin:

| HS heading | Description of product | Working or processing, carried out on non-originating materials, which confers originating status |
|:-:|:-:|:-:|
| 2402 | Cigars, cheroots, cigarillos and ciga­rettes, of tobacco or of tobacco substitutes | Manufacture in which at least 70% by weight of the unmanufactured tobacco or tobacco refuse of heading 2401 used is originating |

And there is also an origin quota:

| HS heading | Description of product | Working or processing, carried out on non-originating materials, which confers originating status | Annual quota for exports from Korea into the EU |
|:-:|:-:|:-:|:-:|
| 2402 20 | Cigarettes containing tobacco | Manufacture from materials of any heading, except that of the product | Annual quota of 250 Metric tons |

## Anatomy of an origin quota

```dot
graph g {
rankdir=LR
node [shape=box]

Quota [rank=0]
Quota -- QuotaDefinition
Measure1 -- Quota
Measure2 -- Quota
Measure1 -- Commodity1
Measure2 -- Commodity2
Measure1 -- Certificate
Measure2 -- Certificate

Certificate [label=<Certificate<BR/><FONT POINT-SIZE="12.0">Type: U (Proof of origin)</FONT>>]
Measure1 [label=<Measure<BR/><FONT POINT-SIZE="12.0">Type: Pref. quota</FONT>>]
Measure2 [label=<Measure<BR/><FONT POINT-SIZE="12.0">Type: Pref. quota</FONT>>]
Commodity1 [label="Commodity"]
Commodity2 [label="Commodity"]
}
```

An origin quota is composed of a quota associated with a number of commodities via measures. The measures each have measure conditions that require the use of a certificate.