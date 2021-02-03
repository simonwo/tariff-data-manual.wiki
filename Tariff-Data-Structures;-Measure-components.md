# Measure components 

> Measure components are duties that are applied to tariff measures, not all measures have duties associated with them. 

### Introduction to measure components
* Measure components basically equate to duties applied to tariff measures.
* Not all tariff measures have duties associated with them – for instance measures of type 103, 142 or 143 (third country duty, tariff preference and preferential tariff rate quota) require duties, but for others, e.g. 277 Import prohibition, measure components are not permitted.
* The screen grab to the right shows the duties / measure component column on the UK Trade Tariff service.

![image](https://user-images.githubusercontent.com/61055197/93507608-d0be8e00-f915-11ea-90f7-208e03d30913.png)

**Types of duty**

Broadly speaking, there are three kinds of duties that can be applied to a measure:

* Ad valorem duty, for example 0.00% or 3.60% (a percentage additional duty applied to the import duty of the goods)
* Specific duty, for example 4.200 EUR / KGM or 110.00 EUR / LTR (an import duty that is dependent on the weight / volume of goods being imported and not just the import price)
* Compound duty – a combination of the above ad valorem and compound types, e.g. 3.60% + 110 EUR / LTR

In addition, there are ‘conjunctions’ which join multiple ‘clauses’ within the duty sentence, as follows:

**Min (down to a minimum of …)**
**Max (up to a maximum of …)**

Fourthly, there are duty placeholders that are used to manage Meursing code inserts for complex agri-foods – though this is not a policy that the UK intends to take forward after the implementation period, it is worth bearing this in mind – this is explained in a separate document “Meursing codes”

Finally, there are is a concept called “Supplementary units” which is dealt with in the ”Measurements” document but referenced here.

**Introduction to measure components**
* A measure component is the term used in tariff management to describe the elements that make up a tariff duty.
* The example to the right shows a screen grab of a page from the Trade Tariff Service for ‘white chocolate’
* This is a deliberately extreme example, as the duties applied to the import of white chocolate into the European Union illustrate a number of the concepts behind management of duties and measure components.
* The full duty applicable to the import of white chocolate (1704903000) is as follows:
9.10 % + 45.10 EUR / 100 kg MAX 18.90 % + 16.50 EUR / 100 kg
* This is a ferociously complex duty that is a pair of compound duties joined together by a MAX conjunction
* The next slide illustrates how this is broken into multiple measure components.

![image](https://user-images.githubusercontent.com/61055197/93507687-f055b680-f915-11ea-8856-210c74c209eb.png)

**Breaking down a duty string**

![image](https://user-images.githubusercontent.com/61055197/93507767-124f3900-f916-11ea-994c-21ebb8b2a923.png)

![image](https://user-images.githubusercontent.com/61055197/93507782-17ac8380-f916-11ea-8474-b70e2f2d96c0.png)

graph "Measures" {
  rankdir=LR
  node [shape=box]

  measure1 [label=Measure component]
  measure2 [label=Measure component]
  measure3 [label=Measure component]
  measure4 [label=Measure component]
  
  "Measure" -- measure1
  "Measure" -- measure2
  "Measure" -- measure3
  "Measure" -- measure4
}

**Introduction to duty expressions**

![image](https://user-images.githubusercontent.com/61055197/93519105-b391bb80-f925-11ea-8ce6-31761d89017c.png)

* The table lists all of the possible duty expressions that can be used.
* The duty expression indicates to the border system how to treat the values that are attributed to the other columns in the measure_component table.
* Although there are 32 listed, very few of these are used on a regular basis. The ones that are used regularly are highlighted in yellow.
* Those highlighted in green are massively prevalent right now in the EU tariff, but are expected to fall away in the UK tariff after the implementation period (Meursing codes).
* The numbers of the duty expression IDs are essentially arbitrary, but they imbue meaning that is shared across Taric-based systems.
* They are immutable – we cannot change or append to these and we cannot delete any unless we want to cause significant heartache for the CDS team in HMRC.

**Duty expression sequencing & duality**

![image](https://user-images.githubusercontent.com/61055197/93519438-2c911300-f926-11ea-94d3-e60cb9a3c569.png)

![image](https://user-images.githubusercontent.com/61055197/93519449-3155c700-f926-11ea-9ff6-926aa8f00b63.png)

**Grouping duty expressions**

|     Requirement    |     Use duty expression …    |
|-|-|
|     To   add an ad valorem duty or specific duties …    |     01,   04, 19 and 20    |
|     To   add an ad valorem duty or specific duties after a MAX clause    |     17   and 35    |
|     To   add an ad valorem duty or specific duties after a MIN clause    |     15    |
|     To   add a Meursing placeholder …    |     12,   14, 21, 25, 27 and 29    |
|     To   add a supplementary unit    |     99    |

And that’s pretty much it. It is not up to you to choose which of the grouped duty expressions to use:
* use 01 in all occasions for an ad valorem duty or specific duties …
* unless there is a compound duty, in which case use 01 followed by 04
* etc.

White chocolate’s duty string contains four elements, as per the measure components:

* 9.10 % - a simple ad valorem (duty expression 01)
* 45.10 EUR / 100 kg – a specific duty (duty expression 04)
* MAX 18.90 % - a simple ad valorem (again), introduced by a Max conjunction (duty expression 17)
* 16.50 EUR / 100 kg – a second specific duty (duty expression 19)

On the previous slide, we describe the duty expressions 01, 04 and 19 (and 20) as being functionally identical, however, they display differently – this is solely down to the other values in the table row.

![image](https://user-images.githubusercontent.com/61055197/93520618-aa551e80-f926-11ea-9151-986cdee88d2a.png)

Simply speaking, follow these rules of thumb for standard duty expressions (excluding Meursing and supplementary units):

* if there is a value set in the monetary unit code column, then we are looking at a specific duty; if there is no value in this column then this is an ad valorem duty. This is why the duty expression description is ”% or amount”
* the monetary unit will always be EUR (Euros)
* if the monetary unit is specified, then the measurement unit must also be specified: you cannot have a specific duty that requires the importer to pay €x per … 
* if the measurement unit is specified, you may also apply a qualifier – this is not mandated and is in fact quite uncommon, but is used to specify measurement units such as “kilogramme net weight” or ”kilogramme gross weight” etc.
* The measurement unit qualifiers can only be applied to certain pre-mandated measurement units.

**About measurement units**

![image](https://user-images.githubusercontent.com/61055197/93520800-f56f3180-f926-11ea-9788-82ad0ec18110.png)

* The tables above identify the measurement units that can be used.
* As with many of the Taric objects, there is a lot of historical content that has not been used for some time.
* The yellow highlighted cells are those measurement units that have been used in the past 10 years
* It may be appropriate to hide the less recently used measurement units from tariff managers.
* The IDs of these units are not always especially self-explanatory
* Pay special attention to NAR, which is very commonly used. Presumably, this is a German abbreviation (e.g. Nummer Artikeln), but it means number of items. To confuse even more, on the Trade Tariff Service and on the EU Taric Consultation, this is referred to as “p/s” (which stands for pièces / Stücke (items in FR / DE). Finally number of items is often referred to as “heads”, when referencing livestock, e.g. cattle especially in quotas. You have been warned.

**About measurement unit qualifiers**

![image](https://user-images.githubusercontent.com/61055197/93520975-3d8e5400-f927-11ea-9619-752b32412f5e.png)

* The table to above identifies the measurement unit qualifiers that can be used. Those highlighted in yellow are those that have been used since Jan 2021.
* The table below is used to identify which qualifiers can be used alongside which measurement codes. It’s vital that the TAP interface does not allow any combination of unit and qualifier not specified in the measurements table.

|     Measurement unit    |     Description    |     Measurement unit qualifier    |     Description    |
|-|-|-|-|
|     ASV    |     %vol    |     X    |     Hectolitre    |
|     DTN    |     Hectokilogram    |     E    |     net of drained weight    |
|     DTN    |     Hectokilogram    |     F    |     of common wheat    |
|     DTN    |     Hectokilogram    |     G    |     Gross    |
|     DTN    |     Hectokilogram    |     L    |     of live weight    |
|     DTN    |     Hectokilogram    |     M    |     net of dry matter    |
|     DTN    |     Hectokilogram    |     R    |     of the standard quality    |
|     DTN    |     Hectokilogram    |     S    |     of sugar with a yield in white sugar of 92%    |
|     DTN    |     Hectokilogram    |     Z    |     per 1% by weight of sucrose    |
|     KGM    |     Kilogram    |     A    |     Total alcohol    |
|     KGM    |     Kilogram    |     E    |     net of drained weight    |
|     KGM    |     Kilogram    |     G    |     Gross    |
|     KGM    |     Kilogram    |     P    |     of lactic matter    |
|     KGM    |     Kilogram    |     S    |     of sugar with a yield in white sugar of 92%    |
|     KGM    |     Kilogram    |     T    |     of dry lactic matter    |
|     LTR    |     Litre    |     A    |     Total alcohol    |
|     MTQ    |     Cubic meter    |     C    |     1 000    |
|     NAR    |     Number of items    |     B    |     per flask    |
|     TNE    |     Tonne    |     E    |     net of drained weight    |
|     TNE    |     Tonne    |     I    |     of biodiesel content    |
|     TNE    |     Tonne    |     J    |     of fuel content (usually in form of tallow, stearin, paraffin wax or   other waxes, including the wick)    |
|     TNE    |     Tonne    |     K    |     of bioethanol content    |
|     TNE    |     Tonne    |     M    |     net of dry matter    |
|     TNE    |     Tonne    |     R    |     of the standard quality    |
|     TNE    |     Tonne    |     Z    |     per 1% by weight of sucrose    |



### Managing duties in TAP II 
[may be moved to a different section so have not included it yet]

### Supplementary units
On most occasions, when a trader is declaring their goods for import, they are mandated to declare the weight of their goods in kilogrammes (KGM).

However, there are times where this is not the measurement required – common measurement types might be “number of items” for livestock, volume in litres for liquid items, “number of pairs” for socks etc. (really).

On such an occasion the trader is asked to complete box 41 on the SAD form (below) – the trader must enter the numeric value and the supplementary unit, e.g. 247 items (NAR) or 15,000 litres of pure alcohol (LPA).

![image](https://user-images.githubusercontent.com/61055197/93506235-e763e580-f913-11ea-9fe2-3313da065e65.png)

The supplementary units are the same measurement units as described previously in this document. They are set up in the Tariff as follows – they are measures like any other:

Step 1 – create a measure of type 109 or 110

* use 109 typically as this is a x-purpose measure type used for both imports and exports
* type 110 is used solely for imports
* there is also a type 111 for exports: it is never used 

Step 2 – create a measure component

* use 99 as the duty expression ID
* set the measurement unit code field to whichever measurement unit is to be used
* you may also set a measurement qualifier unit, however this is extremely rare.


**Measure component data structures**

![image](https://user-images.githubusercontent.com/61055197/93506190-d4511580-f913-11ea-878a-924132f86482.png)

### Measure condition components
![image](https://user-images.githubusercontent.com/61055197/93506182-cf8c6180-f913-11ea-8a06-49b983015b3d.png)

Measure conditions may be attached to conditions instead of to measures themselves.
It is important that one does not double up and apply measure condition components AND measure components - this will break the business processing rules of Taric and fail to load on CDS.
The data structures concerning measure condition components are almost identical to those for measure components – the only real difference being that they are attached to the condition and not the measure itself.

### Key business processing rules

|     #    |     Description    |     Notes    |
|-|-|-|
|     ME40    |     If the flag "duty expression" on measure type is   "mandatory" then at least one measure component or measure   condition component record must be specified.    If the flag is set "not permitted" then no measure component or   measure condition component must exist.    Measure components and measure condition components are mutually exclusive. A   measure can have either components or condition components (if the ‘duty   expression’ flag is ‘mandatory’ or ‘optional’) but not both.    |     Required     This describes the fact that measures of certain types   MUST have components (duties) assigned to them, whereas others must not.     Please note the sub-clause also – if the value of the   field “Component applicable” is set to 1 (Mandatory) on a measure type, then   when the measure is created, there must be either measure components or   measure condition components assigned to the measure, but not both. CDS will   generate errors if either of these conditions are not met.    |
|     ME41    |     The referenced duty expression must exist.    |     Required     There is a specified list of duty expressions that can be   used in TAP / CDS. We must not use any duty expressions that are not valid.    |
|     ME42    |     The validity period of the duty expression must span the   validity period of the measure.    |     Required     There are a number of duty expressions that are no longer   valid – they have been end dated (in 1996 and 2016 primarily). We must not   use these.    |
|     ME43    |     The same duty expression can only be used once with the   same measure.    |     Required     Even if an expression that (in English) reads the same needs   to be used more than once in a measure, we must use a different expression   ID, never the same one twice.    |
|     ME45    |     If the flag "amount" on duty expression is   "mandatory" then an amount must be specified. If the flag is set   "not permitted" then no amount may be entered.    |     Required     The three possible values for this field on the   duty_expressions table are:     0 - Permitted     1 - Mandatory     2 - Not permitted     These values must be observed – By the way, we should not   allows users to modify the data associated with duty expressions, as the   knock on impact will be too significant.    |
|     #    |     Description    |     Notes    |
|     ME46    |     If the flag "monetary unit" on duty expression   is "mandatory" then a monetary unit must be specified. If the flag   is set "not permitted" then no monetary unit may be entered.    |     Required     The three possible values for this field on the   duty_expressions table are:     0 - Permitted     1 - Mandatory     2 - Not permitted     These values must be observed – As above, we should not   allows users to modify the data associated with duty expressions.    |
|     ME47    |     If the flag "measurement unit" on duty   expression is "mandatory" then a measurement unit must be   specified. If the flag is set "not permitted" then no measurement   unit may be entered.    |     Required     The three possible values for this field on the   duty_expressions table are:     0 - Permitted     1 - Mandatory     2 - Not permitted     These values must be observed – As above, we should not   allows users to modify the data associated with duty expressions.    |
|     ME48    |     The referenced monetary unit must exist.    |     Debatable     Although this is a required rule, we will use GBP or   EUR as the currency unit – likely GBP – it will simply be a matter of setting   up the currency unit once only; the validation check may be unnecessary    |
|     ME49    |     The validity period of the referenced monetary unit must   span the validity period of the measure.    |     Debatable     As above    |
|     ME50    |     The combination measurement unit + measurement unit   qualifier must exist.    |     Required     The relationship between a measurement_unit and any   qualifer that can be used against that measurement unit is defined in the   table “measurements” – this needs to be observed fully or CDS will generate   an error. Measurements have start and end dates against them, and these also   need to be observed.    |
|     ME51    |     The validity period of the measurement unit must span the   validity period of the measure.    |     Required     Measurement units have start dates end dates – we need   to observe these start and end dates in the creation of measures. We are not   offering a tool to manage measurement units in the first instance.    |
|     ME52    |     The validity period of the measurement unit qualifier must   span the validity period of the measure.    |     Required     Measurement unit qualifiers have start dates end dates   – we need to observe these start and end dates in the creation of measures.   We are not offering a tool to manage qualifiers in the first instance.    |
|     #    |     Description    |     Notes    |
|     ME53    |     The referenced measure condition must exist.    |     Required     All measure condition components are referenced back to   the measure_condition that engenders them and not the measure itself.    |
|     ME54    |     The validity period of the referenced measure condition   must span the validity period of the measure.    |     Not required - disregard     As far as we can see, this is an erroneous business   rule: the measure condition table does not have a start and end date field.   The condition adopts the start and end dates of the parent measure.   Similarly, there are no start and end dates associated with a measure   condition component (or for that matter a measure component). They all adopt   the date constraints of the parent measure.    |
|     ME55    |     A measure condition refers to a measure condition or to a   condition + certificate or to a condition + amount specifications.    |     Disregard     This has been written so vaguely that there are no   rules to be gleaned from it    |
|     ME60    |     The referenced monetary unit must exist.    |     Required      Conditions are put in place to respond either to the   provision of some sort of document / license or to respond to a minimum   threshold import price – if the latter then there is a requirement to specify   a valid monetary unit, which is always likely to be GBP.    |
|     ME61    |     The validity period of the referenced monetary unit must   span the validity period of the measure.    |     Required - debatable     The unit will always be GBP or EUR – all we need to do   is to ensure that the units are not end-dated    |
|     #    |     Description    |     Notes    |
|     ME105    |     The referenced duty expression must exist.    |     Required     Notes as per measure components    |
|     ME106    |     The VP of the duty expression must span the VP of the   measure.    |     Required     Notes as per measure components    |
|     ME108    |     The same duty expression can only be used once within   condition components of the same condition of the same measure. (i.e. it can   be re-used in other conditions, no matter what condition type, of the same   measure)    |     Required     Notes as per measure components    |
|     ME109    |     If the flag 'amount' on duty expression is 'mandatory'   then an amount must be specified. If the flag is set to 'not permitted' then   no amount may be entered.    |     Required     Notes as per measure components    |
|     ME110    |     If the flag 'monetary unit' on duty expression is   'mandatory' then a monetary unit must be specified. If the flag is set to   'not permitted' then no monetary unit may be entered.    |     Required     Notes as per measure components    |
|     ME111    |     If the flag 'measurement unit' on duty expression is   'mandatory' then a measurement unit must be specified. If the flag is set to   'not permitted' then no measurement unit may be entered.    |     Required     Notes as per measure components    |