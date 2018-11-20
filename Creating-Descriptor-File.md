Before you start the workflow connector you have to specify the schema of the data it handles in the `config/descriptor.json` file.

In order to explain the steps required in going from data model to working `descriptor.json` file, we will use a basic example here that most people should be familiar with.

## Since everyone loves coffee

Let's assume we want to create a workflow that can instruct an intern on how to make coffee for the rest of our team. In order for the intern to do their job properly, there are *three* things the intern must know: 

1. What style of coffee we want?
2. What are the necessary ingredients?
3. How do I properly use the machines to make the best batch of coffee possible?

If we model these requirements in a relational database we could end up with a data model that looks similar to the following diagram:

![coffee-data-model](https://github.com/signavio/workflow-connector/blob/master/docs/images/coffee-data-model.png?raw=true "Coffee data model")

Translating this diagram into plain english results in the following:

- A recipe contains instructions for the intern to follow. Making a recipe requires **only one** piece of equipment. A recipe of course contains **many** ingredients.
- A piece of equipment can be used in **many** different recipes.
- The database keeps track of the ingredients in stock in the `inventory` table. When the intern is shown the ingredients necessary for a recipe he or she will also be shown if there is enough of these ingredients in stock.

Using the `equipment` table as an example, let's look at how we could translate the table's schema into a valid [record type descriptor](https://docs.signavio.com/userguide/workflow/en/integration/connectors.html#id9) that we can then insert into our `descriptor.json` file.

![coffee-example-equipment-table](https://github.com/signavio/workflow-connector/blob/master/docs/images/coffee-example-equipment-table.png?raw=true "Equipment table mapping")

The diagram shows that a mapping must be performed between the database specific type (mysql's `datetime` here) and Signavio Workflow Accelerator [native type](https://docs.signavio.com/userguide/workflow/en/integration/connectors.html#data-types-and-formats) (Workflow Accelerator's native `date type`)