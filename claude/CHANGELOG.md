# Release notes

## 0.2.7 — candidate

- The Claude build connects to `https://api.codepress.dev/mcp/sites/account`,
  which asks the person to sign in to CodePress when it connects and publishes
  every site straight into their account. Its plugin manifest names that one
  server, and the plugin folder has no shared server list for Claude Code to
  add.
- The Claude build carries its own README and `publish-site` and
  `migrate-site` skills, written for signing in before publishing, and leaves
  out the ChatGPT submission notes.
- Cursor reads its own server list, which still connects to
  `https://api.codepress.dev/mcp/sites`.
- ChatGPT and Codex are unchanged: the OpenAI ZIP keeps the same endpoint,
  skills and README, with only the version and release notes changed.

## 0.2.6 — candidate

- The public export (the `plugins/codepress-sites` folder of
  `quantfive/codepress-plugins`) no longer carries the ChatGPT and Codex
  `plugin.json` and `mcp.json`; the Claude plugin directory refuses another
  tool's server list from an unverified publisher. ChatGPT and Codex install
  the OpenAI ZIP, which keeps both files with only the version and release
  notes changed.
- Adds a 1024 px square CodePress mark as the Claude directory listing icon.
- Sign-in and the endpoint are unchanged from 0.2.5.

## 0.2.5 — candidate

- `claim_guest_site` is now `destructiveHint: true` (still not read-only, open
  world and idempotent by `operation_id`). A claim ends the site's guest edit
  key and Manage link and moves its public address to an App in the account,
  and no tool undoes it. Clients that honour the hint ask before claiming,
  which matches the skills' rule of claiming only on the person's yes. This
  clears the OpenAI plugin portal finding on 0.2.4.
- Every other tool was checked with the same test (does the call end, revoke or
  replace something the person had, in a way the tools cannot take back); none
  besides the claim changes.
- Version 0.2.5 sits above the 0.2.4 uploaded to the OpenAI portal outside this
  repository.

## 0.2.3 — candidate

- Audit all 28 public Sites MCP tools and correct their hints for public release
  replacement, private report overwrite, upload finalization, linked content
  preparation, guest creation and App updates.
- Document each tool's four boolean hints and the behavior behind them in the
  OpenAI reviewer inventory.
- `create_guest_site` takes an optional `owner_email`. Both skills offer, before
  the first create, to email the private Manage link to the person and send the
  address only with their consent; the address receives the link once.
- New protected tool `claim_guest_site` (scope `apps:write`): the signed-in
  person keeps a guest site in their personal workspace from inside the chat,
  using the site's private manage capability. Both skills offer it once after
  the first publish and claim only on the person's yes.
