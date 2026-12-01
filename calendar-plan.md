# JMax native shared calendar

**Proposal / working draft** — 1 December 2026 (America/New_York)  
**Author:** Jeff Welch, for JayMax Restaurant Group (Bert's, Rudd's, and Papa Leone's)  
**Status:** Proposal / working draft, not approved direction. Option 1 (native Supabase calendar) is the design under review. Option 2 (a read-only phone feed) is an add-on, not a requirement for the first build.

![How the JMax calendar works](JMax-calendar-how-it-works.png)

## Why native

We need a shared place for date-specific tasks, events, meetings, deadlines, and reminders so agents and people can sweep the same list in their daily tool calls. That list should live next to the records that create it, not in a separate calendar product.

Supabase is already the system of record. A calendar, in this setup, is a set of dated rows: each one tied to a store, a role, and often a person, and linked back to the delivery, invoice, inspection, or prep run that spawned it. If those rows live in the same database, an agent can ask "what is due today for Bert's, kitchen manager?" in one query, the Today screen can show the same cards, and the owner digest can roll up what is overdue. A commercial calendar would always be a second source of truth we would have to keep in sync, which breaks the data-ownership rule.

Shifts stay in Companion & Scheduling. They appear in the same Today view and the same daily sweep, but the schedule table remains the truth for a shift. The calendar does not copy shifts into a second row.

## What already exists (do not duplicate)

There is no shared calendar table today, and the Companion & Scheduling repo (`JMax---Scheduling-and-Prep-`) is a README only. The planned home for people, roles, shifts, and task completions is the `cs` schema. This design adds `cs.calendar_items` there.

Related tables we will **link to**, not replace:

- **`purchasing.order_calendar`** (Inventory) is a weekly order-and-delivery template (which weekdays Bert's and Rudd's order, when counts and orders are due, which vendors deliver). It is a schedule rule, not a list of dated instances.
- **`prep_inventory.day_tasks`** and **`task_assignments`** are line items on a day's prep or bulk list (a product, a quantity, a person). They stay the truth for prep work.
- **`public.staff_tasks`** is the old Inventory count/prep task portal (types limited to `count` and `prep`). Inventory is already cutting this over to native day tasks. Do not extend it into a company calendar.
- Various `*_events` tables (batch events, transfer events, audit events, policy events) are append-only logs, not a calendar.

New calendar rows point back at those records with `source_table` and `source_id`. Completing a calendar task can close the source record through the module that owns it; the calendar is the sweep layer, not a second write path into Inventory or Accounting.

## Data model

Timezone for every item is `America/New_York`. An item has either a start/end (`starts_at` / `ends_at`) or a due date (`due_on`), or both. Recurrence, when needed, is an iCalendar `rrule` (for example the Mon/Wed/Fri bulk pattern, once that rule is decided).

```sql
-- Lives in Companion & Scheduling (planned cs schema). Sketch only.
CREATE TABLE cs.calendar_items (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  type            text NOT NULL CHECK (type IN
                    ('event','task','deadline','reminder','meeting','inspection')),
  title           text NOT NULL,
  notes           text,
  starts_at       timestamptz,
  ends_at         timestamptz,
  due_on          date,
  all_day         boolean NOT NULL DEFAULT false,
  rrule           text,                          -- optional iCalendar RRULE
  timezone        text NOT NULL DEFAULT 'America/New_York',
  store_id        text NOT NULL,                 -- berts, rudds, papa
  roles           text[] NOT NULL DEFAULT '{}',  -- KM, BPM, BPC, AUD, GM, OWN, …
  assignee_id     uuid,                          -- a person, when assigned
  created_by_kind text NOT NULL CHECK (created_by_kind IN ('person','agent','module')),
  created_by      text NOT NULL,
  source_table    text,
  source_id       uuid,
  status          text NOT NULL DEFAULT 'open'
                    CHECK (status IN ('open','done','skipped','overdue')),
  priority        smallint NOT NULL DEFAULT 0,
  requires_ack    boolean NOT NULL DEFAULT false,
  completed_by    text,
  completed_at    timestamptz,
  snoozed_until   timestamptz,
  created_at      timestamptz NOT NULL DEFAULT now(),
  updated_at      timestamptz NOT NULL DEFAULT now(),
  CHECK (starts_at IS NOT NULL OR due_on IS NOT NULL),
  CHECK (ends_at IS NULL OR starts_at IS NULL OR ends_at >= starts_at)
);

CREATE UNIQUE INDEX calendar_items_source_uidx
  ON cs.calendar_items (source_table, source_id)
  WHERE source_table IS NOT NULL AND source_id IS NOT NULL;

-- When requires_ack is true (meetings, inspections, and any item we mark).
CREATE TABLE cs.calendar_item_acks (
  item_id    uuid NOT NULL REFERENCES cs.calendar_items(id),
  person_id  uuid NOT NULL,
  acked_at   timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (item_id, person_id)
);
```

`overdue` can be stored or computed (`open` and past `due_on` / `ends_at` / `snoozed_until`). The sweep should treat computed and stored overdue the same way.

## RLS by store and role

Row-level security is the second gate, after the MCP server. A kitchen manager at Bert's sees Bert's kitchen items, not Rudd's and not owner-only meetings. A GM sees their store. An owner or operations lead sees every store. An auditor (`AUD`) is read-only.

Company-owned accounts use the agent screen and get the full role kit, still scoped by this RLS. Personal accounts (an owner's own Claude, ChatGPT, or Grok) never query this table directly. They reach it only through the MCP server, as restricted agents: the read tools only, no creates, no completes, no snoozes, and no items that would expose wages or other sensitive details.

## Auto-generation from modules

Modules create dated items when their own records land. People and agents can also add items by voice or by card. Examples:

- An Inventory delivery (from the order-calendar rule: Monday and Thursday PFG and US Foods, Friday US Foods) creates a **Receive and check** task for that morning, assigned to the store's KM.
- The shelf-life rule (still a draft rule) creates a **Day-3 quality check** for the affected batch, due on day three, visible to KM and BPM.
- A scheduled health inspection creates a **Pre-inspection walkthrough** for the GM and KM, with `requires_ack`.
- An Accounting invoice due date creates a **Deadline** for the GM or owner, linked to that invoice.
- A released prep or bulk run creates one calendar item for the run (not one row per recipe line). The line items stay in `day_tasks`. The calendar item is the sweep hook: "today's bulk list is released, go run it."

## MCP tools

| Tool | What it does | Who can call it |
|---|---|---|
| `calendar_today` | Open items for today in the caller's store and role, including due, starting, or still snoozed-until today. Shifts for the same day are included in the payload from Scheduling, not copied into this table. | Company accounts, and restricted personal agents (read). |
| `calendar_upcoming` | The next N days (default seven). | Same as today. |
| `calendar_overdue` | Open items past due, not snoozed, in scope. | Same as today. GM and owner also see escalated items from their stores. |
| `calendar_create` | Add an item. Role and store are forced from the token, not from the prompt. | Company accounts only, within their role. KM/BPM/BPC create store kitchen items. GM creates store-wide items. Owner/OPS may create across stores. |
| `calendar_complete` | Mark done or skipped, stamp `completed_by` / `completed_at`. If the item has a source record, the module's own close path is called; this tool does not write Inventory or Accounting itself. | Company accounts, for items in their scope. Completing someone else's item follows `accept_staff_work` / `edit_staff_work` (OWN, OPS, GM, KM, BPM as in Inventory positions). |
| `calendar_snooze` | Push `snoozed_until` to a later time today or tomorrow. Does not clear overdue history. | Same as complete. |

Every call is audited. Cards and voice never write on their own; a write still needs a confirmation tap.

## Daily sweep and escalation

At open, each agent runs `calendar_today` and `calendar_overdue` for its store and role. It lays the items onto the Today screen as cards, starts with anything overdue, and can speak the list if the employee is hands-busy.

Overdue handling is staged. First the assignee (and the agent) are chased. If it is still open at a set point — proposed: end of that shift, or the next open if it was a close task — the item becomes visible to the store GM. Items that remain open at the next morning roll into the owner digest. Snoozing delays the chase; it does not hide the item from the overdue tool after the new time passes.

## Today screen and owner digest

The employee Today screen already planned in the interface deck is the human view of the same query: today's shifts, tasks, events, notes, and anything overdue. Tap and voice are interchangeable mid-task. Completing a card calls `calendar_complete`.

The owner digest (daily and weekly) is the roll-up: what was due, what was done, what is still open, and what escalated, by store. Owners can ask the owner agent "what did Bert's miss yesterday?" and get the same rows, not a separate report.

## Read-only .ics feed (option 2, add-on)

Once the table exists, we can publish a private subscription link per person (an `.ics` feed) so the same items also appear in Apple or Google Calendar on a phone. The phone is only a viewer. Supabase stays the truth. Completing or editing from the phone app is out of scope. This is optional and can wait until the Today screen is in use.

## Options not chosen

- **Self-hosted CalDAV** (Nextcloud, Radicale, or Baikal): real two-way calendar apps, but another server to run and secure, with the dates sitting outside Supabase, so agents would have to sync them back in.
- **Google or Outlook synced in:** easiest for people, but it puts company dates in a vendor or personal account, which is the split we are trying not to make.

## Build steps

1. Add `cs.calendar_items` and `cs.calendar_item_acks`, with RLS, indexes, and the unique source link.
2. Ship the three read tools (`today`, `upcoming`, `overdue`) on the brain MCP server, and wire the agent open-of-day sweep.
3. Show the same results on the employee Today screen and in the owner digest.
4. Add module hooks so deliveries, draft shelf-life checks, inspections, invoice dues, and released prep runs create items. These hooks write only to `cs`, and they point back at the source record.
5. Ship `calendar_create`, `calendar_complete`, and `calendar_snooze` for company accounts, with confirmation and audit.
6. Optional: the per-person read-only `.ics` feed.

Inventory production writes stay gated on the post–January 3, 2027 cutover. Creating a calendar row in `cs` is not an Inventory write, so the sweep layer can start earlier in read-only or hook-only form.

## Open questions

- Confirm `cs` as the home for this table, once Companion & Scheduling is stood up.
- Do published shifts appear only in the Today query (preferred), or do we also project a read-only calendar item per shift?
- Who may create a meeting that crosses stores, and who must acknowledge it?
- Which item types require an ack (proposed: inspections and meetings)?
- Escalation timing: end of shift, next open, or a fixed hour?
- The day-3 shelf-life rule is still a draft, as is the bulk weekday pattern. Hooks should follow the approved rule, not the draft.
- What, if anything, to show from historical `public.staff_tasks` once that portal is fully retired.
- Store id for Papa Leone's should be one value in this table (`papa` vs `papa_leonis` is already inconsistent in Inventory).
