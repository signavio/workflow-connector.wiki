- Before you start the workflow connector you have to specify the schema of the data it handles in the `descriptor.json` file.

The general workflow looks like this for an existing mysql database:

1. Reverse-engineer the existing database using `mysqldump --database example` on the commandline or a tool like mysql-workbench to connect to the database directly

2. You can then generate an enhanced entity relationship model diagram from the data dump (using mysql-workbench for example).

This repository comes with an example script to show you how to create a mysql database for keeping trakc of equipment maintenance within an organization. The diagramm below shows the tables in this example database and their relationships and schema.

![enhanced entity relationship model of example database](https://github.com/signavio/workflow-connector/raw/master/docs/images/equipment-maintenance-eer-diagramm.png)