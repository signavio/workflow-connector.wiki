It's possible to use the workflow-connector to communicate with a SAP ERP system.

We have only tested this with SAP ByDesign using the "Opportunity Pipeline incl. Profit Center". The connector will communicate with the SAP ERP system to return a list of opportunities.

- The route `/opportunity/:id` provides record details for the opportunity with `:id`
- The route `/opportunity/options/:id` formats opportunity `:id` so it can be included in an html `<select>` element
- The route `/opportunity/options` provides a list of all **open** SAP ByDesign Opportunities

Conceptually, this is what the flow of communication looks like:

![Sequence Diagramm](https://github.com/signavio/workflow-connector/blob/master/docs/images/sap-connector-for-workflow-sequence.png?raw=true)