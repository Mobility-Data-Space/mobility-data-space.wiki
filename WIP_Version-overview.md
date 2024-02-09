# Current versions and release notes

## DAPS [] - 
Not available 

## Portal [0.3.2] - 2024-01-26

### Overview

Added overview of all registered connectors in the Authority Section and fixed several bugs.

### Detailed Changes

#### Patch

**Bugfixes**

- Fixed an issue where the user could register multiple connectors with identical data (closes [#407](https://github.com/sovity/authority-portal/issues/407))
- Fixed an issue where the user could still access the portal after logout (closes [#425](https://github.com/sovity/authority-portal/issues/425))
- Fixed an issue where rejected users would be shown a blank screen (closes [#562](https://github.com/sovity/authority-portal/pull/562))
- Service partners can now provide connectors again (closes [#587](https://github.com/sovity/authority-portal/issues/587))
- Addressed security issues
  - Updated dependencies
  - Upgraded Keycloak to version 22.0.2

**Other**

- Added an overview of all registered connectors in the Authority Section (closes [581](https://github.com/sovity/authority-portal/issues/581))

**Documentation**

- Moved some lines in the [Productive Deployment Guide](README.md#productive-deployment-guide) to the correct location (closes [#580](https://github.com/sovity/authority-portal/issues/580))

### Known issues

- After logout, if the user leaves the login page and returns to the "previous" login page using the browser's back button, an error will be displayed upon a login attempt. The user can still log in using the appropriate button displayed on the error page

### Deployment Migration Notes

- Keycloak IAM needs to be upgraded to version 22.0.2

_For further information check out our [Productive Deployment Guide](README.md#productive-deployment-guide)._

#### Compatible Versions

- Authority Portal Backend Docker Image: `ghcr.io/sovity/authority-portal-backend:0.3.2`
- Authority Portal Frontend Docker Image: `ghcr.io/sovity/authority-portal-frontend:0.3.2`
- Broker Server: `3.2.0`

## Catalog [v3.2.0] - 2024-01-18

### Overview

Added validated organization information.

### Detailed Changes

#### Minor

- Validated organization information from the Authority Portal is now displayed
- Authority Portal API: Added endpoint for receiving organization metadata

### Deployment Migration Notes

_No special deployment migration steps required_

#### Compatible Versions

- Broker Backend Docker Image: `ghcr.io/sovity/broker-server-ce:3.2.0`
- Broker UI Docker Image: `ghcr.io/sovity/edc-ui:2.3.1`
- Sovity EDC CE: [`7.1.1`](https://github.com/sovity/edc-extensions/releases/tag/v7.1.1)

## LoggingHouse [v1.0.0-beta.1] - 2023-11-23
[Release](https://github.com/ids-basecamp/clearinghouse/releases/tag/v1.0.0-beta.1)

## Release schedule

@MDS