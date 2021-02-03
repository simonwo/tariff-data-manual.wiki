# Quota associations

> A quota association is used to link together one main quota and one or more sub quotas, so that drawing down on one quota will have an impact on another. 

**What are quota associations?**

* A quota association is used as a mechanism in Taric to link together quotas in such a way that the drawing down on that quota by a trader will then have an impact on another.
* The detail of the trade instruments that necessitate and make use of this function are described in detail below.
* The quota association links together two or more quotas’ quota definitions, which are time-bound periods, often of exactly one year, but sometimes shorter.
* The association defines the link between one and only one main quota and one or more sub quotas. These are sometimes referred to respectively as parent and child quotas, though main and sub are the traditional Taric terms.
* There are currently 28 main quotas that are linked to sub quotas via their definitions.

![image](https://user-images.githubusercontent.com/61055197/94258407-b479ad00-ff24-11ea-9b48-e47abe1aa68a.png)

**Where are quota associations used?**

In the EU tariff, there are a number of key product areas where quota associations are used (or potentially could be used if such policy were adopted):

How we choose to adopt these in the UK tariff will depend on the emerging UK trade policy, for example there are a number of quota associations that are:

* part of trade agreements that we are yet to transition or
* have been provisionally written out of the UK equivalent.

These instances are discussed in detail on subsequent pages.

<ins>Live from Day One</ins>

* Lamb, sheep and goat meat (WTO quota)
* Beef (WTO quota)
* Orange juice (Israel)

<ins>Live from Day One in theory</ins>

* Steel (safeguards)*
* Clothing (C. America quota of quotas)**

<ins>Agreements not yet transitioned</ins>

* Bison meat (Canada)
* Eggs and egg albumin (Mexico)

<ins>No longer required</ins>

* Tomatoes (Morocco)

![image](https://user-images.githubusercontent.com/61055197/94258655-11756300-ff25-11ea-896a-b62226ecb8f5.png)

### Key data fields for associations

**Quota associations – key data fields**

The data model, if not the underlying concepts for quota associations, is simple.

![image](https://user-images.githubusercontent.com/61055197/94258844-69ac6500-ff25-11ea-8f39-8233cf4212a3.png)

The key fields are defined in the box surrounded by the red dashed marquee in the diagram above.

* an association links to a single main (parent) quota definition and a single sub (child) definition: these definitions define the quota order number, which is a property of the definition as well as the time extent: the association will last as long as the definitions. In most cases, the definitions of main and sub quota are equally long, however Moroccan tomatoes is the exception: while the complex Moroccan tomato quota will not be carried forward into the UK tariff, it deserves and receives some explanation in this training pack.
* an association then has a relation type, defined below, and a coefficient, also explained below.

**2 relation types: EQ and NM**

There are two relation type values that are used to define quota associations: EQ (equivalent to main quota and NM normal). The two relation types define the two main uses of quota associations.
Quota associations are used:

* to provide the opportunity to spread a quota balance across multiple order numbers and to apply a weighting to the weight or volume of the individual products (relation type EQ). The weighting is defined in the corresponding coefficient field
* to apply a maximum quota volume to subsidiary products (or periods) within a parent group’s volume (relation type NM)
* to allow goods to be traded evenly across multiple in-year definition periods and for balances to be transferred into a future period.

* The TARIC3 IDS Elements guide document (essential reading) describes the possible relation types as per the screen grab to below.

![image](https://user-images.githubusercontent.com/61055197/94259011-b3954b00-ff25-11ea-97e8-fb523a9f6a9d.png)

* These different types were first introduced in 2010. The following rules apply:
  * the value assigned to the coefficient field is always 1.00 where the relation type is “NM”.
  * the values assigned to the coefficient field is always something other than 1.00 where the relation type is “EQ”.
* Therefore, EQ is used to relate quota order numbers where volume or weight is to be interpreted differently via a simple co-efficient.
* NM is used where weight or volume is the same across each related definition, however a maximum weight / volume is applied to specific commodity codes in the sub-quota, or in the case of beef WTO quotas, to allow balance to be shared equitably across an entire year (see below).

### Key examples - Equivalence associations (EQ)

**Sheep and goat meat – WTO quota**

![image](https://user-images.githubusercontent.com/61055197/94262290-294fe580-ff2b-11ea-99ae-b382ca6224fb.png)

* This is the poster boy for quota associations – the most crucial for trade of the remaining associations, given the emotional importance of the commodities involved and the number of countries impacted.
* The details of the trade in sheep and goat meat are set out in the EU’s Regulation 1354 of 2011 and subsequent documents which cover the opening annual WTO Union tariff quotas for sheepmeat and goatmeat – the mechanism is copied into the UK tariff.
* The reason why equivalence associations are used in this set of quotas is that there are three types of products to be traded (each represented by multiple commodities) whose imports are to be treated different, depending on what product they are
* It is considered that 1kg of meat off the bone is to count less than 1kg of meat on the bone when determining quota allocations.
* In the EU, this covers imports from Greenland, Argentina, Australia, Chile, Faroe Islands, Iceland, Norway, New Zealand, Turkey, Uruguay, WTO Member states and Erga Omnes.
* In the UK, additional countries will be added to this list dependent on whether the trade deals with those countries have gone through, e.g. Bosnia-Herzegovina.
* Please be aware also of Chile, where the volumes are shared with a preferential quota.


![image](https://user-images.githubusercontent.com/61055197/94262386-513f4900-ff2b-11ea-886d-f591beebd9f7.png)

* Page 3 of the noted regulation shows the effect and implementation of quota associations (EQ type).
* The red marquee above shows the details of this specific sheep and goat meat quota for New Zealand (the same applies to other countries).
* The EU is allowed to import 228,254 tonnes of meat from New Zealand annually. The notes above the final column are instrumental – “in tonnes of carcase weight equivalent” illustrates there is a calculation to undertake for goods of various different types in order to determine “what constitutes a tonne”.
* In this case bone-in carcases are counted as 1 tonne, boneless mutton / sheep counts as 1.81 tonnes and boneless lamb counts as 1.67 tonnes. These values are reflected in the coefficients on the printed regulation and also in the quota associations table in the database (orange marquee). This setup is echoed with Bison meat (Canada).

![image](https://user-images.githubusercontent.com/61055197/94262245-15a47f00-ff2b-11ea-9ba4-e64ac71b692f.png)

**Preferential beef quotas**

* There are also beef quotas that behave somewhat similarly to the lamb quotas already defined, though not precisely the same – please take care also to note the differences between these quotas and the core WTO beef quotas described later in this document that behave quite differently and use associations for very different purposes.
* The quotas used in the EUs are:
   * 097308 and 097300 (Central America)
   * 097314 and 097315 (Nicaragua)
   * 097209 and 097210 (Peru)
* Using the C. America quotas as an example, the following data is set up – replicated for Nicaragua and Peru, though the Peru commodity codes are more specific:

![image](https://user-images.githubusercontent.com/61055197/94262507-821f7e00-ff2b-11ea-981e-aa584a5d2e71.png)

In summary

This effectively means that every single good imported on these three quotas is treated as being 1.421 times its actual weight – other than convention, it is not clear why the quota volumes were just not set differently in the first place. Each of the underlying regulations features a footnote re: beef products as follows:
“Expressed in carcase weight equivalent as follows: 100 kg of bone-in meat shall be equivalent to 70 kg1 of boneless meat.”

**Eggs from Mexico (TBC)**

* There are two EU main quotas related to egg products currently in place, that utilise an equivalent association to determine the declarable weight of goods, depending on the commodity type.
* The two main quotas  09.1832 and 09.1869, respectively for egg yolks or eggs not in shell and egg albumin, use the equivalence association to calculate egg weights according to the UCC code calculation


![image](https://user-images.githubusercontent.com/61055197/94263815-8d73a900-ff2d-11ea-8045-94838d8fe44b.png)

**Bison from Canada (TBC)**

![image](https://user-images.githubusercontent.com/61055197/94263878-a7ad8700-ff2d-11ea-8584-00f114ea51d7.png)

* The arrangement that the EU has for the importation of bison from Canada is very similar to that used on WTO quotas from multiple countries worldwide
* Please note that, at the time of writing, the Canada (CETA) trade agreement has not been carried over to the UK Tariff and is not imminent.
* The idea is to differentiate between different cuts of meat: those considered of higher value and those considered of lower value
* Quota associations are applied to provide an equivalence for the various product types, as follows: 

![image](https://user-images.githubusercontent.com/61055197/94263871-a3816980-ff2d-11ea-9135-f1e943180cb0.png)

### Key examples - Normal associations (NM)

**Beef WTO quotas**

* There are a number of quotas that have been set up to facilitate the trade in beef products according to the EU’s WTO schedule.
* The primary quota arrangement caters for imports from the following origins:
  * Argentina
  * Australia
  * Canada
  * New Zealand
  * United States of America
  * Uruguay

* The quota is an annual quota split into 4 equal quarters running from:
  * 1st July to 30th September
  * 1st October to 31st December
  * 1st January to 31st March
  * 1st April to 30th June

**Main quota = 09.2201, sub quota = 09.2202 Regulation R0481/12 – Beef (AR, CA, US, UY, AU, NZ)**

COMMISSION IMPLEMENTING REGULATION (EU) No 481/2012 of 7 June 2012 laying down rules for the management of a tariff quota for high-quality beef.

<ins>Article 2 - Management of the tariff quota</ins>

1. The tariff quota shall be managed on a first-come, first- served basis in accordance with Articles 308a and 308b and Article 308c(1) of Regulation (EEC) No 2454/93. No import licences shall be required. 
2. The tariff quota shall be managed as a parent tariff quota under order number 09.2201 with four quarterly sub-tariff quotas under order number 09.2202.  The benefit from the tariff quota can be granted only by applying for order number 09.2202 referring to the sub-tariff quotas. 
3. The drawings on the sub-tariff quotas until 30 September, 31 December and 31 March shall be stopped respectively on the fifth working day of the Commission in November, February and May. Their unused balances shall be added to the quantities for the quarterly sub-tariff quotas starting respectively on 1 October, 1 January and 1 April. No unused balance at the end of a quota year shall be transferred to another quota year. 

<ins>Parent quota order number and definitions</ins>

* Original quota order number 09.2201 was set up from 1st July 2012 with an empty validity end date
* Parent quota 09.2201 set up with definition periods one per year, running from 1st July to 30th June – for some reason this only started in 2015, not 2012.

<ins>Child quota order number and definitions</ins>

* Original child quota order number 09.2202 also set up from 1st July 2012 with an empty validity end date
* 4 definitions per year on 09.2202, running from:
  * 1st July to 30th September
  * 1st October to 31st December
  * 1st January to 31st March
  * 1st April to 30th June

![image](https://user-images.githubusercontent.com/61055197/94264223-39b58f80-ff2e-11ea-946a-6c741dad0845.png)

* There are quota associations between the parent 09.2201 and child 09.2202 quota definitions
* These associations are made on each quota definition with type NM (normal) and coefficient of 1.0000
* The 4 sub-quota definition periods are associated with the single annual parent quota definition (repeated [marketing]-yearly – July to June)
* This year, a total volume of 45000000.00 KGM is assigned to the parent: this is split into 4 equal chunks of 11250000.00 KGM for each sub-quota period

<ins>Main quota definition (parent)</ins>

![image](https://user-images.githubusercontent.com/61055197/94283911-8ce90b80-ff49-11ea-8853-a6a357de4f4a.png)

<ins>Sub quota definitions (child)</ins>

* All measures are set against the sub quota 09.2202
* As per the regulation, the benefit from the tariff quota can be granted only by applying for order number 09.2202 referring to the sub-tariff quotas.
* There are no measures against the parent quota 09.2201.
* The start and end dates of the measures line up with the start and end dates of the quota definitions

**Purpose of beef quota associations**

* The purpose of the beef quota associations is to ensure that any balance left over at the end of a quota definition period is made available to the subsequent definition period within that marketing year.
* For example balance from quarter 1 can be carried forward into quarter 2, from Q2 into Q3 and from Q3 into Q4
* Balance may not be carried forward from year to year however.
* Although it may seem that this function is thematically detached from the nature of the quota association, this is just how the border systems function in response: QAM (HMRC’s border system’s Quota Allocation Module) has been constructed to allow for this specific functionality

![image](https://user-images.githubusercontent.com/61055197/94284216-f701b080-ff49-11ea-97c3-7d1740895d4f.png)

Orange juice from Israel

* The Israel orange juice quota association is designed to limit the import of a certain range of orange juice commodity codes into the EU (and in future the UK). As per the diagram below, taken from the EU’s regulation 1154/2009, main quota 09.1331 is set up to accept a large volume (35,000 tonnes) of all orange juice commodities
* Sub quota 09.1333 is set up to allow a max of 21,280 tonnnes of juice in smaller containers
* Due to the association, when a trader brings in goods against either of the quotas, the main quota is decremented: when the sub quota (small containers) is exhausted, traders may still continue to bring goods in on the main quota, provided they are not the commodities that identify small containers of orange juice.
* This quota is set up with relation type NM (Normal – restrictive to main quota), such that a quantitive limit is applied to the sub quota
* The coefficient is set to 1.00000, meaning that drawing down 1kg on the subquota will also draw down 1kg on the parent with no equivalence calculation.

![image](https://user-images.githubusercontent.com/61055197/94284360-27e1e580-ff4a-11ea-990b-96a223bae37f.png)

![image](https://user-images.githubusercontent.com/61055197/94284407-36c89800-ff4a-11ea-904e-a5c6f0fbad81.png)

**Steel safeguards – most of the world**

</ins>Background to steel safeguards</ins>

* In 2017, POTUS applied a swingeing import duty on steel, aluminium and tin goods coming into the USA from most overseas countries, in an avowed attempt to save the US steel industry from ‘dumping’ of cheap steel from abroad. This duty remains in place to this day.
* The impact on global steel trade has been dramatic – suddenly, all the steel which would have found a buyer on the US market could not be sold, and traders needed to find a buyer. This therefore led to an immediate and hugely distorted over-supply of goods from overseas onto the EU market.
* Therefore the EU introduced similar measures, in the first year a replica of the US charges, but in the second, as it became clear that the balance of trade was complex to introduce, as well as facing into a potential trade dispute from nations that had done no wrong, the EU introduced a complex quota-based system to ensure that the volume of such goods coming into the Union was appropriately balanced.
* This quota system has since become even more nuanced, resulting in the new measures introduced in October 2019, on which the UK will be basing our response.

**Steel safeguards and quota associations**

* The steel safeguards are broken into 28 product categories, of which c. 20 will be carried over into the UK’s safeguard response.
* Categories 1, 13 and 16 are special and require quota associations to ensure that the policy is executed to its fullest.
* Before detailing this, it is worth reiterating how the DIT and HMRC systems connect and how this changes from the current setup with the EU.
* The important piece to note here is that the UK will be allocating its own quotas after EU Exit, and not the EU.
* HMRC has introduced a new system called QAM (Quota Allocation Module) which allocates quota requests on importers’ declarations.
* Any new functionality needs to be coded from scratch in the UK: safeguard quotas are such new functionality: as it stands (Dec 19), CDS is not yet ready to allocate this kind of quota association.

![image](https://user-images.githubusercontent.com/61055197/94284583-7db68d80-ff4a-11ea-93fb-1908764f4cf0.png)

**What’s special about steel safeguards?**

The EU introduced a new concept for steel safeguards that ensures that a maximum volume is assigned to imports from individual countries; i.e. a single country cannot dominate a quota to the exclusion of all others – the purpose is to maintain some kind of equitable trade flow across the globe.

<ins>How does this work?</ins>

* A main quota is set up with a large, globally available volume;
* Multiple sub-quotas are set up with volumes that are a specific percentage of the parent (but in total add up to significantly more that the parent’s total)
* In this real example (EU category 13), imports from no country are allowed to exceed 33.33%; hence the main quota is set up with 100% (141,103,760.00 KGM), and 6 sub-quotas are set up with 33.33% (42,331,128.00 KGM)

![image](https://user-images.githubusercontent.com/61055197/94284870-e30a7e80-ff4a-11ea-9f25-df4474cadbaf.png)

> Safeguard national limits are artificial – they cannot be applied to every single countryThey are applied solely to those countries that are liable to exceed the mandated threshold via a NM-type sub quota association

**UK interpretation of steel safeguards**

The UK is likely to interpret the steel safeguards regulation as follows:

<ins>Category 1 - Non Alloy and Other Alloy Hot Rolled Sheets and Strips</ins> 

* All year round, there will be a limit of 75% max per country limit applied to quotas applied to category 1.
* The expectation is that the EU will be the only bloc that threatens to get near this 75% limit.

<ins>Category 13 - Rebars & Category 16 - Non Alloy and Other Alloy Wire Rod</ins>
 
* The steel safeguard year runs from July 1st to June 30th. The year is typically broken into 4 quarters (July to Sep, Oct to Dec, Jan to Mar, Apr to Jun).
* For these categories, there will be no association of quotas, as the max does not apply, however on quarter 4, Apr to Jun, the ‘global’ quota will be opened up to other large exporters which will have a maximum 30% threshold applied, as per the EU example 2 slides prior to this.
* As previously described, this cannot yet be managed via allocation in QAM, though the solution is in delivery.
* The UK will set up quota associations in the same way as the EU does once the functionality has been delivered.

**C. America quota of quotas**

Quota of quota – clothes from C. America

![image](https://user-images.githubusercontent.com/61055197/94289888-52836c80-ff51-11ea-9675-9973cfeaf43b.png)

* Applicable to Nicaragua and El Salvador, a function known as a ‘quota of quotas’ has been implemented to apply a maximum import volume across multiple quotas.
* The intent is expressed as follows:For the tariff quotas with quota order numbers from 09.7105 to 09.7138, the global yearly quota volume may not exceed the following number of items (pairs) for the respective calendar year.with a table beneath it expressing the maximum overall volume across multiple quotas.
* There are two such quotas of quotas for Nicaragua and a single quota of quota for El Salvador.
* Please note – this requirement is more theoretical than practical: it has not been implemented in the EU tariff since 2015, and although the data appears to be present for 2020, it may yet be removed as unnecessary - i.e. it is understood as a regulatory requirement, however the legislated volumes are never even close to being met, therefore the function is disabled.

![image](https://user-images.githubusercontent.com/61055197/94290009-852d6500-ff51-11ea-9e92-ccb119e1a1e8.png)

* There is a single quota (or quota of quotas) to which a master overall volume is assigned. For 2020, the volumes are 12,687,500 items of clothing from Nicaragua.
* Crucially, this is purely a blanket quota exercising a maximum threshold: there are no commodities applied to the master quota: traders are also not expected to reference 09.7104 on their declarations.
* The quota then has a NM type relationship with the 34 individual quotas that are afforded a threshold by the main quota. On the diagram, there is only one line, but there are 34 individual associations.
* Quota volumes are applied to the individual quotas, as are related commodities.
* For 2020, according to legislation, the sum of the initial quota volumes for the 34 quotas is 28,854,000.00 items (the overall Quota of Quota maximum is c. 43% of this).

**Tomatoes from Morocco & Western Sahara – a little bit special**

* The EU’s COMMISSION IMPLEMENTING REGULATION (EU) No 812/2012 of 12 September 2012 amending Council Regulation (EC) No 747/2001 as regards tariff quotas of the Union for certain agricultural and processed agricultural products originating in Morocco introduced legislation that caused a great deal of complexity with regard to quota associations that has no parallel in the Tariff.
* It has been decided to not carry this over into the UK Tariff, as the complexities of adminstering the quotas are not warranted: the UK’s tomato agriculture is far less vital to the economy than equivalents in Southern Europe, which were served by this policy.
* There are two main features of the Moroccan quotas which are rarely replicated elsewhere:
   * firstly, there are multiple subquotas to a single main quota, described on the screens below
   * secondly, a unique ‘topup’ mechanism exists to feed one quota with balance from another quota, if such a remainder exists
* If that were not complex enough, it also uses the Entry Price System to work out the applicable in quota duties.
* The legislation is documented in detail on the following pages.

**Regulation R0812/12 – Tomatoes (Morocco)**

COMMISSION IMPLEMENTING REGULATION (EU) No 812/2012 of 12 September 2012 amending Council Regulation (EC) No 747/2001 as regards tariff quotas of the Union for certain agricultural and processed agricultural products originating in Morocco

<ins>Article 3a - Special provisions for the tariff quotas for tomatoes originating in Morocco (and later Western Sahara)</ins>

For tomatoes of CN code 0702 00 00 placed into free circulation in every period from 1 October to 31 May (hereinafter “marketing year”), drawings on the monthly tariff quotas laid down in Annex II under order number 09.1104 from 1 October to 31 December and from 1 January to 31 March respectively, shall be stopped each year on 15 January and on the second working day in the Commission following 1 April.

On the following working day in the Commission, the Commission services will determine the unused balance of each of these tariff quotas and will make available that unused balance within the additional tariff quota applicable for that marketing year under the order number 09.1112.

From the dates on which the monthly tariff quotas are stopped, any retroactive drawings from any of the stopped monthly tariff quotas applicable during the months of November, December and January to March, and any returns of unused volumes to any of the stopped monthly tariff quotas shall be made on the additional tariff quota applicable under the order number 09.1112 for that marketing year.

<ins>Master quota order number</ins>

* Quota order number 09.1104 is set up from June 2005 with 8 definition periods running from start of November to end of May (1 month each)

<ins>Parent quota order number and definitions</ins>

* Original quota order number 09.1112 was set up from 1st Nov 2003. This was superseded in the following years but effectively has been live since then with no validity end date
* Parent quota 09.1112 has been set up with definition periods one per year, running for 7 months each from 1st Nov to 31st May ever since 2004.

<ins>Child quota order number and definitions</ins>

* Child quota order number 09.1193 was set up on 1st November 2012 – single record only
* Child order number 09.1193 has 7 order definitions per marketing year (start of Nov to end of May) – these are all monthly, running in these periods:
  * 1st Nov to 30th Nov
  * 1st Dec to 31st Dec
  * 1st Jan to 31st Jan
  * 1st Feb to 28th Feb (or 29th)
  * 1st Mar to 31st Mar
  * 1st Apr to 30th Apr
  * 1st May to 31st May

![image](https://user-images.githubusercontent.com/61055197/94295262-e0168a80-ff58-11ea-9c08-19f59e1dea1d.png)

<ins>Quota associations</ins>

For marketing year 1st Nov 2017 to 31st May 2018 (and replicated thereafter), each of the sub-quota’s definitions (from 09.1193) are associated to the parent definition (09.1112) for that year.

![image](https://user-images.githubusercontent.com/61055197/94296371-a5aded00-ff5a-11ea-81bf-6573a65f83fd.png)

> We will be abandoning this complexity, as the import of tomatoes into the UK is not as emotive or so vital for UK tomato growers’ ability to flourish.
> We will continue to use two quotas, but both without associations, 09.1104 and 09.1193 running for 8 and 7 months respectively with single definition periods (and hence a single quota volume each accessible throughout that entire period)

### Managing quota associations in TAP

[Not yet sure if this will go in a different section so I have omitted this from this page for now - This section is covered in pages 13-19 in the powerpoint]

### Key user needs – quota associations

|    <br>As a …               |    <br>I want to...                                                      |    <br>So that …                                                                                |    <br>MoSCoW         |
|-----------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-----------------------|
|    <br>UK Tariff Manager    |    <br>view a list of all active quota   associations                    |    <br>I can select and decide the next   appropriate actions to be performed.                  |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>create a new quota associations                                   |    <br>I can present it on the system for   future association purposes.                        |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>only view & select future quota   associations                    |    <br>I can’t edit quota associations that   has already been triggered.                       |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>delete a future quota associations                                |    <br>the system will not activate the   associated quota definitions incorrectly.             |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>have a workflow process                                           |    <br>all quota blocking changes can be   validated and approved before being sent to CDS.     |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>have the system validate relevant   business rules accordingly    |    <br>It won’t cause errors when validated in   CDS.                                           |    <br>Should Have    |
|    <br>UK Tariff Manager    |    <br>be able to view all available parent   and child definitions      |    <br>I can create new quota associations   easily and quickly.                                |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>be able to enter/select the correct   relation type values        |    <br>the correct weighting is reflected on   the respective products.                         |    <br>Must Have      |
|    <br>UK Tariff Manager    |    <br>only view quota definitions in the last   2 years                 |    <br>I won’t inundated with too much   information.                                           |    <br>Should Have    |

### Key business rules – quota associations

|    <br>#      |    <br>Rule                                                                                                                                                                                                           |    <br>Notes             |    <br>MoSCoW                                                                                                              |
|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------|----------------------------------------------------------------------------------------------------------------------------|
|    <br>QA1    |    <br>The association between two quota   definitions must be unique.                                                                                                                                                |    <br>Required          |    <br>Must   Have<br>     - This is in order that the sub   quota will only be drawn down once by a trader.               |
|    <br>QA2    |    <br>The sub-quota’s validity period   must be entirely enclosed within the validity period of the main quota.                                                                                                      |    <br>Required          |    <br>Must   Have<br>     -    User will need an active main quota in order for association to be   assigned to it.       |
|    <br>QA3    |    <br>When converted to the measurement   unit of the main quota, the volume of a sub-quota must always be lower than   or equal to the volume of the main quota.                                                    |    <br>Required          |    <br>Must   Have<br>     - The main quota is designed to   have the max volume which will be drawdown-ed by the subs.    |
|    <br>QA4    |    <br>Whenever a sub-quota receives a   coefficient, this has to be a strictly positive decimal number. When it is   not specified a value of 1 is always assumed.                                                   |    <br>Not Required      |    <br>Won’t Have                                                                                                          |
|    <br>QA5    |    <br>Whenever a sub-quota is defined   with the ‘equivalent’ type, it must have the same volume as the ones   associated with the parent quota. Moreover it must be defined with a   coefficient not equal to 1.    |    <br>Required          |    <br>Should   Have<br>     - Only NM can be set to 1. EQ   must be anything but set to 1.                                |
|    <br>QA6    |    <br>Sub-quotas associated with the   same main quota must have the same relation type.                                                                                                                             |    <br>Not   Required    |    <br>Won’t   Have                                                                                                        |

































