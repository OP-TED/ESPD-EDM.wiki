* **User story:** As a CA I would like to be able to assess the economic and financial standing of the Economic Operators (EO) for which I would need to be able to require the EOs provide their Turnovers of the past N years. 

* **Status:** Draft

* **Requirements:**
* For all types of Turnovers, the CA SHOULD be able to specify the number of the past recent years for which it will require Turnovers.
* The EO MUST express the Turnover as an Amount, and must specify the currency for that Amount (the default should be €, Euros).
* For Turnovers "in the business covered by the contract" the EO MAY specify one or more Common Procurement Vocabulary codes to indicate the activities that were developed for that turnover.

* **Mockups:**

* Global Turnovers, CA viewpoint:

![turnovers_ca](https://cloud.githubusercontent.com/assets/16134316/20937758/98d5abf4-bbe8-11e6-9e78-f3e87ec39aa8.png)

* Global Turnovers, EO viewpoint:

![turnovers_eo](https://cloud.githubusercontent.com/assets/16134316/20937746/93817a3e-bbe8-11e6-8e31-646cd869e720.png)

* Specific Turnovers, CA viewpoint:

![specificturnovers_ca](https://cloud.githubusercontent.com/assets/16134316/20959630/4017cff0-bc5c-11e6-8d2e-4a3aeddfccbf.png)


* Specific Turnovers, EO viewpoint:

![specificturnovers_eo](https://cloud.githubusercontent.com/assets/16134316/20960515/192e2efc-bc61-11e6-88fe-3ac3a69fa022.png)

* **Data model:**

The data model is not affected. But the XML instance (data structure) is. See below.

* **Data Structure for the XML instantiation:**

* 1) Turnover General:

![ds_turnovergeneral](https://cloud.githubusercontent.com/assets/16134316/20961438/49dfa608-bc65-11e6-8f5e-3a410c629d94.png)

* 2) Turnover Specific:

![ds_turnoverspecific](https://cloud.githubusercontent.com/assets/16134316/20961439/49e0641c-bc65-11e6-91e6-6277136a9111.png)

* **XML Instance:**

+ 1) General Turnover: The screen-capture below shows a fragment of the XML example (first turnover) for a General Turnover. A  complete distribution with the entire XML file will distributed once the discussions finished:

![xml_generalturnover](https://cloud.githubusercontent.com/assets/16134316/20962436/907e6eb0-bc69-11e6-80bd-cb30fec4e0ee.png)

+ 2) Specific Turnover The screen-capture below shows a fragment of the XML example for a Specific Turnover. A  complete distribution with the entire XML file will distributed once the discussions finished (ZOOM IN to enhance readability):

![xml_specificturnover](https://cloud.githubusercontent.com/assets/16134316/20963371/5ba3d154-bc6d-11e6-894c-70c8fea76e1c.png)




