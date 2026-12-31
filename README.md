# Duavia Core for REST API integration and two-way data sync

Duavia Core maps existing database tables to API objects, checks partner permissions and tracks delivery of changes in both directions. It includes the React Admin Center, OpenAPI contracts and MySQL change data capture (CDC) readers.

To run Duavia, install the [PHP edition](https://github.com/duavia/duavia-php), [JavaScript edition for Node.js](https://github.com/duavia/duavia-js) or [Java edition for Spring Boot](https://github.com/duavia/duavia-java). PHP includes the shared source directly. JavaScript and Java pin it through the core submodule.

| Directory | Shared components |
|---|---|
| admin, locales | React Admin Center and translations |
| runtime/c | C coordinator, setup, schema preparation and recovery, built and operated without Go or Python |
| runtime/native | Go coordinator, setup, schema preparation and recovery, built and operated without Python |
| runtime/duavia | Authorization, mappings, CDC, delivery, MCP, partner portal, reconciliation, business logic and SDK generation |
| runtime/sql | Installation and migration definitions |
| contracts | Public API schemas and input validation |
| connector | C and Go workers for capture, processing, retries and delivery |
| deploy | Installer, standards and shared engine image |

In any edition, run `sh duavia doctor --native --connector c` on the target Linux host before a native C installation. Both `install` and `upgrade` check dependencies for the selected connector and deployment mode. See the [host requirements](https://github.com/duavia/duavia-php/blob/main/docs/operations.md#select-a-host) and [integration guide](docs/integrations.md). Submit changes to the common files in the [source repository](https://github.com/duavia/duavia-php). All three editions should use the same revision of the shared modules.
