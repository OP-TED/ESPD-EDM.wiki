The ESPD-EDM models the business and information requirements in alignment with the [works developed by e-Sens](http://wiki.ds.unipi.gr/display/ESPDInt/BIS+41+-+ESPD+V2.1.0#BIS41-ESPDV2.1-BusinessRequirements:ESPDrequesttransaction(Trdm070)), which uses the identifier Trdm070 to refer to the business requirements regarding the ESPD Request transaction.

## ESPD Request XSD Schema

The ESPD-EDM uses the UBL-2.2 document named QualificationApplicationRequest.xsd XSD Schema. This schema can be found under the folder [dist/xsdrt/maindoc](https://github.com/ESPD/ESPD-EDM/blob/2.1.1/docs/src/main/asciidoc/dist/xsdrt/maindoc/UBL-QualificationApplicationRequest-2.2.xsd) (or the equivalent documented xsd folder).

The figure below shows a diagram representing the UBL-2.2 XSD Schema. Only the first level components of the schema are shown.

![QualificationApplicationRequest XSD schema](https://espd-edm.github.io/images/QualificationApplicationRequest-XSD-Global-View.png)

### ESPD Request cardinalities

The UBL-2.2 Schema is quite flexible as, except for a few cases practically all the elements are optional.


