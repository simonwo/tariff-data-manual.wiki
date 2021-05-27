# Certificates

> Certificates are associated to measures through measure conditions. This term refers to the certificates, licences, and non-paper conditions that are stored in certificate tables and are required to bring goods through customs.

## Introduction to certificates

### What are certificates?

The certificates tables store all the certificates, licences and other conditions that are referenced through measure conditions to make the import (or export) of a good conditional on the provision of a document, declaration or similar.
The ‘certificate’ is usually a physical or digital document (for example a licence or official certificate), but can be a non-paper condition. A good example of the ‘non-document’ condition is:

‘Y037 - Goods exempted from the prohibition – biathlon equipment’ 

where the condition references a property of the good being imported, and not an accompanying document. These rare cases are typically linked to measures using the measure_condition_code “Y”.   Refer to [measure conditions](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/measure-conditions.html#measure-conditions) for more detail.


![image](https://user-images.githubusercontent.com/61055197/93202924-71ad1d80-f74b-11ea-903d-0a4fc11b0b49.png)

###  What certificates are not

A certificate is not a representation of the actual document itself.  The database stores only a certificate code (4 digits) and a description of that code.  

## Structure of certificates and certificate types

![image](https://user-images.githubusercontent.com/61055197/93203326-27786c00-f74c-11ea-8847-7ccfd18f17ca.png)

* Much like footnotes and additional codes, certificates are made up of a type code and then a specific code, which, when concatenated, form the unique code of the certificate.
* For example, the footnote C656 is constructed of a type code (C) and a specific certificate code (656) – the entire certificate is known as C656.
* Certificate type codes are always 1 digit in length and can be any alphanumeric character (upper case). Historically the alphabetical certificate type codes have been used for EU-wide certificates: the numeric certificate type codes are used for national measures.
* Certificate codes typically use numeric IDs, running from 001 to 999 can be reused across multiple certificate type codes. While the schema also allows for alphabetical certificate codes, these are rarely used: there are 11 instances of certificate codes using alpha instead of numeric digits.
* Certificate codes must be 3 digits in length.

## Overview of existing certificate type codes

|     Code    |     Description    |   
|-|-| 
|     9    |     National   Document    |      
|     A    |     Certificate of authenticity    |     
|     C    |     Other   certificates    |    
|     D    |     Anti-dumping, countervailing   document    |   
|     E    |     Export   certificate, licence or document from country of origin    |    
|     H    |     HANDI,   LOOMS certificate    |     
|     I    |     Surveillance   certificate, licence or document issued by one of the Member States    |    
|     K    |     Tariff   quota    |    
|     L    |     Import   certificate, licence or document    |    
|     N    |     UN/EDIFACT   certificates    |     
|     P    |     Ingredients    |   
|     R    |     Export   refunds    |     
|     U    |     Proofs   of origin    |    
|     X    |     Export   licence    |     
|     Y    |     Particular   provisions    |     
|     Z    |     More   certificates    |     

Two of the most frequently used code types are C (other certificates) and Y (particular provisions) – these are catch-alls for the large proportion of condition needs.

 The table lists all of the certificate code types and their frequency of use on measures in the existing tariff (since the beginning of time).
* Those that are greyed out have not been used in the last 5 years.
* The certificate type codes are somewhat meaningless – as you can see, two of the most frequently used code types are C (Other certificates) and Y (Particular provisions) – these are catch-alls for the large proportion of condition needs.

## Use of certificate code types since 2015

|     2015    |     31    |     707    |     1,693    |     3,290    |     1    |         |     988    |     843    |     583    |     54    |     1,820    |     10,010    |
|-|-|-|-|-|-|-|-|-|-|-|-|-|
|     2016    |     39    |     710    |     10,608    |     4,365    |     6    |     46    |     800    |     884    |     574    |     182    |     8,806    |     27,020    |
|     2017    |     1,862    |     922    |     6,699    |     11,177    |     46    |     24    |     375    |     3,399    |     3,436    |     343    |     19,911    |     48,194    |
|     2018    |     580    |     715    |     994    |     11,488    |     10    |     55    |     37    |     967    |     1,073    |     195    |     3,786    |     19,900    |
|     2019    |     768    |     710    |     5,854    |     6,355    |     37    |     73    |     27    |     4,200    |     888    |     1,271    |     10,508    |     30,691    |
|     2020    |         |     710    |     525    |     174    |     93    |         |     2    |     992    |     840    |     8    |     1,520    |     4,864    |
|     2021    |         |     204    |         |         |         |         |         |     38    |         |         |     8    |     250    |
|     Grand   Total    |     3,280    |     4,678    |     26,373    |     36,849    |     193    |     198    |     2,229    |     11,323    |     7,394    |     2,053    |     46,359    |     140,929    |

![image](https://user-images.githubusercontent.com/61055197/93204283-ba65d600-f74d-11ea-8f65-2e344314b41e.png)

 

 


 
 

### Business rules - certificates

|     ID    |     Description    |     Notes    |
|-|-|-|
|         |     Certificate types    |         |
|     CET1    |     The   type of the certificate must be unique.    |     Required – low priority     There   will be few requirements to modify certificate types    |
|     CET2    |     The   certificate type cannot be deleted if it is used in a certificate.    |     Required – low priority     There   will be few requirements to modify certificate types    |
|     CET3    |     The   start date must be less than or equal to the end date.    |     Required – low priority     There   will be few requirements to modify certificate types    |
|         |     Certificates    |         |
|     CE1    |     The   referenced certificate type must exist.    |     Required – medium priority     Will   be picked from a list, therefore unlikely to fail.    |
|     CE2    |     The   combination certificate type and certificate code must be unique.    |     Required – high priority    |
|     CE3    |     The   start date must be less than or equal to the end date.    |     Required – medium priority    |
|     CE4    |     If   a certificate is used in a measure condition then the validity period of the   certificate must span the validity period of the measure.    |     Required – medium priority     As   with all such things – just do not end-date certificates    |
|     CE5    |     The   certificate cannot be deleted if it is used in a measure condition.    |     Required – low priority     Do   not delete conditions unless absolutely required    |
|     CE6    |     At   least one description record is mandatory. The start date of the first   description period must be equal to the start date of the certificate. No two   associated description periods for the same certificate and language may have   the same start date. The validity period of the certificate must span the   validity period of the certificate description.    |     Required – high priority     All   type 2 data sets need at least one description period, and it needs to start     |
|     CE7    |     The   validity period of the certificate type must span the validity period of the   certificate.    |     Required – low priority     Just   do not end date certificate types    |