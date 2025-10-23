# SAP ABAP Backend Setup

This document provides instructions for setting up Keycloak to work with an SAP ABAP backend system using OIDC.

## Prerequisites

- A running Keycloak instance (refer to the [Keycloak with PostgreSQL - Docker Setup](./README.md) for setup instructions)
- Import the realm configuration for SAP ABAP from the `realm-csw-export.json` file into your Keycloak instance

## Configuration Steps

- Get the Keycloak OpenID Endpoint Configuration from the Admin Console, Relm Settings. It looks like this:
  `https://<your-keycloak-domain>/realms/<your-realm>/.well-known/openid-configuration`
  you need the issuer URL from there, which looks like this:
  `https://<your-keycloak-domain>/realms/<your-realm>`
- In the SAP ABAP system start transaction `SOIDC` and create a new OIDC configuration
- The result should look similar to this:
  ![SOIDC Configuration](./images/SOIDC-config.png)

## Testing the Setup

You can use the provided test in the `tests/oidc.http` directory to verify the setup. You need the VS Code Extension "REST Client" to run the tests. Make sure to adjust the `.env` file with your Keycloak and SAP ABAP client details before running the tests. You can use `.env-dist` as a template.