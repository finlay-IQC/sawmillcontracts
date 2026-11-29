# Sawmill Contracts — 6-Step Email Nurture Sequence

**Trigger:** Lead submits the "Sawmill Form" on the Meta ad landing page (enquire.sawmillcontracts.co.uk).
**Goal:** Get the homeowner on a call / free consultation. Every email has one job and one main CTA.
**Platform:** GoHighLevel workflow. Send as plain-text style emails (no heavy templates) so they land in the Primary inbox and read like a real person wrote them.

---

## Before you load this into GHL

Fill these placeholders (search for `[`):

| Placeholder | What to put | Status |
|---|---|---|
| `[SENDER NAME]` | The real person the emails come from (e.g. Jade). Use their name in the "From" field too. | **Needs client** |
| `[SENDER ROLE]` | Their role, e.g. "Office Manager" or "Director" | **Needs client** |
| `[BOOKING LINK]` | GHL calendar link for the free consultation. If there is no calendar, delete the booking line — the reply + phone CTAs still work. | **Needs client** |

Confirmed and already filled in:
- Phone: **0131 370 2949**
- Brochure: **https://enquire.sawmillcontracts.co.uk/brochure.html**
- Areas: Edinburgh, the Lothians, the Borders and Fife
- Awards / memberships: as on the landing page (SHIA 2026 Winner, SHIA 2024 Winner, SHIA 2026 & 2025 Highly Recommended, FMB, Scotland Trusted Traders, Association of Master Tradesmen, SafeContractor)
- 30 years building, 100+ projects, projects from £200,000 (most around £400,000)
- 5.0 rating on Google + real Google review excerpts (Martin T., from Sawmill's Google Business Profile via the Trustindex widget on their website)

Merge field used: `{{contact.first_name}}` — set a fallback of **"there"** in GHL so a blank name reads "Hi there,".

---

## Workflow settings (GHL)

| Step | Timing | Send window |
|---|---|---|
| Email 1 | Immediately on form submit | Any time |
| Email 2 | Day 1 (24 hours after Email 1) | 9:00am–7:00pm |
| Email 3 | Day 3 | 9:00am–7:00pm |
| Email 4 | Day 6 | 9:00am–7:00pm |
| Email 5 | Day 10 | 9:00am–7:00pm |
| Email 6 | Day 14 | 9:00am–7:00pm |

**Exit the workflow (stop all emails) when any of these happen:**
- Appointment booked (calendar event created)
- Contact replies to any email or SMS
- Opportunity moved to "Consultation Booked", "Won" or "Lost / Not a fit"
- Contact unsubscribes

This sequence runs alongside the speed-to-lead call and SMS — it doesn't replace them. If the team has already spoken to the lead and booked a consultation, the exit rule stops the emails.

**Sending tips:** turn off GHL's open/click tracking pixel if deliverability is an issue; keep links to 1–2 per email; reply-to should be a monitored inbox.

---

## Email 1 — Immediately

**Subject:** Thanks {{contact.first_name}}, here's what happens next
**Preview text:** Plus a short guide to extending or renovating your home.

**Alternative subjects (A/B):**
- Your enquiry with Sawmill Contracts
- {{contact.first_name}}, we've got your details

---

Hi {{contact.first_name}},

Thanks for getting in touch with Sawmill Contracts. Your details have come through, and one of the team will be in touch shortly.

Here's what to expect:

1. A short call from us to talk through your home and what you have in mind.
2. A text message so we can confirm your details. A quick reply helps.
3. A free consultation, where you get an honest view on your project, the timeline and the budget.

In the meantime, here's a short brochure. It shows some of our recent work and how we run every project:

https://enquire.sawmillcontracts.co.uk/brochure.html

If you'd rather talk now, call us on 0131 370 2949.

Speak soon,

[SENDER NAME]
[SENDER ROLE], Sawmill Contracts
0131 370 2949

---

## Email 2 — Day 1

**Subject:** Extend or move?
**Preview text:** The question most of our clients start with.

**Alternative subjects (A/B):**
- Should you move, or make it fit?
- {{contact.first_name}}, a question about your home

---

Hi {{contact.first_name}},

Most people who contact us are weighing up the same thing.

They love where they live. The street, the schools, the neighbours. But the house doesn't fit the way they live any more.

So: move, or extend?

Moving means selling, buying, a chain, fees and a lot of upheaval. And you still might not find a house you like more, in a place you love as much.

Extending or renovating means you stay put and change the house instead. The money goes into the home you already own.

It isn't the right answer for everyone. That's what the free consultation is for. You get an honest view on whether extending makes sense for your home and your budget, even if the answer is no.

If it helps, just reply to this email with one line about your home and what you'd like to change. We'll come back to you with our thoughts.

[SENDER NAME]
Sawmill Contracts
0131 370 2949

---

## Email 3 — Day 3

**Subject:** Why we take on fewer projects
**Preview text:** It's the main reason our clients choose us.

**Alternative subjects (A/B):**
- The builder you can actually get hold of
- What working with Sawmill looks like

---

Hi {{contact.first_name}},

A lot of homeowners tell us the same worries about building work.

The builder who quotes, then stops answering. The job that runs over time and over budget. Never quite knowing what's happening on site.

Here's how we try to avoid all of that.

**We take on fewer projects.** So yours gets proper attention, not a builder stretched across too many jobs.

**You always know where things stand.** Clear, honest updates from the first call to the final day.

**You're a long-term client, not a one-off job.** We want to be the builder you'd happily recommend to your neighbours.

It's also why we were named Scotland's Best Home Extension Company at the Scottish Home Improvement Awards 2026.

If you'd like to talk through your project, you can book a free consultation here:
[BOOKING LINK]

Or call us on 0131 370 2949.

[SENDER NAME]
Sawmill Contracts

---

## Email 4 — Day 6

**Subject:** Scotland's Best Home Extension Company
**Preview text:** What that means for your project.

**Alternative subjects (A/B):**
- How do you know who to trust?
- 30 years, 100+ projects, and a few awards

---

Hi {{contact.first_name}},

When every builder says they're the best, it's hard to know who to trust.

So rather than tell you, here's what other people have said about our work:

- **Winner** — Scotland's Best Home Extension Company, Scottish Home Improvement Awards 2026
- **Highly Recommended** — Scotland's Home and Renovation of the Year, SHIA 2026
- **Highly Recommended** — Scotland's Home of the Year, SHIA 2025
- **Winner** — Scotland's Best Extension/Conversion Company, SHIA 2024

We're also members of the Federation of Master Builders, Scotland Trusted Traders and the Association of Master Tradesmen, and SafeContractor approved.

Behind that: 30 years of building, more than 100 completed projects, and a 5.0 rating on Google.

One homeowner, Martin, put it like this after his renovation:

"They kept me informed at every stage... They managed to complete the project on time and with no major surprises to the budget."

You can see some of those homes in our brochure:
https://enquire.sawmillcontracts.co.uk/brochure.html

When you're ready, a free consultation is the easiest next step. There's no cost and no obligation.
[BOOKING LINK]

[SENDER NAME]
Sawmill Contracts
0131 370 2949

---

## Email 5 — Day 10

**Subject:** "Is it too early to get in touch?"
**Preview text:** And two other questions we get asked a lot.

**Alternative subjects (A/B):**
- Still at the planning stage?
- A straight answer on budgets

---

Hi {{contact.first_name}},

Three questions come up on almost every first call. Here are the short answers.

**"We're still planning. Is it too early?"**
No. Talking early helps you plan a realistic budget and timeline. If you don't have an architect or engineer yet, we're happy to put you in touch with reputable ones.

**"What size of project do you take on?"**
Our projects usually start from £200,000, with most around £400,000. We focus on extensions and full home renovations.

**"What if our budget doesn't match what we want?"**
We'll tell you straight. On the call, we can look at what's realistic for your budget and where you could adjust the plan.

We cover Edinburgh, the Lothians, the Borders and Fife.

If any of that sounds like you, the next step is a free consultation:
[BOOKING LINK]

Or call 0131 370 2949. Happy to answer anything else.

[SENDER NAME]
Sawmill Contracts

---

## Email 6 — Day 14

**Subject:** Should I close your enquiry?
**Preview text:** No problem either way, just let me know.

**Alternative subjects (A/B):**
- {{contact.first_name}}, quick one
- Still thinking about your home?

---

Hi {{contact.first_name}},

I haven't heard back from you, so I'll keep this short.

Plans change, and timing isn't always right. That's completely fine.

Could you reply with a number so I know what to do?

**1** — Yes, I'd still like to talk about my project
**2** — Not yet, check back in a few months
**3** — We've decided not to go ahead

If you choose 1, we'll call you to find a time that suits. If you choose 2, we'll leave you be until then.

Either way, thank you for considering Sawmill Contracts. If you'd like to talk sooner, you can always call us on 0131 370 2949.

[SENDER NAME]
Sawmill Contracts

---

## After Email 6 — handling replies (GHL)

| Reply | Action |
|---|---|
| **1** | Create task: call within 1 working day. Move opportunity to "Hot — re-engaged". |
| **2** | Tag `nurture-later`. Add to a 90-day re-engagement workflow (one check-in email at day 90). |
| **3** | Tag `not-proceeding`. Move opportunity to "Lost". No further emails. |
| No reply | Tag `nurture-complete`. Leave in the general newsletter list only (if they consented). |

---

## Copy rules this sequence follows

- UK spelling, plain English, short sentences, no exclamation marks
- Speaks to the "extend or move" decision and the real worries (trust, communication, time, budget)
- Only confirmed proof is used — no invented reviews, ratings, project details or guarantees
- One main CTA per email; brochure link in Emails 1 and 4 only
- Price (£200k+) appears once, in Email 5, to qualify without leading with it
