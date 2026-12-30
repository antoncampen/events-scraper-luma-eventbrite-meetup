# Events Scraper: Luma, Eventbrite & Meetup in one API

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-1f6feb)](https://apify.com/antoncampen/events-scraper-luma-eventbrite-meetup)
[![MCP](https://img.shields.io/badge/MCP-ready-6f42c1)](https://mcp.apify.com?tools=antoncampen/events-scraper-luma-eventbrite-meetup)

> **Where the tool runs:** this is the documentation of a hosted [Apify Actor](https://apify.com/antoncampen/events-scraper-luma-eventbrite-meetup). You run it on Apify
> (pay per result, Apify's free plan includes monthly credit), from your code via the Apify API, from no-code tools
> (Make, Zapier, n8n) or from AI agents through Apify's MCP server. The source code is not part of this repository.
> Disclosure: I built this Actor.

## Quick start

**In the browser:** open [Events Scraper: Luma, Eventbrite & Meetup on Apify](https://apify.com/antoncampen/events-scraper-luma-eventbrite-meetup), fill in the input form and click *Start*.

**Python** (`pip install apify-client`):

```python
from apify_client import ApifyClient

client = ApifyClient("<YOUR_APIFY_TOKEN>")
run = client.actor("antoncampen/events-scraper-luma-eventbrite-meetup").call(run_input={"keywords": ["AI"], "location": "Berlin", "sources": ["luma", "eventbrite", "meetup"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item.get("title"), item.get("startLocal"), item.get("city"))
```

**JavaScript** (`npm install apify-client`):

```js
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: "<YOUR_APIFY_TOKEN>" });
const run = await client.actor("antoncampen/events-scraper-luma-eventbrite-meetup").call({"keywords": ["AI"], "location": "Berlin", "sources": ["luma", "eventbrite", "meetup"]});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**AI agents (Claude, Cursor, VS Code, any MCP client):** add this remote MCP server and sign in with your Apify account
(or send `Authorization: Bearer <APIFY_TOKEN>`):

```
https://mcp.apify.com?tools=antoncampen/events-scraper-luma-eventbrite-meetup
```

**Tutorial:** [step-by-step article on dev.to](https://dev.to/anton_campen/build-a-weekly-ai-events-in-my-city-digest-from-luma-eventbrite-and-meetup-27ae)

---
Find public events on **Luma (lu.ma)**, **Eventbrite** and **Meetup** with one search, by city, keyword and date, and get one clean, de-duplicated list in a single schema. It works as a **Luma scraper**, **Eventbrite scraper** and **Meetup scraper** in one, as an **events API** for your app, or as a **conference finder** and meetup tracker that tells you every morning which new events were announced in your city.

- **3 platforms, 1 schema.** Every event has the same fields, whichever platform it comes from: start/end in UTC and local time, time zone, venue, city, coordinates, distance, price, organizer, URL and description.
- **Cross-platform de-duplication.** The same event listed on Luma *and* Eventbrite (or twice on one platform) becomes **one row** with all its sources. You don't pay twice for one event.
- **Monitor mode.** Schedule it daily and get **only the events that are new since the last run**: new AI meetups in Berlin, new startup events in New York, new conferences in your niche.
- **Relevant results.** Platform searches often return loosely related events. Strict keyword matching keeps only events that really mention your keyword as a whole word ("AI" matches "Gen-AI night", not "Aikido").
- **Privacy by design.** Event-level data only. No attendee lists, no guest names, no personal profiles, and e-mail addresses and phone numbers are removed from descriptions.
- **Fair mix and local first.** Results are spread fairly across platforms. For a city search, in-person events come first and online events fill the rest.

## What you can use it for

- **Event discovery and newsletters:** a weekly "AI events in Berlin" or "startup events in NYC" digest, filled automatically.
- **Community, DevRel and sales teams:** find meetups and conferences where your audience goes, and track which organizers are active.
- **Event apps, calendars and city guides:** one events API instead of three integrations.
- **Market research:** how many events, at what prices, by which organizers, in which cities.
- **Alerts:** monitor mode + Apify schedules + webhooks/integrations (Slack, e-mail, Google Sheets, Zapier, Make) give you a message for every new event.

## How to use it

1. Enter **keywords** (e.g. `AI`, `startup`, `product management`) and a **location** (`Berlin`, `Austin, TX`, `London, United Kingdom` or `52.52, 13.405`).
2. Optionally set the date range (`today` to `+30 days`), platforms, radius, and filters (online only, in-person only, free only).
3. Click **Start**. Results appear in the dataset as a table and can be exported as JSON, CSV, Excel or via the API.

For monitoring, turn on **Monitor mode**, give the monitor an ID (e.g. `berlin-ai`) and create a **schedule** (e.g. daily at 7:00). The first run returns all current events; every later run returns only new ones.

To follow specific sources, add **start URLs**: a Luma calendar (`https://luma.com/<calendar>`), a Meetup group (`https://www.meetup.com/<group>/`), an Eventbrite organizer (`https://www.eventbrite.com/o/<organizer>`), or single event pages.

### Example input

```json
{
    "keywords": ["AI"],
    "location": "Berlin",
    "startDateFrom": "today",
    "startDateTo": "+30 days",
    "sources": ["luma", "eventbrite", "meetup"],
    "maxEvents": 60
}
```

### Example output (one event)

```json
{
    "id": "luma:evt-xxxxxxxx",
    "title": "AI Builders Berlin Meetup - Jan 19",
    "startAt": "2027-01-19T16:30:00.000Z",
    "endAt": "2027-01-19T20:00:00.000Z",
    "startLocal": "2027-01-19T17:30:00",
    "endLocal": "2027-01-19T21:00:00",
    "timezone": "Europe/Berlin",
    "eventFormat": "in-person",
    "isOnline": false,
    "venueName": "Example Venue",
    "address": "Example Street 1, 10999 Berlin",
    "city": "Berlin",
    "country": "Germany",
    "countryCode": "DE",
    "latitude": 52.49,
    "longitude": 13.44,
    "distanceKm": 4,
    "isFree": false,
    "priceMin": 6,
    "priceMax": 6,
    "currency": "EUR",
    "organizerName": "AI Builders",
    "organizerUrl": "https://luma.com/aibuilders",
    "categories": ["AI", "Tech"],
    "attendeeCount": 120,
    "status": "scheduled",
    "url": "https://luma.com/xxxxxxxx",
    "imageUrl": "https://images.lumacdn.com/...",
    "description": "Monthly meetup for people building with AI ...",
    "platform": "luma",
    "platforms": ["luma", "eventbrite"],
    "sources": [
        { "platform": "luma", "id": "evt-xxxxxxxx", "url": "https://luma.com/xxxxxxxx" },
        { "platform": "eventbrite", "id": "1234567890", "url": "https://www.eventbrite.de/e/..." }
    ],
    "matchedKeywords": ["AI"],
    "scrapedAt": "2027-01-02T07:00:00.000Z"
}
```

Field notes:

- `platform` is the source of the main record. `platforms` and `sources` list every platform where the event was found.
- `eventFormat` is `in-person`, `online` or `hybrid`.
- `isFree` is `true` only if all tickets are free. `isFree: false` with `priceMin: 0` means there are free and paid ticket types.
- `attendeeCount` is the public "going" count, if the platform shows it. No names, ever.
- When a Luma host hides the exact address (guests only), you get the city and approximate coordinates (2 decimals) but no venue or address.

A run summary (per platform: found, delivered, errors; duplicates merged; filtered out) is saved in the key-value store as `SUMMARY`.

## Pricing

**Pay per event: $1.50 per 1,000 events** ($0.0015 per event). You pay only for events in your results. Duplicates merged across platforms count once. Error rows (e.g. "platform temporarily unavailable") are free. Set *Maximum cost per run* in the run options to cap spending: the run stops cleanly when the limit is reached. Platform usage (compute) is billed by Apify as usual; a typical 60-event run takes well under a minute with 128-256 MB memory.

## Privacy

This Actor collects **event-level information that the organizer published**: title, time, place, price, public organizer or group name, and description.

- **Never collected:** attendee or guest lists, guest names, host personal profiles, profile photos of individuals, social media handles of individuals, e-mail addresses, phone numbers.
- **Organizer names:** only organizations, groups and public calendar names. Luma events run from a personal calendar get no organizer name.
- **Redaction:** e-mail addresses (also written as "name [at] domain"), phone numbers, `mailto:`/`tel:` links and WhatsApp/Telegram links are removed from descriptions.
- **Private or members-only** events and private Meetup groups are skipped.

You are responsible for using the data in line with the GDPR and other laws that apply to you, and with the platforms' terms. Don't use it for spam.

## FAQ

**Do I need an account or API key for Luma, Eventbrite or Meetup?**
No. The Actor reads only public event listings.

**Why do I get fewer events than the platform website shows?**
Strict keyword matching removes loosely related results, past and cancelled events are removed, duplicates are merged, and in-person events must be within the radius. Turn off *Strict keyword match* to get everything the platforms return.

**Can I search without keywords?**
Yes, if you set a location. Luma and Eventbrite then return events in that city; Meetup returns its recommended events nearby.

**Which cities work?**
Any city. Luma has its own city pages for ~90 major cities; for other places the Actor uses nearby Luma events plus Luma's keyword search. Eventbrite works best with "City" or "City, Country". Coordinates (`lat, lng`) work everywhere.

**Online events?**
Turn on *Online events only*, or leave the location empty.

**How does monitor mode know what is new?**
It stores the IDs of delivered events (per platform) in a named key-value store `events-monitor`. An event already delivered via another platform is not new either. Past events are forgotten automatically.

**Can I get organizer e-mails or attendee lists?**
No, on purpose. That is personal data, and collecting it creates legal risk for you.

## Limitations

- The Actor uses the platforms' public web pages and internal JSON endpoints. They can change without notice. The Actor is tested daily, and breaking changes are fixed as soon as possible; if a platform fails, the other platforms still deliver and you get a free error row explaining it.
- Eventbrite search results get less relevant on later pages; the Actor stops paging when pages stop matching your keywords.
- An Eventbrite organizer page shows its next ~12 events.
- Meetup needs a keyword for real search; without one it uses Meetup's recommended events near the location.
- Date filters use whole UTC days for relative dates ("today", "+30 days").
- Descriptions are cut at 2,000 characters by default (`maxDescriptionLength`).
- Very large runs (thousands of events) can take longer because the Actor keeps a polite request rate.


---

Topics: events, luma, eventbrite, meetup, scraper, event-data, apify, mcp-server
