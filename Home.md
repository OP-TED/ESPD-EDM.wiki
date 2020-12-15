[//]: # (## New ESPD-EDM Working Group Meeting)

[//]: # (We would like to invite you to join us for the next ESPD data model maintenance working group meeting on: **Thursday 29 October 2020 at 10:00h - 11:30h CET**)

[//]: # (Check out the agenda of the meeting here: https://github.com/ESPD/ESPD-EDM/issues/286)

[//]: # (If you know someone who would be interested please send an email to OPESPD@publications.europa.eu indicating your name, surname, and organisation.)

## TED ESPD Annual Seminar

The TED ESPD Annual Seminar took place on: **Thursday, 3 December 2020, 10.00-13.00**

The presentations of the ESPD Annual Seminar can be found here: 

[ESPD Presentation](https://github.com/ESPD/ESPD-EDM/blob/wgm-reports/ESPD%20Annual%20Seminar/ESPD_2020_Seminar_Full_Presentation_v1.0.pptx)

[eCertis Presentation](https://github.com/ESPD/ESPD-EDM/blob/wgm-reports/ESPD%20Annual%20Seminar/20201203_annual-espd-seminar_ecertis.pptx)

[ESPD Annual Seminar Minutes ](https://github.com/ESPD/ESPD-EDM/blob/wgm-reports/ESPD%20Annual%20Seminar/ESPD_TED%20Annual%20Seminar_Minutes_20200312_v1.0.pdf) 

## Introduction
Article 59 of the new [Public Procurement Directive 2014/24/EC](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex%3A32014L0024) introduced a new concept, the **European Single Procurement Document** (ESPD) which is a self-declaration document intended for preliminary evidence in a public procurement procedure. By mapping out equivalent certificates between Member States, the ESPD replaces certificates issued by public authorities or a third party involved in a procedure. It is thus a valuable facilitator for cross-border participation of a greater number of potential operators in public procurement procedures and a valuable tool for integrating the European Single Market.

The European Commission (EC) has developed a data model and 'semantic assets' for the exchange of the ESPD between any Procurement stakeholder’s system. This Wiki aims to be a first landing point for organisations interested in using the model and assets in compliance with the Directive.

## Road Map

![ESPD Developing timeline](https://github.com/ESPD/ESPD-EDM/blob/gh-pages/v2.1.1/images/ESPD_Meter_December_19.PNG)

### v2.1.1 release (December 13th 2019)

v2.1.1 focuses mainly on correcting minor errors and implementing the backwards-compatible-changes suggested by Member States and other Stakeholders in the ESPD-EDM in the GitHub [issues](https://github.com/ESPD/ESPD-EDM/issues) workspace.

**ESPD nomenclature** for, now former, **ESPD Regulated** and **ESPD Self-Contained** has been **changed** to **ESPD Basic** and **Extended**, respectively.

## The Directive

The model, named ESPD-EDM (standing for European Single Procurement Document - Exchange Data Model) is regulated by the above-mentioned [Public Procurement Directive 2014/24/EC](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex%3A32014L0024) and the [Commission Implementing Regulation (EU) 2016/7](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32016R0007).

The EMD defines two electronic (XML) documents:

The **ESPD Request**, a document providing information about the contracting authority, the procurement procedure and the exclusion and selection criteria established for the procurement procedure. For more information about it, please refer to [III. The ESPD Request Document](https://espd-edm.github.io/xml_guide.html#iii-the-espd-request-document) section of the online documentation.

The **ESPD Response**, the document that is filled-in by the Economic Operators stating whether they fulfil or not the criteria required in the ESPD Request, and providing the sources where evidences can be obtained to prove that the criteria are met.

This Wiki is intended to facilitate the understanding of the model underlying the implementation of the ESPD Request and ESPD Response XML documents. For that purpose, examples and rules relating to how the content of ESPD XML document should look like and be processed are provided.

The content of the Wiki is mainly addressed to the development teams from the Member States, economic operators, information providers or any other party interested in understanding how the ESPD Exchange Data Model works and how to use it to produce XML instances of ESPD Request and ESPD Response documents.



