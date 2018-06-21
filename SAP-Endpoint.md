It's possible to use the workflow-connector to communicate with a SAP ERP system.

We have only tested this with SAP ByDesign using the "Opportunity Pipeline Report"

Conceptually, this is what the flow of communication looks like:

- The route `/opportunity/:id` provides record details for the opportunity with `:id`
- The route `/opportunity/options/:id` formats opportunity `:id` so it can be included in an html `<select>` element
- The route `/opportunity/options` provides a list of all **open** SAP ByDesign Opportunities