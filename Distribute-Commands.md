# Distribute Commands

**Hydrogen CLI** is packed with a set of `Distribute` commands to configure WSO2 Servers (precisely API Manager) with supported deployment patterns. The server specific commands are seperated with a tag to ignore the ambiguity and to focus on specific deployment configurations

- [Distribute Commands](#distribute-commands)
  - [Distribute APIM Commands](#distribute-apim-commands)

Help commands are integrated to list all supported sub-commands and flags which are related to each deployment configurations. Given below is the help command for the Distribute

```sh
$ hydrogen distribute --help
---
Configure WSO2 platforms for different distributed setups

USAGE
  $ hydrogen distribute [COMMAND]

DESCRIPTION
  ...
  Configure WSO2 platforms with available distributed setups based on your requirements

  Use the following command to list all available 'Distribute' related commands
  $ hydrogen distribute --help

COMMANDS
  distribute:apim  Configure WSO2 API Manager products for distributed deployments with supported config models
```

## Distribute APIM Commands

APIM Distribute commands (subjected by `distribute:apim`) are provided to help and configure deployment configurations of WSO2 API Manager supported deployment patterns (example: `IS-KM`, `Multiple GW`, and `Distributed`). The APIM Distribute command contains the following flags to configure the WSO2 API Manager servers

- `--distributed` : Distributed flag to configure 5 node distributed setup
- `--is-km` : IS-KM flag to configure API Manager with Identity Server as Key Manager
- `--publish-multiple-gateway` : Publish-Multiple-Gateway flag to configure API Manager and seperate GW nodes

Execute the following `--help` command to list the supported flags, options and examples on how-to use the `distribute:apim` command

```sh
$ hydrogen distribute:apim --help
---
Configure WSO2 API Manager products for distributed deployments with supported config models

USAGE
  $ hydrogen distribute:apim [FLAG] [ARG]

OPTIONS
  -C, --config=config                   JSON configuration path
  -D, --distributed                     deployment setup for distributed setup
  -I, --is-km                           deployment setup for identity server as key manager
  -M, --publish-multiple-gateway        deployment setup for publish through multiple-gateways
  -c, --container                       create a docker container for the datasource

  -d, --datasource=mysql|postgre|mssql  (required) [default: mysql] the type of datasource. refer to the
                                        supported options below

  -g, --generate                        create database and tables in the docker container

  -n, --count=count                     number of gateway nodes to be configured for publish-multiple-gateway
                                        layout

  -v, --version=2.6                     (required) [default: 2.6] version of the WSO2 API Manager

DESCRIPTION
  ...
  Configure WSO2 API Manager products for distributed deployments and setups based on your requirement

EXAMPLES
  Setup Publish through Multiple Gateway deployment with 2 Gateway Nodes and a AIO
  $ hydrogen distribute:apim --publish-multiple-gateway --count 2
  Setup Identity Server as Key Manager with API Manager and Postgre datasource container
  $ hydrogen distribute:apim --is-km --datasource postgre --container --generate
```
