# Duavia Core

Shared source for the [PHP](https://github.com/duavia/duavia-php) and [JavaScript](https://github.com/duavia/duavia-js) editions. The PHP edition carries this source directly. The JavaScript build pins it through its core submodule. Use the edition repositories to install an HTTP server.

| Directory | Shared components |
|---|---|
| admin, locales | React Admin Center and translations |
| runtime/duavia | Authorization, mappings, CDC, delivery, MCP, partner portal, reconciliation, business logic and SDK generation |
| runtime/sql | Installation and migration definitions |
| contracts | Public API schemas and input validation |
| connector | MySQL change readers |
| deploy | Installer, standards and shared engine image |

Use the [integration guide](docs/integrations.md) for deployment requirements. Submit changes to the common files in the [source repository](https://github.com/duavia/duavia-php). Both editions should use the same revision of the shared modules.
