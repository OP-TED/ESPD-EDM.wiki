## Introduction
Article 59 of the new Public Procurement Directive 2014/24/EC introduced a new concept, the **European Single Procurement Document** (ESPD) which is a self-declaration document intended for preliminary evidence in a public procurement procedure. By mapping out equivalent certificates between Member States, the ESPD replaces certificates issued by public authorities or a third party involved in a procedure. It is thus a valuable facilitator for cross-border participation of a greater number of potential operators in public procurement procedures and a valuable tool for integrating the European Single Market.

The European Commission (EC) has developed a data model and 'semantic assets' for the exchange of the ESPD between any Procurement stakeholder’s system. This Wiki aims to be a first landing point for organisations interested in using the model and assets in compliance with the Directive.

## Road Map

![ESPD Developing timeline](https://github.com/ESPD/ESPD-EDM/blob/gh-pages/v2.1.0/images/ESPD_Meter_December_19.PNG)

### Next v2.1.1 release (December 2019)

**This version is currently under development and its precise release date is yet to be announced.**

v2.1.1 will mainly focus on correcting minor errors and implementing the backwards-compatible-changes suggested by Member States and other Stakeholders in the ESPD-EDM in the GitHub [issues](https://github.com/ESPD/ESPD-EDM/issues) workspace.

ESPD nomenclature for, now former, ESPD Regulated and ESPD Self-Contained will be changed to ESPD Basic and Extended, respectively.

## The Directive

The model, named ESPD-EDM (standing for European Single Procurement Document - Exchange Data Model) defines two electronic (XML) documents:

The **ESPD Request**, a document providing information about the contracting authority, the procurement procedure and the exclusion and selection criteria established for the procurement procedure. For more information about it, please refer to [III. The ESPD Request Document](https://espd-edm.github.io/xml_guide.html#iii-the-espd-request-document) section of the online documentation.

The **ESPD Response**, the document that is filled-in by the Economic Operators stating whether they fulfill or not the criteria required in the ESPD Request, and providing the sources where evidences can be obtained to prove that the criteria are met.

This Wiki is intended to facilitate the understanding of the model underlying the implementation of the ESPD Request and ESPD Response XML documents. For that purpose, examples and rules relating to how the content of ESPD XML document should look like and be processed are provided.

The content of the Wiki is mainly addressed to the development teams from the Member States, economic operators, information providers or any other party interested in understanding how the ESPD Exchange Data Model works and how to use it to produce XML instances of ESPD Request and ESPD Response documents.