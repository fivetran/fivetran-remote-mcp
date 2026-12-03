# Fivetran Remote MCP Server

The Fivetran remote MCP server is in public preview. Point your AI client at `https://api.fivetran.com/mcp`, sign in to Fivetran in your browser, and you're connected. There are no API keys to mint, store, or rotate.

This repository holds the plugin manifest for that server: `plugin.json`, `mcp.json`, and the logo. The server itself is hosted by Fivetran, so there is nothing here to run or deploy. See the [Fivetran MCP server documentation](https://fivetran.com/docs/mcp-server) for setup and details.

Use it to work with your Fivetran environment and ask questions like "when did my Postgres connection last complete a sync?" or "are any of my connections broken?"

## How access works

Every request runs as the person who signed in, with their own Fivetran permissions. A Fivetran account administrator enables the MCP server and sets how far AI clients can go, so the actions available to you depend on both that account-level scope and your own role.

Write and delete operations carry advisory instructions telling the client model to confirm with you before executing. Whether confirmation actually happens depends on the client model following those instructions; the server does not enforce it.

## Using the tools

The server exposes two discovery tools plus one execution tool for each allowed resource/action pair:

- `list_endpoints` discovers API endpoints. Call it without arguments for category counts, with `category` to list a resource such as `connections`, or with `search` to find endpoints by name, summary, or path.
- `get_schema` returns the parameters, request body, and response schema for an endpoint. For connection and destination create/modify endpoints, pass `service` (for example, `postgres`) to include the service-specific configuration fields.
- `<resource>_<action>` tools execute endpoints in that group. Examples include `connections_read`, `connections_write`, and `destinations_delete`. Pass the endpoint `name` plus any `path_params`, `query`, or `body` values required by its schema.

A typical workflow is:

1. Discover an endpoint with `list_endpoints(category="connections")` or `list_endpoints(search="sync")`.
2. Inspect it with `get_schema(name="sync_connection")`.
3. Execute it with the matching tool, for example `connections_write(name="sync_connection", path_params={"connectionId": "..."})`.

## Example questions

- "What connections are failing?"
- "When did the Salesforce connection last sync?"
- "Show me all connections in the Production group"
- "What destinations do we have configured?"

## Remote or local

The remote server always matches the live Fivetran API, and browser sign-in means no credentials to manage. It's the right choice for most people.

If a browser sign-in isn't practical, as in scripts and CI, run the [local MCP server](https://github.com/fivetran/fivetran-mcp) yourself and authenticate with a Fivetran API key. Its API schemas are a snapshot refreshed whenever that repository is updated.

## Plugins

We have plugins that build on this server to make complicated tasks easier. Each lives in its own repository with its own README.

- **[copy-connections](https://github.com/fivetran/copy-connections)**. Copy existing Fivetran connections to a new destination. Keep their configs and schemas intact or modify them as you like.

## Support

- [Fivetran MCP server documentation](https://fivetran.com/docs/mcp-server)
- [Fivetran Support](https://support.fivetran.com/hc/en-us)

## License

MIT
