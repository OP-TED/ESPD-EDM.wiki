### Basic aspects

The ESPD-EDM defined a flexible structure to express data about criteria. Based on this structure UBL-2.2 defined in turn the component cac:TenderingCriterion, which is used in the ESPD-EDM to implement the XML objects for exclusion and selection criteria.

### General Behaviour

* One criterion **may **have descendent 'sub-criteria'. This is very useful to, for example, define national exclusion criteria that specialise the EU criteria defined in the Directive.
*One criterion **may **refer to one or several pieces of legislation (EU, national, other).
* One criterion **must** always contain at least one group of 'properties'. Properties may be informative captions; general requirements issued by the Member State or procedure-specific requirements specified by the contracting authority; and questions addressed to the economic operator.
* One group of properties **must **always specify at least one 'property'.
* One group of properties **may **contain one or several 'sub-groups' of properties.
