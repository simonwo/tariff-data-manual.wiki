# Validity dates

> Tariff elements such as measures and measure descriptions have validity dates, which show when those elements are live.  

The tariff database implements a version control system that specifies which elements of the tariff are live on the border on a given day. Most elements use a pair of **validity dates**: the element is live after the validity start date and before the validity end date.

If the validity end date is blank then the element is live indefinitely. Validity dates can be modified after the initial creation of an element, so an element that initially has a blank end date can be updated to subsequently add one.

Start and end validity dates are inclusive – meaning that the element is live from the beginning of the start date to the end of the end date. An element with the same start and end date is therefore live for 1 day.

## Validity dates on descriptions
Description elements have a requirement that there must always be one live description at any time. For this reason, descriptions do not have end dates and only have start dates. The description is live up until the start date of the next description record. 

## Validity date of measures
There are four ways in which measures can get end dated:

1. Where the measure is given an explicit end date on the measure record itself
2. Where the measure's generating regulation is a base regulation, and the base regulation is end-dated
3. Where the measure's generating regulation is a modification regulation, and the modification regulation is end-dated
4. Where the measure's generating regulation is a modification regulation, and the base regulation that it modifies is end-dated

Numbers 2–4 also have to take account of the "effective end date" which if set should be used over any explicit date. The effective end date is set when other types of regulations are used (abrogation, prorogation, etc).

In the UK tariff, we will not be using regulation end dates and will only ever stop measures by adding end dates explicitly.