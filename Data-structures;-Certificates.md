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

```sql
SELECT certificate_types.sid AS "Code",
       certificate_types.description AS "Description",
       COUNT(version_group_id) AS "Usage count"
FROM certificates
    INNER JOIN common_tracked_models ON certificates.trackedmodel_ptr_id = common_tracked_models.id
    INNER JOIN certificate_types ON certificates.certificate_type_id = certificate_types.trackedmodel_ptr_id
GROUP BY certificate_types.sid, description
ORDER BY certificate_types.sid
```  

Two of the most used code types are C (other certificates) and Y (particular provisions).

## Validation rules

### Certificates
| Code | Description |
|---|---|
| CE2 | [Uniqueness](Validity-rules;-Uniqueness.md) rule for fields `certificate_type` and `code`. |
| CE4 | [Validity contained](Validity-rules;-Validity-contained.md) rule requiring certificate validity to contain [measure](Data-structures;-Measure.md) validity via associated [measure conditions](Data-structures;-Measure-conditions.md). |
| CE5 | [Deletion while in use](Validity-rules;-Deletion-while-in-use.md) rule for references from a [measure condition](Data-structures;-Measure-conditions.md). |
| CE6 | [Mandatory subrecord](Validity-rules;-Mandatory-subrecord.md) rule for certificate descriptions. |
| CE7 | [Validity contained](Validity-rules;-Validity-contained.md) rule requiring certificate type validity to contain certificate validity. |

### Certificate types
| Code | Description |
|---|---|
| CET1 | [Uniqueness](Validity-rules;-Uniqueness.md) rule for field `certificate_type`. |
| CET2 | [Deletion while in use](Validity-rules;-Deletion-while-in-use.md) rule for references from a certificate. |