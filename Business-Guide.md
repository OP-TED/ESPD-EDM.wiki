The ESPD-EDM models the business and information requirements in alignment with the [works developed by e-Sens](http://wiki.ds.unipi.gr/display/ESPDInt/BIS+41+-+ESPD+V2.1.0#BIS41-ESPDV2.1-BusinessRequirements:ESPDrequesttransaction(Trdm070)), which uses the identifier Trdm070 to refer to the business requirements regarding the ESPD Request transaction.

### ESPD Request XSD Schema

The ESPD-EDM uses the UBL-2.2 document named QualificationApplicationRequest.xsd XSD Schema. This schema can be found under the folder [dist/xsdrt/maindoc](https://github.com/ESPD/ESPD-EDM/blob/2.1.1/docs/src/main/asciidoc/dist/xsdrt/maindoc/UBL-QualificationApplicationRequest-2.2.xsd) (or the equivalent documented xsd folder).

The figure below shows a diagram representing the UBL-2.2 XSD Schema. Only the first level components of the schema are shown.

![QualificationApplicationRequest XSD schema](https://espd-edm.github.io/images/QualificationApplicationRequest-XSD-Global-View.png)

### ESPD Request cardinalities

The UBL-2.2 Schema is quite flexible as, except for a few cases practically all the elements are optional. However, the ESPD-EDM model, adds a few more restrictions regarding the cardinalities of some elements.

As the cardinality constraints added by the ESPD are not defined in the XSD Schema, the ESPD-EDM uses [ISO Schematron](http://schematron.com/) assertions to control these constraints. The ESPD-EDM distribution package provides Schematron schemata and [CVA files](http://www.cranesoftwrights.com/bio/gkholman.htm#summary) for the validation of the XML instances (folder [dist/val](https://github.com/ESPD/ESPD-EDM/tree/2.1.1/docs/src/main/asciidoc/dist/val/schematron)).

Notice that ESPD-EDM does not change anything else from the UBL-2.2 Schema.

### Root elements

For a complete list of the elements that are expected in the ESPD Response and their cardinality and usage details refer to section [III.4 Root elements](https://espd-edm.github.io/xml_guide.html#iii-4-root-elements) of the online documentation.

### Business Rules identifiers

As stated in the e-Sens BIS document, "[..] business rules are sets of rules that clarify the content of instances by stating mandatory fields, fixed values (like code lists), dependency between fields in the same object and dependency between different objects".

If you need to well understand where the business rules come from and how they are implemented and executed you should read the following content in the order indicated:

* The [ESPDint BIS document, Chapter Business Rules](http://wiki.ds.unipi.gr/display/ESPDInt/BIS+41+-+ESPD+V2.1.0#BIS41-ESPDV2.1.0-BusinessRules), where the rules are described in a narrative way, from the business perspective;

* The [ESPD Test Cases](https://github.com/ESPD/ESPD-EDM/blob/2.1.1/docs/src/main/asciidoc/dist/doc/ESPD_TestCases.docx), where the ESPDint BIS rules are connected to each class and data element of the XML implementation Guide and "Test Cases" are defined as a previous step towards the specification of machine-readable rules (based on ISO-Schematron, see [Annex I: XML Validation](https://espd-edm.github.io/xml_guide.html#annex-i-xml-validation) of online documentation;

* The [ESPD Test Cases Mapping](https://github.com/ESPD/ESPD-EDM/blob/2.1.1/docs/src/main/asciidoc/dist/doc/ESPD_TestCases_mapping.docx), where every business rule (previously identified and describe in the other two documents) is mapped to specific elements of the ESPD XSD Schemas, the severity of the error is indicate, the text of the validation-result message for the validation report, etc.; |Information requirement:

Beware that all theses documents do share the same business rule identifiers (e.g. tbrxx-yyy for Business Requirement Identifiers in ESPDInt, and BR-Type-Id#n for the Test Cases technical rules).
If you need to well understand where the business rules come from and how they are implemented and executed you should read the following content in the order indicated:

### EU and national publications

ESPD conformant software applications will have to provide the means for the user to supply references to EU and national publications about the procurement procedure, and notably about the Notices to which the ESPD is related.