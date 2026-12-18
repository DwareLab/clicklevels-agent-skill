# Sites and funnels

Read `get_guide(["sites", "menus", "elements"])` (and `"funnels"` for a funnel) before you build: the guide is the
source of truth. This page is the short version and the mistakes agents make most often.

## The shape of a site

- A site has pages addressed by path (`/`, `/about`, `/pricing`). Each page is HTML: a whole document or just the body.
- **Tailwind CSS v4 is built in.** Never add it yourself. Use the site theme's utilities so the owner can restyle it:
  `bg-primary`, `text-muted`, `font-heading`, `rounded-theme` (the theme is set with `update_site`).
- Link between pages with absolute paths (`/about`).
- Pages are **drafts** until `publish_site`. Show the user `get_preview_url` first.
- `upsert_page` creates or replaces a page; `edit_page` makes a small change; `get_page_layers` and
  `edit_page_elements` move, restyle or insert blocks without rewriting the page.
- A funnel is a site of kind "funnel" whose pages are ordered steps (optin, sales, order, upsell, downsell, thank you).
  `create_funnel` starts with working steps; reshape them with `upsert_funnel_step`. Every page tool also takes a
  funnel id as `siteId`.

## Use the building blocks

| Need | Use | Not |
| --- | --- | --- |
| Navigation | `create_menu`, then `set_site_header_footer` or `place_menu` | a hand-written `<nav>` |
| Header and footer on every page | `set_site_header_footer`, `set_header_footer_defaults` | copying a header into each page |
| Sections (hero, pricing, CTA…) | `list_element_library`, `get_library_element`, `create_element`, `place_element` | sections written from scratch when a designed one fits |
| Lead form, survey, quiz | `create_form`, then `place_form` | a raw `<form>` posting somewhere |
| Booking | `place_booking_calendar` (calendars from `list_calendars`) | an embedded third-party calendar |
| Popup | `create_popup` | a script-built modal |
| Blog | `create_blog_post` | a page per post |
| Products and checkout | `create_product`, funnel order steps, `set_store_site_path` | hand-coded prices and buttons |
| Fonts | `search_google_fonts`, `add_site_font` | a `<link>` in every page |
| Privacy policy and terms | `add_legal_pages` | invented legal text |

Built-in blocks stay editable in the CRM, track leads and keep working when the owner changes their settings.

## Things that break pages

- **Don't hide content until a script shows it** (opacity 0 until a class is added): the visual editor doesn't run page
  scripts, so the owner sees a blank page. Use `data-ocrm-animate` for scroll effects and `data-ocrm-countdown` for
  countdowns.
- **Write content in the HTML**, not built by a script.
- **Use merge tags for business details:** `{{custom_values.phone}}`, `{{custom_values.address}}`
  (`list_custom_values`, `set_custom_value`) instead of typing them.
- **Payments need a connected gateway.** The owner connects it in the CRM; never ask them to paste payment keys into the
  chat. Build the funnel anyway and tell them what to connect.
