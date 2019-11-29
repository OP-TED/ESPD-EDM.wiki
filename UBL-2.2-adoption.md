One important difference of the latest v2.1.0 and this very v2.1.1 in respect of the previous versions of the ESPD-EDM is that the XSD Schemas used for the XML implementation of the Request and Response documents have been developed by OASIS UBL (ISO/IEC 19845) in close collaboration with the European Commission (EC).

The results of such collaboration have been included in the version 2.2 of UBL which is actually under revision and is to be formally adopted by the end of 2017.s

UBL, developed by the Organisation for the Advancement of Structured Information Standards, is a royalty-free library of standard electronic Extensible Markup Language (XML) business documents. It is designed to plug directly into existing business, legal, auditing, and records management practices, and to operate within a standard business framework such as ISO 15000 (ebXML) to provide a complete, standards-based infrastructure that can extend the benefits of existing Electronic Data Interchange (EDI) systems to businesses of all sizes.

UBL is also included in the European Catalogue [EUcat](https://joinup.ec.europa.eu/community/european_catalogue/description): the rules on European standardisation allow the European Commission to identify information and communication technology (ICT) technical specifications - that are not national, European or international standards - to be eligible for referencing in public procurement.

UBL is a specific used in some Member States and by the EU institutions, namely the European Commision. UBL is also referred to in the Commission implementing decision of 31 October 2014 on the identification of Universal Business Language version 2.1 for referencing in public procurement [COM Decision 2014/771/EU](http://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32014D0771&from=EN).

Technical resources and tools are freely available for its use and re purpose by the Member States, Service Providers, EC and any other stakeholders. Especially interesting and largely used are the open source tools and artefacts referred by the OASIS UBL-TC, such as [Genericode](https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=codelist) , [ISO Schematron](http://schematron.com/) and [Crane Softwright](http://www.cranesoftwrights.com/). 

## Distribution Package

All the semantic assets needed to implement ESPD electronic documents are organised in a [distribution package](https://github.com/ESPD/ESPD-EDM/tree/2.1.1/docs/src/main/asciidoc/dist). The content of this folder is organised as follows:

![Distribution of the package is as follows:](https://github.com/ESPD/ESPD-EDM/blob/2.1.1/docs/src/main/asciidoc/images/Dist-structure.png)

* **art**: contains graphical resources used to  document the distribution;
* **cl**: reference data (codelists) used by the XML instances. It also contains a spread-sheet with all the ESPD criteria structured. This spread-sheet can be used to automatically generate ESPD XML instances.
* **doc**: contains this document (and other documents to support developers);
* **mod**: UBL-2.2 model specified in spread-sheets;
* **val**: validation artefacts (eg. ISO Schematron and OASIS Genericode CVA files);
* **xml**: samples of ESPD XML instances for illustrative and testing purposes;
* **xsd**: the UBL-2.2 XSD Schemas, documented (annotated) version;
* **xsdrt**: the UBL-2.2 XSD Schemas, runtime version;
* **xslt**: transformation stylesheets used to generate basic sample XML instances from the criteria defined in spreadsheets [**Basic** ESPD data structures](https://github.com/ESPD/ESPD-EDM/tree/2.1.1/docs/src/main/asciidoc/dist/cl/ods/ESPD-CriteriaTaxonomy-Basic-V2.1.1.ods) and [**Extended** ESPD data structures](https://github.com/ESPD/ESPD-EDM/tree/2.1.1/docs/src/main/asciidoc/dist/cl/ods/ESPD-CriteriaTaxonomy-Extended-V2.1.1.ods) (see folder [dist/cl](https://github.com/ESPD/ESPD-EDM/tree/2.1.1/docs/src/main/asciidoc/dist/cl)).
