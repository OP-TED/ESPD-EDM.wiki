## Basic aspects

The ESPD-EDM defined a flexible structure to express data about criteria. Based on this structure UBL-2.2 defined in turn the component cac:TenderingCriterion, which is used in the ESPD-EDM to implement the XML objects for exclusion and selection criteria.

The ESPD-EDM 'criterion' entity is a very flexible and business-agnostic structure. This flexibility provides a convenient way to represent any type of criteria. The counterpart is that the semantics of the criteria needs to be delimited based on codes, identifiers and design rules.

In order to represent this structure, in this very GitHub repository it is possible to find the [Excel](https://github.com/ESPD/ESPD-EDM/tree/2.1.1/docs/src/main/asciidoc/dist/cl/xlsx)/[ODS](https://github.com/ESPD/ESPD-EDM/tree/2.1.1/docs/src/main/asciidoc/dist/cl/ods) files containing the Criteria Taxonomy of both Basic and Extended ESPDs. We could say that the 'data structures' described in the spread-sheets define a kind of 'meta-language' (or 'controlled vocabulary') that helps 'map' the structure of an ESPD-EDM criterion and the UBL-2.2 criterion data structure.

**Note** that criteria may be grouped in several different categories. To check the list containing these categories descriptions, refer to sections [V. Exclusion criteria](https://espd.github.io/ESPD-EDM/v2.1.1/xml_guide.html#v-exclusion-criteria) and [VI. Selection criteria](https://espd.github.io/ESPD-EDM/v2.1.1/xml_guide.html#vi-selection-criteria) for Exclusion and Selection Criteria, respectively.

For more information about the Criteria and the related codes, identifiers and design rules, refer to [IV.6 Data Structures](https://espd.github.io/ESPD-EDM/v2.1.1/xml_guide.html#iv-6-data-structures) section of te online documentation.

### General Behaviour

* One criterion **may** have descendent 'sub-criteria'. This is very useful to, for example, define national exclusion criteria that specialise the EU criteria defined in the Directive.
*One criterion **may** refer to one or several pieces of legislation (EU, national, other).
* One criterion **must** always contain at least one group of 'properties'. Properties may be informative captions; general requirements issued by the Member State or procedure-specific requirements specified by the contracting authority; and questions addressed to the economic operator.
* One group of properties **must** always specify at least one 'property'.
* One group of properties **may** contain one or several 'sub-groups' of properties.

For more information about the Criterion properties, refer to the [IV.3 Groups of properties](https://espd.github.io/ESPD-EDM/v2.1.1/xml_guide.html#iv-3-groups-of-properties) section of the online documentation.

### Legislation

In order to point at the related legislation of the Criterion the ESPD-EDM uses the following components of the UBL cac:Legislation:

* cbc:Title.
* cbc:Description.
* cbc:Jurisdiction level.
* cbc:Article.
* cbc:URL.

For more information about the matter and to check some examples, please check the [IV. Section](https://espd.github.io/ESPD-EDM/v2.1.1/xml_guide.html#iv-2-legislation) of the online documentation.

### GUI control elements

The ESPD-EDM specification includes two sets of data elements (codes) that help software applications control how to show the Graphic User Interfaces (GUI) dealing with ESPD Documents. These elements can be seen as ''processing instructions''. 
For a comprehensive description of them, refer to the [IV.8 GUI control elements](https://espd.github.io/ESPD-EDM/v2.1.1/xml_guide.html#iv-8-gui-control-elements) of the online documentation.
