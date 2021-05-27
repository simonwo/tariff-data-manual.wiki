# Certificates

> Certificates are associated to measures through measure conditions. This term refers to the certificates, licences, and non-paper conditions that are stored in certificate tables and are required to bring goods through customs.

## Introduction to certificates

### What are certificates?

The certificates tables store all the certificates, licences and other conditions that are referenced through measure conditions to make the import (or export) of a good conditional on the provision of a document, declaration or similar.  The ‘certificate’ is usually a physical or digital document (for example a licence or official certificate), but it can be a non-paper condition. A good example of the ‘non-document’ condition is:

`Y037 - Goods exempted from the prohibition – biathlon equipment` 

where the condition references a property of the good being imported, and not an accompanying document. These rare cases are typically linked to measures using the `measure_condition_code` “Y”.   Refer to [measure conditions](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/measure-conditions.html#measure-conditions) for more detail.


![image](https://user-images.githubusercontent.com/61055197/93202924-71ad1d80-f74b-11ea-903d-0a4fc11b0b49.png)

###  What certificates are not

A certificate is not a representation of the actual document itself.  The database stores only a certificate code (4-digits) and a description of that code.  

## Structure of certificates and certificate types

![image](https://user-images.githubusercontent.com/61055197/93203326-27786c00-f74c-11ea-8847-7ccfd18f17ca.png)

Similar to footnotes and additional codes, certificates consist of a type code and then a specific code when joined together form the unique code of the certificate.  For example, the footnote `C656` is constructed of a type code `C` and a specific certificate code `656` – the entire certificate is known as `C656`.
 
Certificate type codes are always 1 digit or character in length from any uppercase alphanumeric character. 
 
Historically, the alphabetical certificate type codes have been used for EU-wide certificates: the numeric certificate type codes are used for national measures.
 
Certificate codes typically use numeric IDs from `001` to `999` and can be reused across multiple certificate type codes. While the schema allows for alphabetical certificate codes, these are rarely used - there are 11 instances of certificate codes using alpha instead of numeric digits.  Certificate codes must be three digits in length.


## Overview of existing certificate type codes

|     Code    |     Description    |   
|-|-| 
|     9    |     National   document    |      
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

Two of the most frequently used code types are `C` (other certificates) and `Y` (particular provisions) – these are catch-all types for the large proportion of condition needs.

![image](https://user-images.githubusercontent.com/61055197/93204283-ba65d600-f74d-11ea-8f65-2e344314b41e.png)

### Business rules - certificates

|     ID    |     Description    |     Notes    |
|-|-|-|
|         |     Certificate types    |         |
|     CET1    |     The   type of the certificate must be unique.    |    Low priority - there   will be few requirements to modify certificate types.    |
|     CET2    |     The   certificate type cannot be deleted if it is used in a certificate.    |     Low priority -t here   will be few requirements to modify certificate types.   |
|     CET3    |     The   start date must be less than or equal to the end date.    |     Low priority - there   will be few requirements to modify certificate types.    |
|         |     Certificates    |         |
|     CE1    |     The   referenced certificate type must exist.    |     Medium priority - will be picked from a list, therefore unlikely to fail.    |
|     CE2    |     The   combination of certificate type and certificate code must be unique.    |      High priority.    |
|     CE3    |     The   start date must be less than or equal to the end date.    |      Medium priority.    |
|     CE4    |     If   a certificate is used in a measure condition then the validity period of the certificate must span the validity period of the measure.    |     Medium priority - as with all such things – just do not end-date certificates.    |
|     CE5    |     The certificate cannot be deleted if it is used in a measure condition.    |     Low priority do not delete conditions unless absolutely required.    |
|     CE6    |     At   least one description record is mandatory. The start date of the first description period must be equal to the start date of the certificate. No two   associated description periods for the same certificate and language may have the same start date. The validity period of the certificate must span the validity period of the certificate description.    |     high priority - all   type 2 data sets need at least one description period, and it needs to start.     |
|     CE7    |     The   validity period of the certificate type must span the validity period of the   certificate.    |     Low priority     - just do not end date certificate types.    |


## Certificate types

|     ID    |     Description    |     Notes    |
|-|-|-|
|     CET1    |     The   type of the certificate must be unique.    |    Low priority - there   will be few requirements to modify certificate types.    |
|     CET2    |     The   certificate type cannot be deleted if it is used in a certificate.    |     Low priority -t here   will be few requirements to modify certificate types.   |
|     CET3    |     The   start date must be less than or equal to the end date.    |     Low priority - there   will be few requirements to modify certificate types.    |

## Certificates    

|     ID    |     Description    |     Notes    |
|-|-|-|
|     CE1    |     The   referenced certificate type must exist.    |     Medium priority - will be picked from a list, therefore unlikely to fail.    |
|     CE2    |     The   combination of certificate type and certificate code must be unique.    |      High priority.    |
|     CE3    |     The   start date must be less than or equal to the end date.    |      Medium priority.    |
|     CE4    |     If   a certificate is used in a measure condition then the validity period of the certificate must span the validity period of the measure.    |     Medium priority - as with all such things – just do not end-date certificates.    |
|     CE5    |     The certificate cannot be deleted if it is used in a measure condition.    |     Low priority do not delete conditions unless absolutely required.    |
|     CE6    |     At   least one description record is mandatory. The start date of the first description period must be equal to the start date of the certificate. No two   associated description periods for the same certificate and language may have the same start date. The validity period of the certificate must span the validity period of the certificate description.    |     High priority - all   type 2 data sets need at least one description period, and it needs to start.     |
|     CE7    |     The   validity period of the certificate type must span the validity period of the   certificate.    |     Low priority     - just do not end date certificate types.    |