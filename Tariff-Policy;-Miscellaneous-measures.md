#  Miscellaneous measures

## SAD guidance and credibility checks

![image](images/sad-guidance.svg)

Supplementary units ensure that traders define the ‘quantity / size’ of their trade in more than just kilogrammes, which is the default. This information is then used for statistical purposes and for credibility checks.

Credibility checks ensure that traders do not submit incorrect declarations, by picking up on frequently made errors and blocking such erroneous declarations.

Surveillance and monitoring is carried out for multiple reasons, such as statistical analysis of trade flows.

## Supplementary units

* There are three measure types which are used to define the additional unit that traders must include on their declaration form, if this is specified in the Tariff.
* These are required to be specified for statistical tracking  purposes and / or to ensure that certain credibility checks are undertaken.
* The following measure types are available:
  * 109 Supplementary unit
  * 110 Supplementary unit (import)
  * 111 Supplementary unit (export)
* 111 has never been used, while the others have been used extensively. 109 is by far the more common of the two, and is used when the unit is to be applied to both imports and exports.
* 110 is applied when the unit is to be applied solely to the import of goods.

![image](https://user-images.githubusercontent.com/61055197/94966989-24280300-04f6-11eb-85c0-926e8e9a028c.png)

### Supplementary units - detail

Supplementary units are non-volatile, unique and simple. Such a measure, of any of the three types, is set up as follows:

![image](https://user-images.githubusercontent.com/61055197/94956032-685dd800-04e3-11eb-9ca3-6f789ab112ac.png)

* The three data items highlighted in yellow above are critical here.
* The duty_expression_ID field has a value of 99, which means that the expression is a supplementary unit
* The measure type ID in the measures table identifies that this is a supplementary unit: it will nearly always be of type 109.
* The measurement_unit_code field in the measure_components table will identify the unit that the trader has to submit on their declaration form – here, NAR means “Number of items”, which also applies to other ‘semantically’ similar units, such as number of head for cattle.
* The measurement_unit_qualifier_code field is almost always null, but may be used to qualify the primary unit (e.g. KGM E)

## Credibility checks

* The EU Commission was not satisfied that the Member States were applying the right quality of checks on the declarations coming into their countries, so they centrally imposed measures to help assure quality – and imposed measures to check on the member states. These are called credibility checks.
* These checks are ‘blocking’ checks, inasmuch as they cause the declaration to be rejected if the check is failed.
* An example of a credibility check measure is measure type 482, which requests that a country’s border system compares the weight of a good against the submitted ‘supplementary unit’, for example number of head of cattle.
* The credibility checks that were created by the European Commission are a tiny subset of what HMRC have created on CHIEF, which performs a large number of checks on data quality within declarations.
* CDS features a large number of data quality rules which have superseded these credibility checks.
