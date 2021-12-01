# Certificates

> Certificates are associated to measures through measure conditions. This term refers to the certificates, licences, and non-paper conditions that are stored in certificate tables and are required to bring goods through customs.

## What certificates are

The certificates tables store all the certificates, licences and other conditions that are referenced through measure conditions to make the import or export of a good conditional on the provision of a document, declaration or exemption.  The ‘certificate’ is usually a physical or digital document (for example a licence or official certificate), but it can also be a non-document condition. A good example of a ‘non-document’ condition is:

`Y037 - Goods exempted from the prohibition – biathlon equipment` 

Here the condition references a property of the good being imported, and not an accompanying document. These rare cases are typically linked to measures using the `measure_condition_code` “Y”.   Refer to [measure conditions](https://uktrade.github.io/tariff-data-manual/documentation/tariff-data-structures/measure-conditions.html#measure-conditions) for more detail.


![image](https://user-images.githubusercontent.com/61055197/93202924-71ad1d80-f74b-11ea-903d-0a4fc11b0b49.png)


###  What certificates are not

A certificate is not a representation of the actual document itself.  The database stores only a certificate code (4-digits) and a description of that code.  

## Structure of certificates and certificate types

### XML Structure

```
<xs:simpleType name="CertificateCode">
    <xs:restriction base="xs:string">
            <xs:length value="3"/>
            <xs:pattern value="[A-Z0-9][A-Z0-9][A-Z0-9]"/>
    </xs:restriction>
</xs:simpleType>
<xs:simpleType name="CertificateTypeCode">
    <xs:restriction base="xs:string">
            <xs:length value="1"/>
            <xs:pattern value="[A-Z0-9]"/>
    </xs:restriction>
</xs:simpleType>
```

Similar to footnotes and additional codes, certificates consist of a type code and then a specific code when joined together form the unique code of the certificate.  For example, the footnote `C656` is constructed of a type code `C` and a specific certificate code `656` – the entire certificate is known as `C656`.
 
Certificate type codes are always 1 digit or character in length from any uppercase alphanumeric character. 
 
Historically, the alphabetical certificate type codes have been used for EU-wide certificates: the numeric certificate type codes are used for national measures.
 
Certificate codes typically use numeric IDs from `001` to `999` and can be reused across multiple certificate type codes. While the schema allows for alphabetical certificate codes, these are rarely used - there are 11 instances of certificate codes using alpha instead of numeric digits.  Certificate codes must be three digits in length.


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

Two of the most frequently used code types are `C` (other certificates) and `Y` (particular provisions) – these are catch-all types for the large proportion of condition needs.

## Business rules

Business rules for certificates can be found in the [system documentation](https://uktrade.github.io/tamato/html/business_rules/certificates.html).