- `claim_guest_site` takes an optional `organization` (slug or id). Without it
  the site lands in the sign-in's default workspace, or the account's primary
  workspace; only an account with no workspace gets a new Personal workspace.
  The result adds `app_name` (from the page's `<title>`, else `Site <id>`) and
  `organization_name`. Both skills ask which workspace when the person has more
  than one, and point to App Settings → Transfer app for moving it later.
- Guest refusals now return a per-code `next_action` naming the concrete next
  step, and `get_site_account_next_steps` lists the in-chat claim first.
- New no-auth tool `request_guest_site_manage_link` (`site`) emails a fresh
  Manage link for an unclaimed site to the address saved at creation, and only
  there. Its answer is identical for every request. Both skills offer it when
  the chat has lost the manage key and Manage link; the `next_action` for
  `guest_capability_invalid` and `guest_site_unavailable`, and
  `get_site_account_next_steps`, name it. Nothing asks the person to paste a
  Manage link into the chat.

## 0.2.2

- Both skills lead no-compiler clients to `upload_guest_site_files` with a
  complete tool-argument example (`files: [{path, text}]`) and a separately
  labelled same-site captured-asset example (`capture_artifact: {capture_id,
  artifact_id}`), before the ZIP archive path. They state that `files` is an
  array in tool arguments and that the path-keyed `files` maps belong only inside
  the ZIP manifests. Two real ChatGPT runs had sent the manifest map shape first.
- Clients without a cryptographically secure generator call
  `prepare_guest_site_creation` (#22952) once before the first create and pass
  its private `operation_id` and `retry_secret` unchanged; they never type or
  invent the secret, and stop with an explanation when neither is available.
- The small-file path documents the page routes from #22950: `index.html` is
  `/`, `about.html` is `/about.html`, `about/index.html` is `/about/`, and an
  authored `404.html` is the not-found page.
- Both skills add an "Edit a claimed site" section for `update_app_content`
  (#22960): send the complete file set from a fresh source read, let the server
  write the route manifest, and retry identical input with the same operation
  ID after `operation_retry_required` or `app_update_pending`. An
  `operation_id_conflict` is not treated as proof of changed input, because a
  server from another release can return it for an identical request: the
  agent keeps the original ID and payload, checks status and stops if it cannot
  settle the earlier update. They say that a
  claimed site never edited this way may still serve extra pages as downloads.
- `create_guest_site` instructions use the new optional private `retry_secret`:
  one random lowercase UUIDv4 per new site, reused with the same operation ID
  only for identical retries, kept out of every reply, page and report. After a
  successful creation the agent keeps that site for uploads, capture and
  recovery; a later failure never creates another site. If a server rejects the
  field, the agent reports the compatibility problem.
- The migrate skill tells the agent to keep reading capture text from the
  returned `next_offset` until it is `null`; a chunk can be shorter than the
  requested limit.
- **Requires the backend with `retry_secret` (#22938), preparation (#22952),
  multipage small-file routes (#22950) and claimed static routes (#22960).** Deploy the server before distributing
  this package. Older packages keep working against
  the new server with same-network recovery only.
- Same endpoint, mixed authentication with DCR, `commerce: false`,
  `countries: []`, listing text, identity, support and legal links, assets and
  all five positive and three negative review cases.

Not yet real client verified. No portal upload, rescan, submission, review,
approval or publication is claimed.

## 0.2.1 — candidate

- Rewrite the OpenAI listing `longDescription` around publishing static sites,
  authorized migration, source ownership and editing a claimed App. It no
  longer mentions pricing, free hosting or subscriptions, which the OpenAI
  portal metadata scan flagged on 0.2.0. The truthful pricing facts stay in
  `review.commerce_description`.
- The API host now serves the OpenAI Apps domain-verification response at
  `https://api.codepress.dev/.well-known/openai-apps-challenge` (a backend
  change, not part of this package).
- Same endpoint, mixed authentication with DCR, `commerce: false`, countries,
  identity, support and legal links, skills, review cases and file inventory.

Not yet real client verified. No portal rescan, submission, review, approval,
publication or publisher verification is claimed.

## 0.2.0 — candidate

- Add `review.commerce_description`: the plugin publishes and claims free
  sites, has no purchase, checkout or subscription tools and does not sell
  hosting. `commerce` stays false.
- Add `publication.release_notes` and `publication.countries: []`: the owner
  approved all OpenAI-supported countries with no added restrictions. Demo
  recording, portal publisher verification and reviewer access stay absent.
- Rewrite the review prompts naturally; each negative case now states its
  setup, expected response and prohibited tool use.
- The post-claim case uses the advertised App source tools
  (`list_app_source_files`, `read_app_source_file`, `update_app_content`,
  `get_app_content_update_status`) instead of implying `update_app` edits source.
- Remove paid hosting prices and upgrade prompts from the skills, README,
  walkthrough and the public Sites claim guidance. Claimed sites stay free on
  their CodePress address; custom-domain pricing and entitlements are unchanged.
- Support link is now <https://codepress.dev/support>.
- Same endpoint, mixed authentication, identity, skills and file inventory.

Not yet real client verified. No portal validation, submission, review,
approval, publication or recorded demonstration is claimed.

## 0.1.0 — candidate

- Package the existing publish-site and migrate-site workflows byte for byte.
- Declare one remote mixed-auth connection for guest publishing and protected
  account App work after OAuth; ordinary account MCP remains separate.
- Generate OpenAI Agent Plugins and claude.ai remote-plugin layouts from one
  authored configuration, with deterministic ZIPs and a minimal public export.
- Provide source/file digests, allowlist validation and a local secret scan.
- Include consumer guidance, review cases and an unrecorded walkthrough script.
- Claimed sites stay free on their CodePress address. Unclaimed guest sites
  still expire.

Not yet real client verified. No portal validation, submission, review,
approval, publication, public repository or recorded demonstration is claimed.
