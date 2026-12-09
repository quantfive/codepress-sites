# CodePress Sites

The CodePress Sites plugin for Claude: build and publish static websites into
your CodePress account, migrate a public site you are authorized to change, and
keep editing it from the same conversation.

**Version 0.2.7.** The plugin source is in [claude/](claude/): its manifest,
two skills, changelog, license and README. The Claude directory reads the
`claude` folder on the `distribution` branch. This repository does not mean the
directory has approved or published the plugin.

## Connect

The plugin connects to one remote MCP server,
`https://api.codepress.dev/mcp/sites/account`. It asks you to sign in to
CodePress when it connects, and every site it publishes is created in your
CodePress account as an App, with no expiry on its CodePress address. Choose
only the workspace you intend to authorize. See [claude/README.md](claude/README.md)
for installation and the full workflow.

The CodePress app in ChatGPT is published separately and is not built from this
repository.

## What the tools can change

- **Publish:** `publish_guest_site` and `publish_website` make a site publicly
  visible on the internet; `update_app_content` and `update_app` can republish
  new content or unpublish an App.
- **Delete:** `delete_guest_site` takes a site offline and schedules its stored
  files for deletion. It needs the site's private manage key and an explicit
  request from you.
- **Change access:** `claim_guest_site` moves an earlier site into your account,
  after which only your account's App permissions can change it; `update_app`
  can change who in your workspace can open an App (the whole workspace or
  specific people) and rename it.
- **Send:** `request_guest_site_manage_link` emails a new private Manage link for
  an earlier site to the address saved when it was made, at most once an hour.
  No other tool sends messages.

No tool takes payment, buys anything or changes your CodePress plan.

## Supported content

The service hosts static HTML, CSS and browser JavaScript, or the static output
of supported client builds. It does not run an always-on server or a database.
The agent uses its own tools, model account and usage limits for generation and
builds. Publish only content you intend to make public, and migrate only
sources you are authorized to use.

## Provenance

[claude/EXPORT.json](claude/EXPORT.json) lists every file in the plugin with
its byte hash and the canonical source revision it was built from. The root
[EXPORT.json](EXPORT.json) covers this whole repository. Backend code,
credentials and monorepo history are not included.

## Privacy and support

[Privacy policy](https://codepress.dev/privacy) · [Terms](https://codepress.dev/tos) · [Support](https://codepress.dev/support) · [CodePress](https://codepress.dev/)

Contact **support@codepress.dev** with an error code and the public site
address. Never include credentials.

## License

The [MIT license](LICENSE) applies only to the files listed in this
repository's inventories. It grants no rights to other CodePress source, the
hosted service or trademarks.
