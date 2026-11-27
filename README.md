# UnoPim for Claude

![UnoPim](assets/icon.svg)

Work with a [UnoPim](https://unopim.com) product information management (PIM) catalog from Claude. Search products, write and translate product content, audit catalog quality, and set up attributes, families and categories in conversation. Every action runs as the signed-in UnoPim admin user and is limited by that user's role permissions.

## What the plugin contains

- **The UnoPim connector** (`.mcp.json`): the MCP endpoint of the hosted UnoPim demo at `https://demo.unopim.com/uno-claude-191026/public/mcp/unopim`, over HTTPS with OAuth sign-in. UnoPim runs this server.
- **Three skills** that guide Claude through common catalog work:
  - `catalog-audit`: a read-only data-quality report covering missing required values, thin content, uncategorized and disabled products.
  - `product-enrichment`: drafts names, descriptions, SEO text and translations, shows a before and after view, and saves only after you approve.
  - `catalog-structure`: plans attributes, options, groups, families and categories, and creates them only after you approve.

The plugin contains no scripts, hooks, binaries or package installs. It runs nothing on your machine.

## Install and connect

### Claude on the web, desktop and mobile, and Cowork

1. Add the UnoPim plugin from **Customize > Plugins**. Its skills load right away.
2. Open the plugin's **Connectors** tab and connect the UnoPim connector.
3. Sign in with your UnoPim demo admin account and approve access.

### Claude Code

1. Add the UnoPim plugin from the Claude directory, or run `/plugin` and find it under the directory.
2. Run `/mcp`, select `unopim` and sign in. Your browser opens the UnoPim sign-in and consent screen; sign in with your UnoPim demo admin account and approve access.

The connector runs on the [`unopim/mcp`](https://github.com/unopim/unopim-mcp) package, which is open source under the MIT license. For running UnoPim on your own server, see the [UnoPim documentation](https://docs.unopim.com).

## Example prompts

- "Audit the enabled products in the Clothing family and list the ones missing a description or a required attribute."
- "Write an English and German description for SKU TSHIRT-001 from its existing attributes, show me the changes, and save them after I approve."
- "Create a select attribute `material` with the options cotton, wool and linen, and add it to the General group of the Clothing family."
- "Did last night's product import finish? Show me the rows that failed and why."
- "Which locales and currencies are active on the default channel?"

## Tools

The tools come from the `unopim/mcp` package on the UnoPim server:

| Area | Tools |
| --- | --- |
| Catalog overview | `get_catalog_schema` |
| Products | `search_products`, `get_product`, `upsert_products` |
| Categories | `search_categories`, `upsert_categories` |
| Attributes | `search_attributes`, `upsert_attributes`, `search_attribute_options` |
| Attribute families and groups | `search_families`, `upsert_families`, `search_attribute_groups`, `upsert_attribute_groups` |
| Settings | `search_settings`, `upsert_settings`, `search_currencies`, `upsert_currencies` |
| Import and export jobs | `search_jobs`, `get_job_execution` |

Search and get tools only read data and are annotated as read-only. Upsert tools create or update records in batches of up to 50 and are annotated as destructive, so Claude apps can ask for your approval before running them. The plugin's skills also show you the exact changes and wait for your approval before calling any upsert tool. Job tools only read job status; the plugin cannot start imports or exports. Developer tools such as file access, database queries and log reading are off on the remote endpoint, and this plugin's skills never use them.

## Data handling and privacy

- **Where data goes:** the plugin sends requests only to the UnoPim demo server at `demo.unopim.com`, which UnoPim operates. It sends nothing to any other third party, and it has no analytics or telemetry.
- **What is sent:** the tool requests Claude makes on your behalf, such as search filters, SKUs and product values to save. Responses contain catalog data from the UnoPim demo, which Claude reads to answer you.
- **Sign-in:** OAuth through the UnoPim demo server. The plugin stores no passwords or tokens in its files; Claude stores the OAuth token that the server issues.
- **Storage and retention:** the plugin stores nothing. Values you save through Claude are written to the demo's UnoPim database, like any edit made in its admin panel, and follow UnoPim's retention for the demo. For each create or update call, the server also writes an audit entry (admin user id, IP address and the call's arguments) to its application log. Conversations follow your Claude account's data settings.
- **Personal data:** the tools return catalog data only: products, attributes, families, categories, channels, locales, currencies and import or export jobs. They do not return admin or customer records. Do not enter personal data into the demo catalog.
- **Permissions:** every tool checks the signed-in admin's UnoPim role, and the server refuses tokens of a disabled admin.

See the UnoPim [privacy policy](https://unopim.com/privacy-policy/), [terms of service](https://unopim.com/term-of-service/) and [sub-processors](https://unopim.com/sub-processors/).

## Support

- Issues and questions: [github.com/unopim/unopim-mcp/issues](https://github.com/unopim/unopim-mcp/issues)
- UnoPim documentation: [docs.unopim.com](https://docs.unopim.com)
- Security reports: see the [security policy](https://github.com/unopim/unopim-mcp/blob/main/SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).
