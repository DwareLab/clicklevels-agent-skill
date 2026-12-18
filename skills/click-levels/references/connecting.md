# Connecting to Click Levels

The MCP server speaks **Streamable HTTP** in stateless mode: every call is one `POST` with a JSON-RPC body.

| Address | Key | What you get |
| --- | --- | --- |
| `https://<api host>/mcp` | Workspace key (`ocrm_…`) | Every workspace tool, in the key's account |
| `https://<api host>/mcp/agency` | Agency key (`ocrm_agency_…`) | Agency tools plus every workspace tool with `clientId` |
| `https://<api host>/mcp/agency/clients/<clientId>` | Agency key | One client's workspace tools, without `clientId` |

The API host is the one shown in the CRM under **Settings → API** (agencies: the agency's API settings). Send the key as
`Authorization: Bearer <key>`, or as an `x-api-key: <key>` header.

The quickest way to connect is the **Connect your AI** button in the CRM: it makes a key for your app and sets it up.
For Claude Code by hand:

```bash
claude mcp add --transport http click-levels https://<api host>/mcp \
  --header "Authorization: Bearer ocrm_…"
```

## What a key can do

- A key acts as the person who made it, with their role (owner, admin or member) and the account's plan. Tools of
  modules the plan leaves out are not listed at all.
- A key can be **read-only**, limited to some **areas** (contacts, conversations…), or set to **expire**. A tool the key
  may not use is hidden or answers with an error. Ask the user for a key with more access rather than working around it.
- Tools that add people or make admins need a key without limits.
- Agency keys reach only the clients the key's person can open, and their writes appear in the agency's audit log.

## If the tools don't show up

- **No tools at all:** the address or key is wrong, or the key was deleted or expired. Make a new key in the CRM.
- **Some tools missing:** the plan or the key's limits leave them out (see above).
- **Too many tools for the client:** some apps load tools on demand; search for them by name (for example `get_guide`).
- **"Too many requests":** the limit is 300 calls a minute per key. Wait a minute and use bulk tools.
