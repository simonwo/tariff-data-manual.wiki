# Footnotes

> Footnotes are used to give more information about measures. 

## Introduction to footnotes

### Structure of footnotes and footnote types

Similar to certificates and additional codes, footnotes consist of a type and a specific ID that make up the unique ID of the footnote.
For example, the footnote CD491 is constructed of a type (CD) and a specific footnote ID (491) - the entire footnote is known as CD491.
The numeric IDs from 001 to 999 can be reused across multiple footnote type IDs.  Footnote IDs may be either 3 or 5 digits long. 
Footnote type IDs are either two alphabetical characters (that were set by EU) or two numeric characters set by the UK.

```
<xs:simpleType name="FootnoteId">
  <xs:restriction base="xs:string">
    <xs:pattern value="[0-9]{5}|[0-9]{3}"/>
  </xs:restriction>
</xs:simpleType>
<xs:simpleType name="FootnoteTypeId">
  <xs:restriction base="xs:string">
    <xs:pattern value="[A-Z]{2}|[A-Z]{3}"/>
  </xs:restriction>
</xs:simpleType>
```

### Overview of existing footnote types

|     ID    |     Description    |
|-|-|
|     01    |     UK   tax type, to distinguish which applies by tax type when several Excise   measures on commodity    |
|     03    |     UK   VAT rate, to distinguish which applies when multiple rates on same commodity    |
|     04    |     UK footnotes_oplog on   prohibitions and restrictions    |
|     CA    |     Additional   nomenclature - CADD    |
|     CD    |     Conditions    |
|     CG    |     Cultural   goods    |
|     DU    |     Dual   use goods    |
|     EU    |     End   use    |
|     IS    |     Invasive   alien species    |
|     MG    |     Military   goods and technologies    |
|     MH    |     Meursing   table    |
|     MX    |     Export   refund measure    |
|     NC    |     Combined   Nomenclature    |
|     NM    |     CN   measure    |
|     NX    |     Export   Refund Nomenclature    |
|     OZ    |     Ozone-depleting   substances    |
|     PB    |     Publication    |
|     PN    |     See   annex    |
|     TM    |     Taric   Measure    |
|     TN    |     Taric   Nomenclature    |
|     TP    |     Dynamic   footnote    |
|     TR    |     Torture   and repression    |



### Footnote type application codes

|     Application code    |     Description    |     Applies to     |     Notes    |
|-|-|-|-|
|     1    |     CN   nomenclature    |     Commodity   codes    |     •These   two application codes are both used for footnote types that are to be linked   to commodity codes (goods nomenclatures).     •The   difference is that application code 1 limits the use of the footnote such   that it can only be applied to commodity codes where the first 8 digits are   significant (i.e. ends in “00”).     •The   footnote types associated with application code 2 can be assigned to any   commodity code (the Taric nomenclature label references the full use of all   10-digits in Taric).     •There   is no clear reason to ever create a footnote that can only be applied to   commodity codes with 8 significant digits.    |
|     2    |     TARIC   nomenclature    |     Commodity   codes    |  |
|     3    |     Export   refund nomenclature    |     ERNs    |     •ERNs   are historical - ignore    |
|     4    |     Wine   reference nomenclature    |     n/a    |     •Wine   references are historical - ignore    |
|     5    |     Additional   codes    |     Additional   codes    |     •While   it is feasible that footnotes could be assigned to additional codes, there is   no value, as there is no public way to display them    |
|     6    |     CN   measures    |     Measures    |     •These   two types share a similarity with the description of the nomenclature   application codes above.     •While   they are both applied to measures, only footnotes of application code type   ‘7’ can be applied to any measures, regardless of the tier in the code   hierarchy to which the measure is assigned     •There   is no clear reason to ever create a footnote that can only be applied to   measures with 8-digit commodity codes.    |
|     7    |     Other   measures    |     Measures    |  |
|     8    |     Meursing   Heading    |     Meursing   headings    |     •Meursing   codes are / will be historical - ignore    |
|     9    |     Dynamic   footnote    |     n/a    |     •While   it is tempting to look at the dynamic footnote type and imagine that it can   be applied to any of the different data objects with impunity, and that may   have been the intention initially, it is pointed to note that the EU has only   ever created one type with this application code (TP – Dynamic footnote) and   the last time is was used was in 2015 – it is an answer to a question that   has not been posed, and should not be used.    |




|     FOOTNOTE TYPE ID    |     DESCRIPTION    |     APPLICATION CODE    |
|-|-|-|
|     FC    |     Footnote   to be applied to goods classification    |     2   (commodities)    |
|     FM    |     Footnote   to be applied to measures    |     7   (measures)    |
|     JG    |     Footnote   applicable specifically to Jersey / Guernsey    |     7   (measures)    |

