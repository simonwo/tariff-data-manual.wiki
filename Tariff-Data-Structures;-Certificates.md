# Certificates

> Certificates are associated to measures via measure conditions, this term refers to the certificates, licenses, and non-paper conditions that are stored in certificate tables and are required to bring goods through customs.

### Introduction to certificates

**What are certificates?**

The certificates tables in TARIC-based applications store all of the certificates, licences and other conditions that are referenced via measure conditions in order to make the import (or export) of a good conditional on the provision of some entity.

The sole purpose of certificates in this system is to associate them to measures via measure conditions – on their own, they no value and are not exposed to traders via any other means.

This entity is usually a physical or digital document of some description (e.g. a license or official certificate), but it may also be a non-paper condition - the term “certificate” to label the table is definitely more constrictive than the actual subject matter.

A good example of the ‘non-document’ condition is “Y037 - Goods exempted from the prohibition – biathlon equipment’ where the condition references a property of the good being imported, and not an accompanying document.

These oddities are typically linked to measures using the measure_condition_code “Y”. Please read the instruction guide on measure conditions for a detailed insight.

![image](https://user-images.githubusercontent.com/61055197/93202924-71ad1d80-f74b-11ea-903d-0a4fc11b0b49.png)

**What certificates are not**

* A certificate is not a representation of the actual document itself
* Our database stores only a certificate code (4 digits) and a description of that code
* There is no instruction on where to find that document (if the certificate represents an actual document), there is no link to a URL nor guidance on how to complete the certificate
* This could be construed as a flaw in the public-facing aspect of the certification model.
* There is a feeling of ‘so what’ when confronted with the need for a certificate – the interaction may favour traders that know certification inside out and the regulations that underpin it, but for entryists, the concept can be bewildering
* DIT may consider extending the model to allow more information than just a code and basic description to be stored against the certificate, bearing in mind that the majority of such documents or other entities would likely be owned by Defra or on occasion HMRC

**Structure of certificates & certificate types**

![image](https://user-images.githubusercontent.com/61055197/93203326-27786c00-f74c-11ea-8847-7ccfd18f17ca.png)

* Much like footnotes and additional codes, certificates are made up of a type code and then a specific code, which, when concatenated, form the unique code of the certificate.
* For example, the footnote C656 is constructed of a type code (C) and a specific certificate code (656) – the entire certificate is known as C656.
* Certificate type codes are always 1 digit in length and can be any alphanumeric character (upper case). Historically the alphabetical certificate type codes have been used for EU-wide certificates: the numeric certificate type codes are used for national measures.
* Certificate codes typically use numeric IDs, running from 001 to 999 can be reused across multiple certificate type codes. While the schema also allows for alphabetical certificate codes, these are rarely used: there are 11 instances of certificate codes using alpha instead of numeric digits.
* Certificate codes must be 3 digits in length.

**Overview of existing certificate type codes**

|     Code    |     Description    |     Measure count    |
|-|-|-|
|     9    |     National   Document    |     3694    |
|     A    |     Certificate   of authenticity    |     26180    |
|     C    |     Other   certificates    |     70129    |
|     D    |     Anti-dumping/countervailing   document    |     47982    |
|     E    |     Export   certificate/licence/document from country of origin    |     2220    |
|     H    |     HANDI,   LOOMS certificate    |     1048    |
|     I    |     Surveillance   certificate/licence/ document issued by one of the Member States    |     4648    |
|     K    |     Tariff   quota    |     988    |
|     L    |     Import   certificate/licence/document    |     62408    |
|     N    |     UN/EDIFACT   certificates    |     18877    |
|     P    |     Ingredients    |     4935    |
|     R    |     Export   refunds    |     791    |
|     U    |     Proofs   of origin    |     37088    |
|     X    |     Export   licence    |     25051    |
|     Y    |     Particular   provisions    |     112304    |
|     Z    |     More   certificates    |     18886    |

* The table lists all of the certificate code types and their frequency of use on measures in the existing tariff (since the beginning of time).
* Those that are greyed out have not been used in the last 5 years.
* The certificate type codes are somewhat meaningless – as you can see, two of the most frequently used code types are C (Other certificates) and Y (Particular provisions) – these are catch-alls for the large proportion of condition needs.

**Use of certificate code types since 2015**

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

Just because there are a lot of instances of applications of certificates to measure conditions does not mean there is an abundance of certificates

In this period since 2015, 36k+ D (Anti-dumping) type certificates have been used, but this entails the application of just 7 unique certificates.

**Who owns certificates?**

* It is anticipated that there will be numerous owners for certificates across government: Defra, the RPA, ECJU, Trade Remedies Authority for example
* In the lead-up to the previous three abortive No Deal EU Exits, the question of migrating certification to a standard that differed from the EU’s was not mentioned – all certification would have remained exactly as-is, for two reasons:
 - this was the best way to prevent additional ‘accidental’ friction at the border
 - the expertise and knowledge in government to make informed changes to certification was not there
* After the implementation period, the expectation is that standards will diverge to a degree and therefore certification will also diverge, however for Jan 1st 2021, the expectation (that needs to be tested) is that the EU certification will be carried forward as-is.
* Please see the document on data migration for more information.


Managing certificate types in TAP
[may be moved to a different section so I have not included this section]

### User needs - certificates

|     As a …    |     I want …    |     So that …    |     Notes / MoSCoW    |
|-|-|-|-|
|     Tariff   Manager    |     to   create a new certificate type    |     I   can associate certificates of a given nature with that certificate type    |     Could   Have     See   screen designs, however certificate types are quite low priority - there will   be virtually no change in this area    |
|     Tariff   Manager    |     to   create a new certificate type    |     I   can change the description and end date of a certificate type    |     Could   Have     As   above, this may not be a priority due to small volume of change    |
|     Tariff   Manager    |     to   delete a certificate type    |     I   can declutter the certificate type interface or correct errors    |     Won’t   Have     Very   low priority – there should be no need to delete certificate types    |
|     Tariff   Manager    |     to   create a new certificate    |     I   can apply the certificate, license, document or other conditions to one or   measures to enforce restrictive measures    |     Must   Have     Likely   to be a fair degree of certificate creation in the first instance, then fewer   than a handful per year (in all probability)    |
|     Tariff   Manager    |     to   edit a certificate    |     I   can modify the end date or start date    |     Should   Have     Descriptions   handled separately: end-dating is never necessary!    |
|     Tariff   Manager    |     to   delete a certificate    |     I   can declutter the certificate interface or correct errors    |     Won’t   Have     Very   low priority – there should be no need to delete certificates    |
|     Tariff   Manager    |     to   edit a certificate description    |     I   can ensure that the certificate is displayed correctly to public and border   agents    |     Must   Have     Likely   to be a lot of editing of descriptions, though for accountability, creating   new descriptions is preferable    |
|     Tariff   Manager    |     to   create a new certificate description    |     I   can ensure that the certificate is displayed correctly to public and border   agents    |     Must   Have     For   accountability, creating new descriptions is preferable    |
|     Tariff   Manager    |     to   assign certificates to measure (conditions)    |     I   can operationalise restrictive measures according to   the law    |     Must   Have    |
|     Tariff   Manager    |     to   unassign certificates to measure (conditions)    |     I   can operationalise restrictive measures according to the law    |     Must   Have    |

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