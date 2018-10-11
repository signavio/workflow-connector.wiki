The following checklist outlines necessary technical requirements rolling out an on premise installation of the workflow connector:

#### Workflow-connector web service
*Operating System*

The workflow-connector is written using the [golang](https://golang.org) language and compiles to an executable binary that can be run on most linux and windows operating systems.

- [ ] Recommended: Ubuntu 18.04 LTS

*Firewall*

The firewall on the operating system where the workflow-connector is running should be configured to allow inbound and outbound HTTPS traffic (port 443) in order to communicate with Signavio Workflow Accelerator.

*SQL Database*

The SQL database to be used should be fully provisioned and accessible to the workflow-connector within the organization's intranet. In order to communicate with the database, the connector must be provided with the following settings:

- [ ] Database connection URL
- [ ] Database username and password

*Remote access to server running workflow-connector*

It is necessary to have remote access to the server where the workflow-connector web service is running during the initial provisioning phase.

- [ ] Preferred: SSH access using public/private key (Including VPN connection parameters if applicable)