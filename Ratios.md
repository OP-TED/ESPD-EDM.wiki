* **User story:** As a CA I would like to be able to assess the economic and financial standing of the Economic Operators (EO) for which I would need to be able to require the EOs provide different types of financial ratios for the past N years.

* **## Status:** Draft

* **Requirements:**
* The CA SHOULD be able to specify the number of the past recent years for which it will require Ratios.
* To specify a Ratio, the CA MUST use one of the codes defined by BACH (see [https://www.bach.banque-france.fr/](BACH Banque France), and 
[BACH-DataBase-Ratios.xlsx](https://github.com/ESPD/ESPD-EDM/files/569146/BACH-DataBase-Ratios.xlsx)).
* Agreed types of Ratios that are not defined by BACH could be added to the BACH's list.

* **Mockups:**

CA viewpoint:

![mu_financialratio_ca](https://cloud.githubusercontent.com/assets/16134316/21236498/8b16ef9a-c2fb-11e6-86b6-27c746bc43be.png)

EO viewpoint:

![mu_financialratio_eo](https://cloud.githubusercontent.com/assets/16134316/21236536/b26d5f7a-c2fb-11e6-8181-7fe989cf8ea3.png)

* **Data model:**

* UML Diagram:

![uml_requirement](https://cloud.githubusercontent.com/assets/16134316/21235638/e1415bc0-c2f7-11e6-983a-be73ceb71a13.png)

* XSD Diagram:

The XSD Schema corresponding to the above UML diagram looks like the one below. Please notice that the Requirement attribute ResponseDataType has been converted into a element name ExpectedDataType (inside the Requirement complex element).

![xsd_requirement](https://cloud.githubusercontent.com/assets/16134316/21179194/4de5e670-c1f3-11e6-87a7-6e05c8b11cd7.png)

* **Data Structure for the XML instantiation:**

![df_financialratio](https://cloud.githubusercontent.com/assets/16134316/21236846/df8f030e-c2fc-11e6-935b-7a6b05a667d0.png)

* **XML Instance:**

![xml_financialratio](https://cloud.githubusercontent.com/assets/16134316/21233763/ada27f08-c2f0-11e6-9201-576a06b15ae5.png)

