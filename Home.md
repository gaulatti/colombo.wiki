# Colombo

Colombo lets photographers send pictures straight from the camera to their newsroom's CMS. The camera signs in over FTP with a key from the CMS; Colombo stores each picture safely, delivers it to the newsroom's storage, and tells the CMS which assignment it belongs to.

It works with any CMS that implements the [CMS contract](CMS-Integration).

## I'm a photographer

- [Camera setup](Camera-Setup): what to enter in the camera, what "sent" means, and what to check when it fails

## I'm connecting a newsroom

- [CMS contract](CMS-Integration): the requests your CMS must answer
- [CMS recipes](CMS-Recipes): how to build them, with WordPress and standalone examples
- [Tenant management](Tenant-Management): register a newsroom and its username
- [HTTP upload](HTTP-Upload): send pictures from an app and follow their delivery

## I run the server

- [Deployment](Deployment): network, storage volume, certificates, releases
- [Configuration](Configuration): environment variables, health, and metrics
- [MCP](MCP): read-only access for AI clients

## I work on Colombo

- [Architecture](Architecture): how a picture moves through the process, failures, and retention
- [Development](Development): run it locally, send a test picture, run the tests
- [CI and approval](CI-and-Approval): review, merge, and wiki automation

The previous Java version is on the [`archive/v1-java`](https://github.com/gaulatti/colombo/tree/archive/v1-java) branch.
