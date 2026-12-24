<img src="assets/logo.png" alt="Panoner" width="96">

# Panoner plugin

Panoner is a website platform for businesses. This plugin connects your AI app to your Panoner account, so you can look after your website by chatting.

## What you can do

- **Business details:** read and update contact details, working hours and branches.
- **Site design:** edit the home page, colors and fonts on a draft copy, preview it, and publish it after you confirm.
- **Pages and blog posts:** write them; new ones stay hidden until you make them visible.
- **Menus, policies and search appearance:** read and update them.
- **Customers:** find, add and update customer records.

Example requests:

- "Check my business details and tell me what is missing."
- "Change our Saturday closing time to 17:00."
- "Draft a blog post about our services and keep it hidden."

## Connect

1. Install the plugin.
2. Sign in with your Panoner account when your app asks for it.
3. Choose which businesses to connect and whether changes are allowed.

You need a Panoner account with at least one business. You can create one at [panoner.com](https://panoner.com). The Panoner interface is currently in Turkish.

To add the server by hand, use this configuration:

```json
{
  "mcpServers": {
    "panoner": {
      "type": "http",
      "url": "https://panoner.com/api/mcp"
    }
  }
}
```

## Network and permissions

| | |
|---|---|
| MCP server | `https://panoner.com/api/mcp` (Streamable HTTP) |
| Sign-in | OAuth 2.1 with PKCE. No API key is needed or stored in this repository. |
| Access | Only the businesses you choose. Your role in each business still applies. |

The plugin contains configuration only: no hooks, no scripts and no local code.

Changes to business details, pages, menus, policies and customers are saved immediately. Changes to the site design are made on a draft.

## Limitations

Payments, plan and domain changes, team management and permanent deletion are not available through this connection.

## Links

- [Website](https://panoner.com)
- [Support](https://panoner.com/contact)
- [Privacy policy](https://panoner.com/legal/privacy)
- [Terms of service](https://panoner.com/legal/terms)

The files in this repository are under the [MIT License](LICENSE). The Panoner name and logo belong to MGZR LLC and are not covered by it.
