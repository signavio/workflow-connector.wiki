# Workflow Accelerator Connector Wiki

In this wiki you will find information to help familiarize yourself with the workflow connector and how to perform some rudimentary testing to ensure that the connector is working as intended.

## Installation and Configuration

For installation and configuration steps refer to this repository's [README](https://github.com/signavio/workflow-connector) file.

> **Note:** Make sure you have provisioned all firewalls with appropriate rules to allow traffic between Signavio's Workflow Accelerator and the Workflow Connector Web Service as well as traffic between your internal database and the Workflow Connector Web Service

### Adding the connector to your Workflow Accelerator workspace

After the connector is running and the database has been provisioned, a Workflow Accelerator administrator can [add](https://docs.signavio.com/userguide/workflow/en/integration/connectors.html#configuring-a-connector) the connector to a workspace under _Services & Connector_ menu entry. 

A process owner can then use the connector in a process to populate a drop down field dynamically using data from the database. More information about this can be found [here](https://docs.signavio.com/userguide/workflow/en/integration/connectors.html)

## Walkthroughs

- [creating a descriptor file from an entity-relationship data model](Creating-the-descriptor-file)

## Technical resources

- [Examples on how to use the REST-API](Testing-the-REST-API)
- [project structure](Project-Structure)

## Checklists

- [Technical requirements for an on premise rollout](Technical-requirements-for-an-on-premise-rollout)
- [Creating a new release](Creating-a-new-release)