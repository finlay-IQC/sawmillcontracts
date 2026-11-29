# Sawmill Contracts — Booking Confirmation Sequence

**Trigger:** Appointment booked on Jade's consultation calendar (GoHighLevel).
**Goal:** Make sure the homeowner turns up to the call, warmed up and trusting Sawmill before Jade speaks to them.
**Based on:** the Kovacs Construction booking sequence (same structure and merge fields), rewritten for Sawmill using only confirmed facts.

---

## Workflow settings (GHL)

| # | Email | When it sends |
|---|---|---|
| 1 | Booking confirmed | Immediately when the appointment is booked |
| 2 | Who Sawmill are | 2 hours after booking — **only if the call is more than 48 hours away** |
| 3 | A real Sawmill project | 1 day after Email 2 — **only if the call is still more than 36 hours away** |
| 4 | Reminder: tomorrow | 24 hours before the appointment |
| 5 | Reminder: 1 hour | 1 hour before the appointment |
| 6 | Reminder: 10 minutes | 10 minutes before the appointment |

**GHL set-up notes**
- Use an *Appointment Status: Booked/Confirmed* trigger, then *Wait → until X before appointment start time* for Emails 4–6.
- Add an *If/Else* before Emails 2 and 3 checking time until the appointment, so someone who books for tomorrow doesn't get five emails in one day.
- **Exit the workflow** if the appointment is cancelled, rescheduled (re-enter the new one) or marked no-show (move them to a no-show / rebook workflow).
- When someone books, also **remove them from the 6-step nurture sequence** so they don't get "Should I close your enquiry?" after booking.
- Merge fields used (same as Kovacs): `{{contact.first_name}}`, `{{appointment.start_time}}`, `{{appointment.meeting_location}}`, `{{appointment.add_to_google_calendar}}`. Set a fallback of "there" for first name.

**Confirm with the client before going live**
- Jade's role/title for the sign-off (currently just "Jade | Sawmill Contracts").
- Whether the consultation is a phone call or a video call. The copy says "online consultation" and uses the joining link, as in the Kovacs version. If Jade phones them instead, replace "Link to join" lines with "Jade will call you on {{contact.phone}}".

---

## Email 1 — Booking confirmed
**Send:** immediately on booking
**Subject:** Your consultation with Jade is booked
**Preview text:** Here's what you'll cover on the call.

---

Hi {{contact.first_name}},

Your free online consultation with Jade is booked.

**Time:** {{appointment.start_time}}
**Link to join:** {{appointment.meeting_location}}

On this call, Jade will cover:

- A clear picture of what your extension or renovation involves, and what's realistic
- An honest view on timelines, budget and what to expect from the process
- Whether extending makes more sense than moving for you, and whether Sawmill is the right fit. We'll be straight with you either way.

No need to prepare anything specific. Just come ready to talk through what you'd like to do with your home, and we'll take it from there.

See you on {{appointment.start_time}}.

**Jade | Sawmill Contracts**
0131 370 2949