* Our proposal is to simplify the identification of footnotes, by in the future using only 2 footnote types for the majority of entities and to extend to 5-digits for footnote IDs.
* The only exception could be in areas of specific interest, such as Dual Use Goods (which use the footnote type ID DU), though the preference should be for a clean slate – all footnotes use type FM for measures and type FC for commodities.

## Linking tables for footnotes

* The following is a list of all of the tables that are used to link footnotes to other entities in the Tariff database:
  * footnote_association_additional_codes_oplog
  * footnote_association_erns_oplog
  * footnote_association_goods_nomenclatures_oplog
  * footnote_association_measures_oplog
  * footnote_association_meursing_headings_oplog
* Those that are greyed out are of no interest, as there is no business requirement to link to them
* The other two are important
* Interestiung point to note here is that 

![image](https://user-images.githubusercontent.com/61055197/93206655-a91ec880-f751-11ea-9693-5c2a66642bc2.png)




### Key business rules - footnotes
|     #    |  |     Rule    |     Notes    |  |  |  |
|-|-|-|-|-|-|-|
|     FOT1    |  |     The type of the footnote must be unique.    |     Required – High priority    |  |  |  |
|     FOT2    |  |     The footnote type cannot be deleted if it is used in a   footnote.    |     Required – Low priority     Deletes are rarely required    |  |  |  |
|     FOT3    |  |     The start date must be less than or equal to the end date.    |     Required – Medium priority     End date should not be set    |  |  |  |
|     FO1    |  |     The referenced footnote type must exist.    |     Required – High priority     As the footnote type is selected from a dropdown, this   should not go wrong    |  |  |  |
|     FO2    |  |     The combination footnote type and code must be unique.    |     Required – High priority    |  |  |  |
|     FO3    |  |     The start date must be less than or equal to the end date.    |     Required – High priority    |  |  |  |
|     FO4    |  |     At least one description record is mandatory. The start   date of the first description period must be equal to the start date of the   footnote. No two associated description periods may have the same start date.   The start date must be less than or equal to the end date of the footnote.    |     Required – High priority    As a ‘type 2’ data object where the description can change over time, the   footnote descriptions object cannot exist without at least 1 description   record & equivalent period record that starts on the same day as the   footnote record.    |  |  |  |
|     FO5    |  |     When a footnote is used in a measure the validity period   of the footnote must span the validity period of the measure.    |     Required – High priority    End date for footnote is normally left open-ended.     |  |  |  |
|     FO6    |  |     When a footnote is used in a goods nomenclature the   validity period of the footnote must span the validity period of the   association with the goods nomenclature.    |     Required – High priority    End date for footnote is normally left open-ended.     |  |  |  |
|     FO7    |  |     When a footnote is used in an Export refund nomenclature   code the validity period of the footnote must span the validity period of the   association with the Export refund code.    |     Won’t Have    The use of Export Refund has been removed until further notice.     |  |  |  |
|     FO9    |  |     When a footnote is used in an Additional code the validity   period of the footnote must span the validity period of the association with   the Additional code.    |     Won’t Have    No footnotes on additional codes    |  |  |  |
|     FO10    |  |     When a footnote is used in a Meursing Table heading the   validity period of the footnote must span the validity period of the   association with the Meursing heading.    |     Won’t Have    No footnotes on Meursing / Meursing likely to be dropped    |  |  |  |
|     FO17    |  |     The validity period of the footnote type must span the   validity period of the footnote.    |     Required – Medium priority     End date on footnotes and footnote types should not be set    |  |  |  |
|      Delete   a footnote    |  |  |  |  |  |   |
|     FO11    |     When a footnote is used in a measure then the footnote may   not be deleted.    |  |  |     Required    |     Should Have    |   |
|     FO12    |     When a footnote is used in a goods nomenclature then the   footnote may not be deleted.    |  |  |     Required    |     Should Have    |   |
|     FO13    |     When a footnote is used in an Export Refund code then the   footnote may not be deleted.    |  |  |     Not required    |     Won’t Have    - The use of Export Refund Code has been removed until further notice.     |   |
|     FO15    |     When a footnote is used in an additional code then the   footnote may not be deleted.    |  |  |     Not required    |     Won’t Have    |   |
|     FO16    |     When a footnote is used in a Meursing Table heading then   the footnote may not be deleted.    |  |  |     Not required    |     Won’t Have    - The use of Meursing table has been removed until further notice.     |   |