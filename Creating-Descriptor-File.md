Before you start the workflow connector you have to specify the schema of the data it handles in the `config/descriptor.json` file.

In order to explain the steps required in going from data model to working `descriptor.json` file, we will use a basic example here that most people should be familiar with.

## Since everyone loves coffee

Let's assume we want to create a workflow that can instruct an intern on how to make coffee for the rest of our team. 

In order for the intern to do their job properly, there are three things the intern must know: Firstly, they should know what style of coffee we want, secondly, what the necessary ingredients are and last but not least how to properly use the machines to make the best batch of coffee possible. If we model these requirements in a relational database we could end up with a data model that looks similar to the following diagram:

![coffee-data-model](docs/images/coffee-data-model.png?raw=true "Coffee data model")

 result as to whats depicted in the following diagramm. 
The general workflow looks like this for an existing mysql database:

1. Reverse-engineer the existing database using `mysqldump --database example` on the commandline or a tool like mysql-workbench to connect to the database directly

2. You can then generate an enhanced entity relationship model diagram from the data dump (using mysql-workbench for example).

This repository comes with an example script to show you how to create a mysql database for keeping track of equipment maintenance within an organization. The diagramm below shows what the database looks like.

![enhanced entity relationship model of example database](https://github.com/signavio/workflow-connector/raw/master/docs/images/equipment-maintenance-eer-diagramm.png)

3. Generate a `descriptor.json` file that Workflow Accelerator can parse to understand the structure of your data. You will have to convert database specific types to the [native types](https://docs.signavio.com/userguide/workflow/en/integration/connectors.html#data-types-and-formats) that Workflow Accelerator understands. The descriptor file for the diagramm above (only including the equipment table) looks as follows:

```json
{
  "key": "MaintenanceSchedulingConnector",
  "name": "Maintenance Scheduling Connector",
  "description": "Signavio Workflow Accelerator integration with a SQL database to help automate keeping track of equipment maintenance",
  "typeDescriptors": [
    {
      "key" : "equipment",
      "name" : "Equipment",
      "tableName": "equipment",
      "columnAsOptionName": "name",
      "uniqueIdColumn": "id",
      "fields" : [
        {
          "key" : "id",
          "name" : "Equipment ID",
          "fromColumn" : "id",
          "type" : {
            "name" : "text"
          }
        },
        {
          "key" : "name",
          "name" : "Equipment Name",
          "fromColumn" : "name",
          "type" : {
            "name" : "text"
          }
        },
        {
          "key" : "acquisitionCost",
          "name" : "Acquisition Cost",
          "type" : {
           "name" : "money",
           "amount": {
             "key": "acquisitionCost",
             "fromColumn": "acquisition_cost"
           },
           "currency": {
             "value": "EUR"
           }
          }
        },
        {
          "key" : "purchaseDate",
          "name" : "Purchase Date",
          "fromColumn" : "purchase_date",
          "type" : {
            "name" : "date",
            "kind": "date"
          }
        }
      ],
      "optionsAvailable" : true,
      "fetchOneAvailable" : true
    }
  ],
  "version": 1,
  "protocolVersion": 1
}
```
4. TODO Check to see if a table contains columns that should represent money and modify the descriptor.json file accordingly