# Quota associations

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

_Live from Day One_

* Lamb, sheep and goat meat (WTO quota)
* Beef (WTO quota)
* Orange juice (Israel)

_Live from Day One in theory_

* Steel (safeguards)*
* Clothing (C. America quota of quotas)**

_Agreements not yet transitioned_

* Bison meat (Canada)
* Eggs and egg albumin (Mexico)

_No longer required_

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
* The red marquee to the left shows the details of this specific sheep and goat meat quota for New Zealand (the same applies to other countries).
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

**Article 2 - Management of the tariff quota **

1. The tariff quota shall be managed on a first-come, first- served basis in accordance with Articles 308a and 308b and Article 308c(1) of Regulation (EEC) No 2454/93. No import licences shall be required. 
2. The tariff quota shall be managed as a parent tariff quota under order number 09.2201 with four quarterly sub-tariff quotas under order number 09.2202.  The benefit from the tariff quota can be granted only by applying for order number 09.2202 referring to the sub-tariff quotas. 
3. The drawings on the sub-tariff quotas until 30 September, 31 December and 31 March shall be stopped respectively on the fifth working day of the Commission in November, February and May. Their unused balances shall be added to the quantities for the quarterly sub-tariff quotas starting respectively on 1 October, 1 January and 1 April. No unused balance at the end of a quota year shall be transferred to another quota year. 

**Parent quota order number and definitions**

* Original quota order number 09.2201 was set up from 1st July 2012 with an empty validity end date
* Parent quota 09.2201 set up with definition periods one per year, running from 1st July to 30th June – for some reason this only started in 2015, not 2012.

**Child quota order number and definitions**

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

Main quota definition (parent)

<ins>Sub quota definitions (child)</ins>

All measures are set against the sub quota 09.2202
As per the regulation, the benefit from the tariff quota can be granted only by applying for order number 09.2202 referring to the sub-tariff quotas.
There are no measures against the parent quota 09.2201.
The start and end dates of the measures line up with the start and end dates of the quota definitions

