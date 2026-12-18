# Workflows (automations)

Read `get_guide("workflows")` first, then call `get_workflow_catalog`: it lists every trigger and step type with its
branches, and `get_workflow_catalog` with `types` gives the full settings of the ones you use.

## Build

1. `create_workflow` (it starts as a draft).
2. `add_workflow_trigger`, then `add_workflow_step` one step at a time (`after` is the step it follows; `branch` picks a
   path such as `yes`/`no` after a condition, or `replied`/`timeout` after waiting for a reply). Or set the whole graph
   at once with `set_workflow_definition`.
3. Settings with `update_workflow`: re-entry, send window and hours, time zone. Goals with `add_workflow_goal`.
4. Text accepts merge tags: `{{contact.first_name}}`, `{{custom_values.<key>}}`, `{{trigger.<field>}}`.

Look up the ids a step needs before you add it: `list_pipelines` for deal steps, `list_calendars` and `list_sites` for
trigger filters, `list_email_templates` for emails, `list_tags` for tags.

## Test, then publish

- `get_workflow` returns the draft with an outline and any **issues**: fix them all.
- `test_workflow` walks the draft for one contact without sending anything.
- Test mode (`start_workflow_test_run`) runs the draft through the real engine with every message, invoice and webhook
  simulated; read what would have gone out with `get_workflow_test_outbox`.
- `get_workflow_publish_check`, then **ask the user**, then `publish_workflow`. Editing a published workflow changes its
  draft: publish again to apply.

## After it runs

`get_workflow_stats` for totals, `list_enrollments` and `get_enrollment` for what happened to each contact step by step,
`retry_enrollment` for a contact whose run failed, `pause_workflow` to stop it quickly.

## Common patterns

- **Booking reminder:** trigger `booking.created` → wait until a day before `{{trigger.starts_at}}` → send an SMS.
- **Lead follow-up:** trigger `form.submitted` → send an email → wait for a reply → on timeout, send an SMS.
- **Add people by hand:** `search_contacts`, then `enroll_contacts`.
