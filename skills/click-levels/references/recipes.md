# Recipes

Short paths for requests that come up often. Each starts with the guide topic to read.

## "Who are my hottest leads?"

1. `get_guide("contacts")`.
2. `search_contacts` or `list_contacts` with filters (tags, owner, created date); `get_contact_score` for lead scores.
3. `get_contact_history` for one person's timeline before you summarise them.

## "Which deals are stuck?"

1. `get_guide("deals")`.
2. `list_pipelines`, then `list_deals` for the pipeline and stage.
3. `get_deal_context` for each one you report on. Offer, don't do: `add_contact_task` or `update_deal` after a yes.

## "Text everyone who booked tomorrow a reminder"

1. `get_guide(["scheduling", "workflows"])`.
2. Usually this should be a workflow (booking reminder pattern in [workflows.md](workflows.md)), so future bookings get
   it too. Offer that.
3. For a one-off: `list_appointments` for tomorrow, show the user the list and the message, then `send_message` per
   person only after a yes.

## "Build me a landing page for the spring offer"

1. `get_guide(["sites", "menus", "elements", "forms"])`.
2. `list_sites` (use the existing site if there is one) or `create_site` with a theme design
   (`list_site_theme_designs`).
3. Sections from `list_element_library`; a lead form with `create_form` + `place_form`; business details as
   `{{custom_values.*}}`.
4. `get_preview_url` → the user looks → `publish_site` after a yes.

## "Send a newsletter"

1. `get_guide("commerce")` (campaigns and email sending) and check the sending setup with `get_mail_deliverability`.
2. `create_email_template` or `list_email_templates`; `create_campaign` with the audience; `count_audience`.
3. `send_campaign_test` to the user, then `schedule_campaign` after a yes.

## "How did we do this month?"

1. `get_guide("insights")`.
2. `get_dashboard` or `get_report` for the period; `get_pipeline_report`, `get_store_sales` as needed.
3. Summarise in a few lines with the numbers that changed most.

## "Chase unpaid invoices"

1. `get_guide("commerce")`.
2. `list_invoices` filtered to overdue; show the list and totals.
3. `send_invoice` (a reminder) per invoice after a yes. Never charge a saved card without an explicit instruction for
   that invoice and amount.
