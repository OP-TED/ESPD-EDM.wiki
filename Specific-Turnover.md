* **User story:** As a CA I would like to be able to assess the economic and financial standing of the Economic Operators (EO) for which I would need to be able to require the EOs provide their Turnovers of the past N years. 

* **Status:** Draft

* **Requirements:**
* The CA SHOULD be able to specify the number of the past recent years for which it will require Turnovers.
* The EO MUST express the Turnover as an Amount, and must specify the currency for that Amount (the default should be €, Euros).
* For Turnovers "in the business covered by the contract" the EO MAY specify one or more Common Procurement Vocabulary codes to indicate the activities that were developed for that turnover.
* The CA SHOULD have the possibility of specifying the minimum Amount it expects from the EO.

* **Mockups:**

* CA viewpoint:

![specificturnovers_ca](https://cloud.githubusercontent.com/assets/16134316/20959630/4017cff0-bc5c-11e6-8d2e-4a3aeddfccbf.png)


* EO viewpoint:

![specificturnovers_eo](https://cloud.githubusercontent.com/assets/16134316/20960515/192e2efc-bc61-11e6-88fe-3ac3a69fa022.png)

* **Data model:**

The data model is not affected. But the XML instance (data structure) is. See below.

* **Data Structure for the XML instantiation:**

![ds_turnoverspecific](https://cloud.githubusercontent.com/assets/16134316/20961439/49e0641c-bc65-11e6-91e6-6277136a9111.png)

* **XML Instance:**

The screen-capture below shows a fragment of the XML example for a Specific Turnover. A  complete distribution with the entire XML file will distributed once the discussions finished (ZOOM IN to enhance readability):

![xml_specificturnover](https://cloud.githubusercontent.com/assets/16134316/20963371/5ba3d154-bc6d-11e6-894c-70c8fea76e1c.png)
