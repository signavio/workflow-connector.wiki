- Before you start the workflow connector you have to specify the schema of the data it handles in the `descriptor.json` file.

The general workflow looks like this for an existing mysql database:

1. Reverse-engineer the existing database using `mysqldump --database example` for instance
2. Import the sql dump into a tool like mysql-workbench to generate an EER diagram that will help you analyse and understand the structure of your data.

