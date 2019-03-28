# Workflow Accelerator Connector Wiki

Welcome to the workflow connector wiki! Here you will find information to help you get started configuring the workflow connector.

## Prerequisites

- [ ] You have followed the Installation section of the [README](https://github.com/signavio/workflow-connector) and have either downloaded the `workflow-connector` binary with associated configuration files or have compiled it yourself
- [ ] You have provisioned all firewalls with appropriate rules to allow traffic between Signavio's Workflow Accelerator and the Workflow Connector Web Service as well as traffic between your internal database and the Workflow Connector Web Service

## Walkthrough
- [creating a descriptor file from an entity-relationship data model](Creating-the-descriptor-file)
- [project structure](Project-Structure)
- [Adding the connector to your Workflow Accelerator workspace](Adding-Connector)
- [Examples on how to use the REST-API](Testing-the-REST-API)

## Next steps

After the connector is running and the database has been provisioned, a Workflow Accelerator administrator can [add](https://docs.signavio.com/userguide/workflow/en/integration/connectors.html#configuring-a-connector) the connector to a workspace under _Services & Connector_ menu entry. 

A process owner can then use the connector in a process to populate a drop down field dynamically using data from the database. More information about this can be found [here](https://docs.signavio.com/userguide/workflow/en/integration/connectors.html)

## Checklist

- [Technical requirements for an on premise rollout](Technical-requirements-for-an-on-premise-rollout)