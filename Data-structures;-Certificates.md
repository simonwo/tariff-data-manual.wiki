# Certificates

##  What certificates are

The import of some goods is conditional. It is only allowed if certain conditions are met. 

Some conditions need specific information to be provided. This may include a physical or digital copy of:

* an official certificate
* a licence
* a declaration
* an exemption

Some conditions may ask for a 'non-paper condition'. This means a condition must be met, but the condition is not related to an accompanying document. 

'Non-paper conditions' are rare. They are usually linked to measures using the measure condition code 'Y'. 

The following example shows the import control conditions for the commodity code 0101210000.

<img width="926" alt="Import conditions - CITES - commodity code 0101210000" src="https://user-images.githubusercontent.com/82160410/153037775-7ebf2508-ce2f-4046-8795-a176f0a81657.png">


Read more about [measure conditions](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/measure-conditions.html#measure-conditions).


## How certificates are structured 

Like footnotes and additional codes, certificates consist of the following:
a type code 
a specific certificate code 
When joined together these form the unique code of the certificate. 

For example, the footnote C656 is made up of type code C and a specific certificate code 656.

### Type codes

Type codes are always one uppercase letter or number in length. 

Historically, the alphabetical certificate type codes were used for EU-wide certificates. The numeric certificate type codes were used for national measures.

### Specific certificate codes

Certificate codes must be 3 digits in length.

Certificate codes use numeric IDs from 001 to 999. These can be re-used with many type codes. 

## Certificate type codes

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

Two of the most used code types are C (other certificates) and Y (particular provisions).

## Business rules

Read the business rules for certificates in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/certificates.html).