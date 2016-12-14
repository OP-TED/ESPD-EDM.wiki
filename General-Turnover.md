* **User story:** As a CA I would like to be able to assess the economic and financial standing of the Economic Operators (EO) for which I would need to be able to require the EOs provide their Turnovers of the past N years. 

* **Status:** Draft

* **Requirements:**
* The CA SHOULD be able to specify the number of the past recent years for which it will require Turnovers.
* The EO MUST express the Turnover as an Amount, and must specify the currency for that Amount (the default should be €, Euros).
* The CA SHOULD have the possibility of specifying the minimum amount it expects from the EO.

* **Mockups:**

* CA viewpoint:

![mu_turnovergeneral_ca](https://cloud.githubusercontent.com/assets/16134316/21187591/ca2e0562-c218-11e6-96d7-cbbe69b2a889.png)

* EO viewpoint:

![mu_turnovergeneral_eo](https://cloud.githubusercontent.com/assets/16134316/21187626/ee1a71d6-c218-11e6-919a-6739c8b785fb.png)

* **Data model:**

The data model is not affected. But the XML instance (data structure) is. See below.

* **Data Structure for the XML instantiation:**

![ds_turnovergeneral](https://cloud.githubusercontent.com/assets/16134316/20961438/49dfa608-bc65-11e6-8f5e-3a410c629d94.png)

* **XML Instance:**

The screen-capture below shows a fragment of the XML example (first turnover) for a General Turnover. A  complete distribution with the entire XML file will distributed once the discussions finished:

![xml_generalturnover](https://cloud.githubusercontent.com/assets/16134316/20962436/907e6eb0-bc69-11e6-80bd-cb30fec4e0ee.png)