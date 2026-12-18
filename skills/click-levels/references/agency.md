# Working for an agency

On the agency server (`/mcp/agency`) you act as an agency user across the agency's client accounts ("clients"). Read
`get_guide(["agency", "agency-settings"])` first.

## Pick the right client

- `list_clients` (search by name), then `get_client` for its plan, billing status, modules and usage.
- Every workspace tool takes a required `clientId`. Use the same `clientId` for the whole task, and say which client you
  worked in when you report back.
- When the user names a client loosely ("the dentist"), show the matches and ask rather than guess.
- To work in one client for a long session, connect `/mcp/agency/clients/<clientId>`: the same tools without `clientId`.

## Agency tools

- **Clients:** `create_client`, `update_client` (rename, time zone, suspend and resume), `bulk_client_action`.
- **Plans and modules:** `get_module_catalog`, `list_plans`, `create_plan`, `assign_plan`, `set_client_overrides`. A
  client's plan decides which tools work inside it; a tool of a module the plan leaves out answers with an error.
- **Snapshots** copy one client's setup to others: `create_snapshot`, `load_snapshot`.
- **SaaS and health:** `get_saas_metrics`, `get_account_health`, `get_client_wallet`.
- **Unified inbox** across every client: `list_inbox`, `get_conversation`, `reply_to_conversation`.
- **Anything else:** `list_agency_api_routes`, then `agency_api_request`.

## Care

- Changes to plans, wallets, suspensions and snapshots affect clients' businesses and billing: confirm each one with the
  user before you make it.
- Adding people (`add_agency_user`, `add_client_user`, `create_client` with an owner email) needs a key without limits,
  and never makes admins.
- Your writes are recorded in the agency's audit log under the key's person.
