# GS1 Source Data Aggregator
========================================
Table of Contents
--------
 * [Introduction](#introduction)
   * [GS1 Source Standard](#gs1-source-standard)
   * [Implementation](#implementation)
 * [User Guide](#user-guide)
   * [Server Installation](#server-installation)
   * [Configure Data Aggregator Properties](#configure-data-aggregator-properties)
   * [Establish Trust with peer Data Aggregators](#establish-trust-with-peer-data-aggregators)
   * [Query Data](#query-data)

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
* **_Internet Application (one or more)_**: An application or service that is available to consumers via an Internet-based platform (desktop or mobile), and which queries a Data Aggregator to obtain product information
* **_Data Aggregator (one or more)_**: A service that gathers or maintains data regarding products, and makes this data available to Internet Applications. Each Data Aggregator is not expected to have data for all products, but instead interacts with peer Data Aggregators as necessary to create a federated system.
* **_Global Index (one)_**: A service that a Data Aggregator uses to identify peer Data Aggregators who have data about a given product, in the case where the first Data Aggregator does not itself have data about that product. Logically, there is one Global Index that serves all aggregators in the TSD framework; physically, this may be implemented by multiple services that are federated. 
* **_Data Pool (one or more)_**: A data pool in the GS1 Global Data Synchronization Network. A Data Pool is the primary source of data that a Data Aggregator draws from.

The implementation of any given component is out of scope for this standard. This standard only defines the interfaces to which certain components must conform in order to participate in the TSD framework. The scope of this standard is to define the following interfaces:
* **_Aggregator-Aggregator Query Interface (AAQI)_**: The interface through which one Data Aggregator queries another for data about a specified product (or products).
* **_Aggregator-Index Query Interface (AIQI)_**: The interface through which a Data Aggregator queries the Global Index to obtain references to other Data Aggregators who may have data about a specified product (or products).
* **_Aggregator-Index Maintenance Interface (AIMI)_**: The interface through which a Data Aggregator interacts with the Global Index to add, change, correct, or delete index entries that reference the Data Aggregator.

### Implementation
GS1 Source Data Aggregator is implemented based on MongoDB. The architecture is in below:
[[images/DataAggregator_v2_1.png]]

## User Guide
### Server Installation

**Prerequisites**
 * JVM
 * Tomcat
 * MongoDB

**Steps**
 * Download Data Aggregator web archive file (.war) and keystore file (.keystore)
 * Copy Data Aggregator web archive file (.war) to Tomcat directory ‘webapps’
 * Modify server.xml file in Tomcat directory ‘conf’
   * 8443 port connection configure
    * Copy below text to 8443 port connection configuration and set keystoreFile (file route)
    * `<Connector port="8443" protocol="HTTP/1.1" SSLEnabled="true" maxThreads="150" scheme="https" secure="true"                keystoreFile="/var/lib/tomcat7/.keystore" keystorePass="changeit"                clientAuth="false" sslProtocol="TLS" ciphers="TLS_RSA_WITH_AES_128_CBC_SHA" />`
[[images/conf_server.PNG]]
 * Start Tomcat

### Configure Data Aggregator Properties

Modify /WEB-INF/classes/aggregator.properties file.
 * AAQI
   * clientGLN (Global Location Number) of Data Aggregator
 * AIQI
   * ONS Query IP address
 * AIMI
   * ONS Update IP address
   * ONS Login information (username and password)
 * MongoDB Configuration
   * DB name
    * IP address and port number
 * Data Aggregator URL
 * TLS Connection
   * Keystore file route and password
 * Current Data Version

### Establish Trust with peer Data Aggregators

Data Aggregators should establish trust with peer Data Aggregators for AAQI. They use symmetric key exchange.
 * K_A->B: The symmetric key that Data Aggregator A uses to authenticate its identity to Data Aggregator B in the request and vice versa in the response. (client A -> server B)
 * Data Aggregator A and Data Aggregator B have to maintain K_A->B.
 * Client Data Aggregator finds symmetric key using service URL of server Data Aggregator.
 * Server Data Aggregator finds symmetric key using client GLN of client Data Aggregator.
 * Data Aggregator A should have K_A->B as ClientKeyType in collection ‘clientKeys’.
[[images/clientKeys.png]]
 * Data Aggregator B should have K_A->B as ServerKeyType in collection ‘serverKeys’.
[[images/serverKeys.png]]

### Query Data

Data query is made using query URL with parameters, GTIN and Target Market.

Ex) `http://54.64.55.43:8080/DataAggregator/v1/ProductData/gtin/08801111051439?targetMarket=840`

### Register Data

Data registration is made through two ways.
 * To use web UI filling XML contents
[[images/register_UI.PNG]]
 * HTTP POST including XML file.                
[[images/http_post.png]]
