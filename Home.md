# GS1 Source Data Aggregator
## Introduction
### GS1 Source Standard
The aim of the GS1 Business-to-Consumer Trusted Source of Data (TSD) framework is to support the communication of authentic and accurate product data by brand owners to consumers/shoppers, retailers, internet applications, and government using internet and mobile devices. The vision of the TSD framework is that:
* Brand owners can share relevant product information easily, thus building trust with consumers. 
* Internet Applications can ensure they are delivering authentic data.
* Consumers can feel confident that the digital product information they access is accurate, no matter how or where they shop.
In the envisioned solution, Internet Applications will interface with Data Aggregators to obtain trusted data regarding products identified with GS1 Identification Keys (namely, the Global Trade Item Number). Each Data Aggregator will draw upon a variety of sources for this data, including the GS1 Global Data Synchronization Network (GDSN). Brand owners supply trusted data to the Data Aggregators through GDSN or other means.

The following business benefits are expected to be realized from the TSD framework:
* Consumers have accurate information (up-to-date, right product, consumer trust/confidence). 
* Consumers are prevented from getting no information, inaccurate information or maliciously falsified information on a product.
* Consumers have relevant information, tailored to their preferences (profile) if needed.
* Brands have an easy way to provide content, either by themselves or in cooperation with certified third parties.
* Solution providers have an easy way to access content and show that it has been brand-authorized.

The Trusted Source of Data framework is based upon an architecture having the following relationships between networked computer systems:

[[images/TSD_Framework.png]]

This architecture includes the following components:
* Internet Application (one or more): An application or service that is available to consumers via an Internet-based platform (desktop or mobile), and which queries a Data Aggregator to obtain product information
* Data Aggregator (one or more): A service that gathers or maintains data regarding products, and makes this data available to Internet Applications. Each Data Aggregator is not expected to have data for all products, but instead interacts with peer Data Aggregators as necessary to create a federated system.
* Global Index (one): A service that a Data Aggregator uses to identify peer Data Aggregators who have data about a given product, in the case where the first Data Aggregator does not itself have data about that product. Logically, there is one Global Index that serves all aggregators in the TSD framework; physically, this may be implemented by multiple services that are federated. 
* Data Pool (one or more): A data pool in the GS1 Global Data Synchronization Network. A Data Pool is the primary source of data that a Data Aggregator draws from.

The implementation of any given component is out of scope for this standard. This standard only defines the interfaces to which certain components must conform in order to participate in the TSD framework. The scope of this standard is to define the following interfaces:
* Aggregator-Aggregator Query Interface (AAQI): The interface through which one Data Aggregator queries another for data about a specified product (or products).
* Aggregator-Index Query Interface (AIQI): The interface through which a Data Aggregator queries the Global Index to obtain references to other Data Aggregators who may have data about a specified product (or products).
* Aggregator-Index Maintenance Interface (AIMI): The interface through which a Data Aggregator interacts with the Global Index to add, change, correct, or delete index entries that reference the Data Aggregator.
