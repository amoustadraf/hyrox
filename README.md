# HYROX Ticket Monitor

GitHub Actions monitor for HYROX ticket availability. It checks configured HYROX/Vivenu event pages and sends Discord alerts when monitored athlete tickets become available or when an already-seen ticket gets more available quantity.

This README is the short GitHub-facing overview. Detailed internal handoff documentation lives in [docs/INTERNAL_DOCUMENTATION.md](docs/INTERNAL_DOCUMENTATION.md).

## Current Events

- [BYD HYROX Osaka](https://hyrox.com/event/byd-hyrox-osaka/), January 21-25, 2027. Priority alerts for standard Open Men singles only.

The monitor skips each event after its final race day in the local time zone.

## Alert Rules

The monitor alerts on:

- new monitored athlete ticket IDs
- higher available quantity for an already-seen monitored ticket
- Open Men as a priority alert with an optional personal Discord mention
- first entry into a waiting-room/sale-gate unreadable state
- monitor or workflow failures when Discord is configured

It ignores charity, adaptive, spectator, photo package, and Free U12 tickets.

During public-sale queues or waiting-room pages, HYROX/Vivenu may temporarily stop serving normal ticket JSON. In that case the monitor sends a one-time Discord alert when the event first enters that unreadable state, tries the cached checkout URL, and if checkout is also unreadable it preserves the last known state instead of failing the whole workflow.

## Run Locally

```powershell
npm run dry-run
npm run check:now
npm run notify-test
```

`dry-run` checks live pages without writing state or sending Discord. `check:now` performs a real check immediately.

## Discord Setup

For local runs, copy `.env.example` to `.env` and set:

```env
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/replace-me/replace-me
DISCORD_ENABLED=true
```

For GitHub Actions, add the repository secret `DISCORD_WEBHOOK_URL`. To get tagged on priority alerts, set `DISCORD_USER_ID` to your numeric Discord user ID in GitHub Actions secrets or in your local `.env`.

Ticket alerts show the local race date, available order quantity, listed price before fees when supplied, and a link to the ticket page.

## Automation

GitHub Actions schedules a check every 15 minutes at minutes 07, 22, 37 and 52 of each hour. GitHub can [delay or skip scheduled runs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule). Manual dispatch and pushes to `main` also trigger the workflow.

Workflow file:

```text
.github/workflows/hyrox-ticket-monitor.yml
```

### Scheduled Workflow Maintenance

GitHub may disable scheduled workflows in public repositories after 60 days
without repository activity. Push a project update before that limit to keep the
schedule active. If the schedule is disabled, open the **Actions** tab, select
**HYROX Ticket Monitor**, and choose **Enable workflow**.

## Documentation

Full internal project documentation is in:

[docs/INTERNAL_DOCUMENTATION.md](docs/INTERNAL_DOCUMENTATION.md)

Use that document for architecture, page parsing details, state behavior, filters, alert logic, GitHub Actions behavior, troubleshooting, and maintenance notes.

## Safety

This monitor only reads public page data and checkout availability JSON. It does not add tickets to cart, bypass purchase queues or checkout controls, solve captchas, reserve tickets, or interact with payment flows.
