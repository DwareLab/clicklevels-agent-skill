---
name: click-levels
description: "Work in a Click Levels CRM through its MCP server. Use whenever the Click Levels tools are connected (tools such as get_guide, list_contacts, search_contacts, create_site, create_workflow, list_clients or agency_api_request), or when the user asks you to do something in their Click Levels CRM or agency account: contacts, deals, conversations, calendars and bookings, invoices and payments, the store, email and SMS campaigns, forms, websites and funnels, workflows, reports, or client sub-accounts."
---

# Click Levels CRM

Click Levels is an all-in-one CRM. Its MCP server gives you thousands of tools that act in the CRM **as the person whose
API key you were given**, with their role, their plan and its limits. What you do is real: messages reach real people,
payments move real money, and published pages go live.

## First, find out where you are

There are two servers. Look at the tools you have:

- **Workspace server** (`/mcp`): one CRM account (a "workspace"). Tools such as `list_contacts` take no `clientId`.
- **Agency server** (`/mcp/agency`): an agency that runs many client accounts. It has agency tools (`list_clients`,
  `get_client`, `create_client`, plans, snapshots, the unified inbox) **and** every workspace tool with a required
  `clientId`. Call `list_clients` first and pick the client the user means; ask when it is not clear.
  `/mcp/agency/clients/<clientId>` serves one client's tools without `clientId`.

The server's own instructions are a short index. **Before you work in an area, call `get_guide` with its topic** (or a
list of topics): it holds the full, current rules for that area. `get_guide` with no topic lists every topic. Some
clients also show the topics as resources at `guide://<topic>`. Read the guide rather than guessing from tool names.

Good first calls for common areas:

| The user wants | Read first |
| --- | --- |
| A website, landing page or blog | `get_guide(["sites", "menus", "elements"])` |
| A sales funnel or checkout | `get_guide(["funnels", "commerce"])` |
| A form, survey or quiz | `get_guide(["forms", "engagement"])` |
| An automation | `get_guide("workflows")`, then `get_workflow_catalog` |
| Deals and pipelines | `get_guide("deals")` |
| Calendars and bookings | `get_guide("scheduling")` |
| Anything without its own tool | `get_guide("api")`, then `list_api_routes` |
| Agency work (clients, plans, SaaS) | `get_guide(["agency", "agency-settings"])` |

The topic list changes as the product grows: if a name above is refused, the error lists the topics there are.

## How to work

1. **Look before you change.** List or search first (`search_contacts`, `list_deals`, `list_sites`…), then get the one
   record by id, then change it. Never invent ids: they come from earlier answers.
2. **Use the built-in building block, never a hand-made copy.** On pages, navigation is `create_menu` +
   `set_site_header_footer`, not a hand-written `<nav>`; forms are `create_form` + `place_form`; booking is
   `place_booking_calendar`; popups are `create_popup`; blog posts are `create_blog_post`; legal pages are
   `add_legal_pages`. Built-in blocks stay editable in the CRM and capture leads; hand-coded ones do neither.
3. **Drafts first.** Sites and funnels are drafts until `publish_site`; show the user `get_preview_url` before you
   publish. Workflows are drafts until `publish_workflow`. Prefer the safe way to try things: `send_campaign_test`,
   `test_workflow` and workflow test mode (`start_workflow_test_run`), `preview_email_template`.
4. **Business details are merge tags.** On pages and in messages use `{{custom_values.<key>}}` (see
   `list_custom_values`) and `{{contact.first_name}}` rather than typing a phone number, address or offer that the owner
   may change.
5. **Prefer typed tools; fall back to `api_request`.** Every screen of the CRM is backed by the REST API. When no tool
   fits, `list_api_routes` (filter with a prefix such as `/seo`) and call it with `api_request` (or
   `agency_api_request` for agency routes).
6. **Keep answers small.** Lists are paged: pass filters and limits instead of pulling everything, and summarise for the
   user rather than pasting raw JSON.

## Ask the user before anything you can't take back

Get a clear yes, naming what will happen, before you:

- send anything to people: `send_message`, `reply_to_conversation`, `send_bulk_email`, `schedule_campaign`,
  `send_invoice`, `send_document`, `send_review_requests`, a WhatsApp or SMS campaign, a voice-agent call;
- move money: `charge_saved_card`, `refund_payment`, `record_invoice_payment`, `buy_phone_number`, payouts;
- go live: `publish_site`, `publish_workflow`, `publish_social_post`, `start_chat_ai_campaign`;
- delete, merge or overwrite: any `delete_*`, `merge_contacts`, `set_workflow_definition`, bulk updates.

Reading, searching, drafting and previewing need no confirmation. When a request is ambiguous about scope ("email my
leads"), say how many people it reaches (`count_audience`) and ask.

## When a tool says no

Errors come back as text starting with `Error:`; they are meant to be read.

- **A missing tool** means the account's plan leaves that module out, or the API key is read-only or limited to some
  areas. Tell the user which part of the CRM it needs; don't try to reach it another way.
- **Validation errors** name the fields that were wrong: fix them and try once more.
- **Limits:** 300 requests a minute per key. Batch with the bulk tools (`tag_contacts`, `bulk_update_deals`,
  `enroll_contacts`…) instead of looping one record at a time.

## More

- [references/connecting.md](references/connecting.md): connecting an agent, keys and their limits.
- [references/sites-and-funnels.md](references/sites-and-funnels.md): building pages that stay editable.
- [references/workflows.md](references/workflows.md): building and testing automations.
- [references/agency.md](references/agency.md): working across an agency's clients.
- [references/recipes.md](references/recipes.md): common requests, step by step.
