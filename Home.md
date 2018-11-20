# Workflow Accelerator Connector Wiki

Welcome to the workflow connector wiki! Here you will find information to help you get started configuring the workflow connector.

## Prerequisites

- [ ] You have followed the Installation section of the [README](https://github.com/signavio/workflow-connector) and have either downloaded the `workflow-connector` binary with associated configuration files or have compiled it yourself
- [ ] You have provisioned all firewalls with appropriate rules to allow traffic between Signavio's Workflow Accelerator and the Workflow Connector Web Service as well as traffic between your internal database and the Workflow Connector Web Service

## Edit `config.yml`

Once the prerequisites have been met, the `config.yml` file should be configured to include the settings specific to your environment. The following snippet shows an example of what this could look like. Other examples can be found in the [config.example.yml](https://github.com/signavio/workflow-connector/blob/master/config/config.example.yml) file.

```yml
port: 443
database:
  driver: goracle
  # url = username:password@protocol(address)/dbname?param=value
  url: bob:l120arSgHz@tcp(172.17.8.2:3306)/test?parseTime=true
tls:
  enabled: true
  publicKey: ./config/server.crt
  privateKey: ./config/server.key
auth:
  username: wfauser
  # password = Foobar
  passwordHash: "$argon2i$v=19$m=512,t=2,p=2$SUxvdmVTYWx0Q2FrZXMhISE$UgSWnBB5OkdqMAu+OfvwNLVMUijMnnmVm0kRSfmS9E8"
logging: false
```
#### port

The port to listen on. This should be port 443 if you have TLS enabled otherwise you can choose any other custom port.

#### database

The `driver` option specifies which golang driver will be used to communicate with the database. A list of supported databases and their corresponding drivers can be found on the [Supported Databases](Supported-Databases) page. The `url` option specifies the connection parameters and other stuff

- valid TLS Certificate should be generated (if the certificate was generated through intermediate CA(s), make sure to include all of their certificates in the server's certificate)

## Walkthrough
- [creating a descriptor file from an entity-relationship data model](Creating-Descriptor-File)
- [project structure](Project-Structure)
- [Adding the connector to your Workflow Accelerator workspace](Adding-Connector)
- [Using a SAP-ERP system as endpoint](SAP-Endpoint)

## Checklist
- [Technical requirements for an on premise rollout](Technical-requirements-for-an-on-premise-rollout)