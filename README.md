# n8n — Google Calendar Daily Brief

Every weekday morning at 8 AM this workflow fetches all of your Google Calendar events for the day, passes the schedule to OpenAI GPT-4o-mini which writes a warm, narrative daily brief, and delivers the result straight to your Gmail inbox. You get a concise overview of what the day holds — including any back-to-back meetings or busy stretches — before you even open your calendar, so you can hit the ground running.

## Nodes used

| Node | Purpose |
|---|---|
| `n8n-nodes-base.scheduleTrigger` | Fires every weekday (Mon–Fri) at 08:00 via cron `0 8 * * 1-5` |
| `n8n-nodes-base.googleCalendar` | Retrieves all events from the primary calendar for today |
| `n8n-nodes-base.code` | Transforms raw calendar payloads into a clean, human-readable event list |
| `n8n-nodes-base.openAi` | Calls GPT-4o-mini to generate a friendly 2–3 paragraph daily brief |
| `n8n-nodes-base.gmail` | Sends the formatted HTML brief email to your inbox |

## Setup

1. **Import the workflow** — In n8n open *Workflows → Import from file* and select `workflow.json`.
2. **Google Calendar credential** — Create a *Google Calendar OAuth2* credential and connect it to the **Get Today's Events** node. Grant read access to your primary calendar.
3. **OpenAI credential** — Create an *OpenAI API* credential (API key) and connect it to the **Generate Daily Brief** node.
4. **Gmail credential** — Create a *Gmail OAuth2* credential and connect it to the **Send Daily Brief** node.
5. **Set recipient email** — In the **Send Daily Brief** node update the *Send To* field to your actual email address.
6. **Activate** — Toggle the workflow to *Active*. It will run automatically every weekday at 08:00 in your n8n instance's local timezone.

> **Tip:** To adjust the delivery time, edit the cron expression in the **Schedule Trigger** node (e.g. `0 7 * * 1-5` for 07:00).

---

Rehan Bagus Tri Wibowo — AI Automation Engineer

Part of the [rehanrnd n8n Portfolio](https://github.com/rehanrnd/rehanrnd-n8n-portfolio)
