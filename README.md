# Duavia Core for REST API integration and two-way data sync

Duavia Core maps existing database tables to API objects, checks partner permissions and tracks delivery of changes in both directions. It includes the React Admin Center, OpenAPI contracts and MySQL change data capture (CDC) readers.

To run Duavia, install the [PHP edition](https://github.com/duavia/duavia-php) or the [JavaScript edition for Node.js](https://github.com/duavia/duavia-js). PHP includes the shared source directly. The JavaScript build pins it through its core submodule.

| Directory | Shared components |
|---|---|
| admin, locales | React Admin Center and translations |
| runtime/native | Go coordinator for C and Go installations, including setup and maintenance without Python |
| runtime/duavia | Authorization, mappings, CDC, delivery, MCP, partner portal, reconciliation, business logic and SDK generation |
| runtime/sql | Installation and migration definitions |
| contracts | Public API schemas and input validation |
| connector | C and Go workers for capture, processing, retries and delivery |
| deploy | Installer, standards and shared engine image |

Use the [integration guide](docs/integrations.md) for deployment requirements. Submit changes to the common files in the [source repository](https://github.com/duavia/duavia-php). Both editions should use the same revision of the shared modules.
