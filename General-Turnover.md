* **User story:** As a CA I would like to be able to assess the economic and financial standing of the Economic Operators (EO) for which I would need to be able to require the EOs provide their Turnovers of the past N years. 

* **Status:** Draft

* **Requirements:**
* The CA SHOULD be able to specify the number of the past recent years for which it will require Turnovers.
* The EO MUST express the Turnover as an Amount, and must specify the currency for that Amount (the default should be €, Euros).
* The CA SHOULD have the possibility of specifying the minimum amount it expects from the EO.

* **Mockups:**

* CA viewpoint:

![mu_turnovergeneral_ca](https://cloud.githubusercontent.com/assets/16134316/21259224/c8e50ade-c380-11e6-901d-e5d3fec99b5a.png)

* EO viewpoint:

![mu_turnovergeneral_eo](https://cloud.githubusercontent.com/assets/16134316/21259262/e334d3ec-c380-11e6-9d84-76fa06e16872.png)

* **Data model:**

The data model is not affected. But the XML instance (data structure) is. See below.

* **Data Structure for the XML instantiation:**

![ds_turnovergeneral](https://cloud.githubusercontent.com/assets/16134316/21259183/9e4a9244-c380-11e6-8740-fb2904b9b1e1.png)

* **XML Instance:**

The screen-capture below shows a fragment of the XML example (first turnover) for a General Turnover. A  complete distribution with the entire XML file will distributed once the discussions finished:

![xml_generalturnover](https://cloud.githubusercontent.com/assets/16134316/20962436/907e6eb0-bc69-11e6-80bd-cb30fec4e0ee.png)