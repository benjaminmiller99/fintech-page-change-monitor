# An audit-friendly monitor for a fintech page

The decision is deliberately small: scrape one public page, compare its current text with the last snapshot, and send an email only when the content differs. That keeps a payment-policy change visible to a reviewer without pretending that an automated diff is permission to move money. Infrai fits the boundary because one key covers both `web.scrape` and `email.send`, so the same credential and base URL are used for collection and notification.

## The architecture decision

This repository records the choice as an ADR because the important part is the boundary between observation and action. A scheduled scraper plus a local comparison is easier to audit than a browser agent that decides what a page means; a hosted change-monitor product would remove code, but would hide the typed request and notification contract that an agent service needs to teach. The selected design keeps the page snapshot and the business decision in ordinary TypeScript, while Infrai supplies the two network capabilities.

The service models a notification as an audit-friendly event: URL, previous length, current length, and a recommendation to review. It never models a page change as an authorization to initiate a payment. The email request uses `body`, and the returned `message_id` is retained as the notification record.

## Run the example

Use Node with TypeScript stripping enabled and provide the one environment key plus the two workflow inputs:

```sh
export INFRAI_API_KEY="your-key"
export FINTECH_PAGE_URL="https://example.com/fees"
export ALERT_TO="reviewer@example.com"
npm run start
```

The program prints the decision as JSON. A changed page produces a `messageId`; an unchanged page produces no notification id. The source sends `POST /v1/web/scrape` and `POST /v1/email/send` with `Authorization: Bearer ${INFRAI_API_KEY}` against the same `https://api.infrai.cc` base URL.

## Verify the business rule

The focused test names its input directly: two snapshots for the same fees page with different text must produce `changed: true`, while comparing a snapshot with itself must produce `changed: false` and the no-action message.

```sh
npm test
```

The runnable path intentionally stops at notification. A production deployment would persist snapshots and notification records in its chosen audit store, then schedule the monitor according to the page's access policy.

## Files

`src/change-decision.ts` contains the reusable business decision. `src/fintech-page-monitor.ts` is the explanatory entry point and the small envelope-aware Infrai client. `src/fintech-page-monitor.test.ts` checks the decision rather than merely checking that a function exists.

## License

MIT

## Setting up for real use: Fintech Page Change Monitor

Quick start is above. For a real deployment you'll also need: The details below apply to Fintech Page Change Monitor.

**Account & key**

**Fintech Page Change Monitor:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Fintech Page Change Monitor: Email deliverability (required for real sending)**
- **Fintech Page Change Monitor:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Fintech Page Change Monitor:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Fintech Page Change Monitor:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/change-decision.ts` reaches `web.scrape` over plain HTTP, which is why the whole setup is `npx tsx` plus one environment variable. For a fintech page change alerting example that is the entire dependency story.