[See our brochure →](https://enquire.sawmillcontracts.co.uk/brochure.html)

---

## Email 2 — Who Sawmill are
**Send:** 2 hours after booking (only if the call is 48+ hours away)
**Subject:** Before your call, a bit about us
**Preview text:** 30 years, 100+ homes and Scotland's Best Home Extension Company 2026.

---

Hi {{contact.first_name}},

Before our call, here's a bit of background on Sawmill Contracts.

We've been building for 30 years and have completed more than 100 projects, focusing on extensions and full home renovations across Edinburgh, the Lothians, the Borders and Fife.

We deliberately take on fewer projects. That way every home we work on gets proper attention, and you always know where things stand.

That approach is why we were named **Scotland's Best Home Extension Company** at the Scottish Home Improvement Awards 2026, and why we're rated **5.0 on Google**.

A few things you can expect from us:

- **Quality over volume.** Your project isn't one of dozens.
- **Clear, honest communication** from the first call to the final day.
- **A long-term relationship.** You're a client, not a one-off job.
- **Fully accredited.** Members of the Federation of Master Builders, Scotland Trusted Traders and the Association of Master Tradesmen, and SafeContractor approved.

You can see some of our recent work in our brochure:
https://enquire.sawmillcontracts.co.uk/brochure.html

Looking forward to speaking with you.

**Jade | Sawmill Contracts**
Add to your Google Calendar: {{appointment.add_to_google_calendar}}

---

## Email 3 — A real Sawmill project
**Send:** 1 day after Email 2 (only if the call is 36+ hours away)
**Subject:** "Completed to the agreed budget"
**Preview text:** A real project, in the homeowner's own words.

---

Hi {{contact.first_name}},

Before our call, here's a real example of a Sawmill project.

A homeowner came to us wanting a single-storey extension to their listed cottage.

From their Google review:

*"Sawmill completed a single story extension to our grade A listed cottage. The standard of workmanship was excellent and the work force were very reliable and skilled. The project was completed to the agreed budget."*

That's what we aim for on every job. A big project doesn't have to mean stress, surprises or a budget that keeps growing.

The right builder keeps you informed, deals with the unexpected and delivers what was agreed.

If you've been putting off your project because the process feels daunting, that's exactly what the call with Jade is for. Jade will walk you through how it works and what happens at each stage, and give you an honest picture of timelines and costs.

See you at {{appointment.start_time}}.

See our work: https://enquire.sawmillcontracts.co.uk/brochure.html

**Jade | Sawmill Contracts**

---

## Email 4 — Reminder: tomorrow
**Send:** 24 hours before the appointment
**Subject:** Your call with Jade is tomorrow
**Preview text:** A no-pressure conversation about your home.

---

Hi {{contact.first_name}},

Just a reminder that your consultation with Jade is tomorrow at {{appointment.start_time}}.

A lot of homeowners come to us after a frustrating experience elsewhere. Builders who quoted then disappeared, prices that grew halfway through, or work that dragged on for months past the original timeline.

We hear it often. It's why we take on fewer projects, and why clear, honest communication is built into how we work, not added as an afterthought.

Tomorrow's call is a no-pressure conversation. Jade will listen to what you'd like to do, give you an honest view on what's involved, and you can decide from there whether Sawmill feels like the right fit.

See you at {{appointment.start_time}}.

Join here: {{appointment.meeting_location}}

**Jade | Sawmill Contracts**
0131 370 2949

---

## Email 5 — Reminder: 1 hour
**Send:** 1 hour before the appointment
**Subject:** Your call with Jade is in one hour
**Preview text:** A few things worth thinking about (nothing to prepare).

---

Hi {{contact.first_name}},

Your call with Jade is in one hour.

If it's helpful, have a think about:

- What you'd like to do with your home, and roughly when you'd want to start
- A rough budget you have in mind, even if it's just a range
- Any questions you have about the process, costs or timelines
- Photos or plans if you have them. Useful, but not essential.

Other than that, there's nothing to prepare. Jade will lead the conversation.

See you shortly.

**Jade | Sawmill Contracts**

---

## Email 6 — Reminder: 10 minutes
**Send:** 10 minutes before the appointment
**Subject:** Starting in 10 minutes
**Preview text:** Here's your link to join.

---

Hi {{contact.first_name}},

Your consultation with Jade at Sawmill Contracts starts in 10 minutes.

Find somewhere quiet and join using the link below.

{{appointment.meeting_location}}

See you shortly.

**Jade | Sawmill Contracts**

---

## What changed from the Kovacs version (and why)

| Kovacs claim | Sawmill version | Reason |
|---|---|---|
| Family-run, South East London, 42 years | 30 years, 100+ projects, Edinburgh/Lothians/Borders/Fife | Sawmill's confirmed facts. "Family-run" not confirmed, so removed. |
| WhatsApp updates throughout the build | "Clear, honest communication from the first call to the final day" | WhatsApp not confirmed for Sawmill |
| On time and on budget "backed by a guarantee" | Removed | No guarantee confirmed. Never imply one. |
| Clean and respectful of neighbours | Replaced with quality over volume / long-term relationship / accreditations | Sawmill's stated differentiators |
| Projects page with Orpington/Rotherhithe/Bromley examples | Brochure link | No named-area project list confirmed for Sawmill |
| Kovacs review (SE London extension) | Real Sawmill Google review (Martin B., listed cottage extension) | Verbatim from Sawmill's Google Business Profile |
| Added | SHIA 2026 award, 5.0 Google rating, accreditations, rough budget in the prep list | Strongest confirmed proof; budget prompt helps Jade qualify on the call |
