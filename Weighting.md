* **User story:** As a CA I would like to score EOs in the evaluation phase and I would like to inform the EO in a transparent way how I will weight them

* **Status:** Draft

* **Requirements:**
 * **In an open procedure the CA has to consider all tenders that pass the selection criteria.** The contract is awarded based on award criteria. 
 * For two stage procedures for section C "Technical and professional ability" in selection criteria weighting should be possible. Section A/B/D in selection criteria are used as pass/fail
 * Weighting can be done either using percentage or points for one procedure
 * The CA should have a free text where they can describe the scoring methodology
 * The CA should have a field to specify the weight as a percentage or points
 * The EO must have the possibility to answer the requirement in a free text


* **Mockup:**

1) For the Contracting Authority:

![weighting_mock-up_ca](https://cloud.githubusercontent.com/assets/16134316/20935212/1d4a54b2-bbde-11e6-9346-12cf0a05b854.png)

2) For the Economic Operator:

![weighting_mock-up_eo](https://cloud.githubusercontent.com/assets/16134316/20935213/1d4e0b20-bbde-11e6-81e8-8ba59bd54b5d.png)

* **Data model:**

1) UML - Root element:

![espdresponserootelement-v1 1 0](https://cloud.githubusercontent.com/assets/16134316/20928151/bb6e4c58-bbc4-11e6-8ae8-3b6989a0a6e0.png)

2) UML - Criterion:
![criterionelementuml-v1 1 0](https://cloud.githubusercontent.com/assets/16134316/20928240/330ea136-bbc5-11e6-80c1-b4d409d4a8f9.png)

1) XSD - Root element:

![image](https://cloud.githubusercontent.com/assets/16134316/20928318/97ea3c64-bbc5-11e6-92f2-de953a141e67.png)

2) XSD - Criterion:

![criterionelementxsd-v1 1 0](https://cloud.githubusercontent.com/assets/16134316/20928414/0116614a-bbc6-11e6-9103-6dfa8e99c924.png)


* **XML Instance:**

1) Simplified Data Structure:

![ds_technicalprofessionalcapabilitiesweightedcriterion-example](https://cloud.githubusercontent.com/assets/16134316/20928679/460794e4-bbc7-11e6-875e-767553f5ed2e.png)

2) XML - Root element:

![weightscoringmethodologydescription-xml](https://cloud.githubusercontent.com/assets/16134316/20928866/f9eb75ca-bbc7-11e6-80b2-95185fb1efd4.png)


3) XML - Criterion:

![criterionweightetal-xml](https://cloud.githubusercontent.com/assets/16134316/20928918/38be9192-bbc8-11e6-918e-99de9f4e0e6e.png)

