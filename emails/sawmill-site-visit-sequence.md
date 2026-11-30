# Sawmill Contracts — Site Visit Booked Sequence

**Trigger:** Site visit booked on the site-visit calendar (GoHighLevel).
**Goal:** Make sure the homeowner is ready for the visit, sees Sawmill as the safe choice, and is set up to compare quotes on more than price.
**Based on:** the Easy Plans D&B site visit sequence (same structure and merge fields), rewritten for Sawmill using only confirmed facts.

---

## Fill before going live

| Placeholder | What it is | Notes |
|---|---|---|
| `[VISIT LEAD]` | The person who does the site visit | Who is it? (A Google review mentions "Michael and his team" — if Michael does the visits, use his name.) |
| `[VISIT LEAD ROLE]` | Their role, e.g. "Director" or "Contracts Manager" | Used once, in Email 3 |
| `[QUOTE TURNAROUND]` | How long after the visit the quote arrives, e.g. "within 10 working days" | Easy Plans says 7 days — **don't copy that unless Sawmill confirms** |

**Optional lines — only keep if Sawmill confirms (marked `OPTIONAL` in the copy):**
- Their quotes are itemised (labour/materials, scope of works, programme, variations process) → Email 2
- They use their own in-house team rather than subcontractors → Email 3
- The visit lead calls ahead before arriving → Emails 5 and 6

If not confirmed, delete the marked lines. The emails still read naturally without them.

---

## Workflow settings (GHL)

| # | Email | When it sends |
|---|---|---|
| 1 | Three things that derail projects | Immediately on booking |
| 2 | What a good quote looks like | 1 day after booking — only if the visit is 3+ days away |
| 3 | Who is actually on site? | 2 days after booking — only if the visit is 3+ days away |
| 4 | The full journey | 3 days after booking — only if the visit is 2+ days away |
| 5 | Reminder: tomorrow | 24 hours before the visit (send window 9am–6pm) |
| 6 | Today | Morning of the visit, 8:00am (or 2 hours before if the visit is before 10am) |

- Use *If/Else → time until appointment* before Emails 2–4 so a visit booked for tomorrow only gets Emails 1, 5 and 6.
- **Exit** if the visit is cancelled, rescheduled (re-enter with the new date) or marked no-show.
- Remove the contact from the nurture and consultation booking workflows when the visit is booked.
- Merge fields (same as Easy Plans): `{{contact.first_name}}`, `{{appointment.only_start_date}}`, `{{appointment.only_start_time}}`. Fallback for first name: "there".

---

## Email 1 — Three things that derail projects
**Send:** immediately on booking
**Subject:** Before your site visit: 3 things that derail projects
**Preview text:** Worth two minutes before we meet.

---

Hi {{contact.first_name}},

Your site visit is booked for {{appointment.only_start_date}} at {{appointment.only_start_time}}.

After 30 years of building across Edinburgh, the Lothians, the Borders and Fife, we've seen the same three things derail projects that started out full of promise.

Worth two minutes of your time before we meet:

**1. A vague brief.** When the brief is "more space" or "open it up a bit", every quote you get back is a guess, and guesses get revised. The projects that run smoothly are the ones where the owner has thought hard about what the finished space needs to do for them.

**2. Not knowing the order of things.** An extension or full renovation has a natural order: design, planning and building warrant, preparation, build, then finishing. Knowing where your project sits in that chain changes what a realistic timeline looks like. It's one of the first things we'll talk you through.

**3. Choosing on price alone.** The cheapest quote is rarely the cheapest outcome once changes, delays and rework are added in. What you want is a builder who can show you the process, not just the price.

None of this is a sales pitch. It's just what separates the projects people are delighted with from the ones they warn their friends about.

See you on {{appointment.only_start_date}},

[VISIT LEAD]
Sawmill Contracts
0131 370 2949

---

## Email 2 — What a good quote looks like
**Send:** 1 day after booking (visit 3+ days away)
**Subject:** What should be in your quote
**Preview text:** So you know what you're looking at when it lands.

---

Hi {{contact.first_name}},

After your site visit, we'll come back to you with a quote. Here's what any good building quote should include, so you know what you're looking at when it lands, from us or anyone else:

- **A proper breakdown,** not one lump sum.
- **A clear scope of works,** so there's no confusion about what is and isn't included.
- **A realistic programme,** with the main stages and when they happen.
- **A clear process for changes.** On an extension or renovation, something usually changes once work begins. You want that process agreed before it happens, not during.

`OPTIONAL — keep only if Sawmill confirms its quotes are itemised:`
That's exactly how we lay out ours.

If a quote is a single number on a page with no breakdown, it isn't really a quote. It's a guess with your money attached.

Any questions before {{appointment.only_start_date}}? Just reply to this email.

Kind regards,
[VISIT LEAD]
Sawmill Contracts

---

## Email 3 — Who is actually on site?
**Send:** 2 days after booking (visit 3+ days away)
**Subject:** The question most people forget to ask
**Preview text:** Who is actually on site every day?

---

Hi {{contact.first_name}},

Here's a question most people don't think to ask until it's too late: who is actually on site every day?

It matters more than almost anything else on a building project. The company you sign with and the people doing the work need to be the same standard. The only way to know is to ask how the team is set up, who your day-to-day contact is, and how problems on site get sorted out.

At Sawmill, we take on fewer projects on purpose. That way every job gets proper attention, and you always know where things stand.

`OPTIONAL — keep only if Sawmill confirms it uses its own in-house team:`
Our own team carries out the work, from the project lead to the trades on site.

You'll meet [VISIT LEAD], our [VISIT LEAD ROLE], at your visit, and you can ask exactly how your project would be run.

Ask us this on {{appointment.only_start_date}}. Ask any other builder you're speaking to as well. The ones with a clear answer have thought about it. The ones who go quiet haven't.

Kind regards,
Sawmill Contracts

---

## Email 4 — The full journey
**Send:** 3 days after booking (visit 2+ days away)
**Subject:** Your project, start to finish
**Preview text:** The whole road, before we've even met.

---

Hi {{contact.first_name}},

Here's a quick walk through the whole journey, so you can see the full road before we've even met.

**Your site visit, {{appointment.only_start_date}}.** [VISIT LEAD] looks at the space, takes measurements and talks through what you want to achieve.

**Your quote.** You'll receive it [QUOTE TURNAROUND], along with an honest timeline. We can go through it with you so nothing is unclear.

**Design and approvals.** If you don't have an architect or engineer yet, we're happy to put you in touch with reputable ones.

**Agreeing a start date.** If you're happy, we agree a start date and lock in the programme.

**The build.** You get clear, honest updates throughout, so you always know where things stand.

**Handover.** We walk through the finished work with you before handing it over.

That's it. No mystery, and no chasing us for updates.

All we need from you on {{appointment.only_start_date}} is your honest brief and your questions. We'll handle the rest.

See you on {{appointment.only_start_date}} at {{appointment.only_start_time}}.

Sawmill Contracts
0131 370 2949

---

## Email 5 — Reminder: tomorrow
**Send:** 24 hours before the visit
**Subject:** Your site visit is tomorrow
**Preview text:** One small favour before we arrive.

---

Hi {{contact.first_name}},

Quick one. Your site visit is tomorrow at {{appointment.only_start_time}}.

`OPTIONAL — keep only if confirmed:`
[VISIT LEAD] will call you 30 minutes before arriving, so you know they're on the way.

One small favour: if you have any existing plans, photos of the space or notes on what you'd like to achieve, have them to hand tomorrow. It makes the visit far more useful. Nothing formal needed.

If you need to change the time, reply here or call us on 0131 370 2949 and we'll sort it.

See you tomorrow,
The Sawmill Contracts team

---

## Email 6 — Today
**Send:** morning of the visit
**Subject:** See you today at {{appointment.only_start_time}}
**Preview text:** Bring your questions.

---

Hi {{contact.first_name}},

[VISIT LEAD] is all set for your visit today at {{appointment.only_start_time}}.

`OPTIONAL — keep only if confirmed:`
You'll get a call when they're 30 minutes away.

If you've written any questions down, bring them out. That's what the visit is for.

See you shortly,
Sawmill Contracts
0131 370 2949

---

## What changed from the Easy Plans version (and why)

| Easy Plans | Sawmill version | Reason |
|---|---|---|
| 15 years, London & Essex | 30 years, Edinburgh, the Lothians, the Borders and Fife | Sawmill's confirmed facts and coverage |
| Dave Bance (surveyor) | `[VISIT LEAD]` / `[VISIT LEAD ROLE]` | Sawmill's visit lead not confirmed yet |
| "Design, approvals, prep, build, finish" | "Design, planning and building warrant, preparation, build, finishing" | Scottish term for building approvals |
| Quote includes itemised labour/materials, programme, variations | Framed as "what any good quote should include", plus an optional line if Sawmill confirms | Don't promise quote format without confirmation |
| In-house team from PMs to carpenters | Fewer projects on purpose (confirmed), plus an optional in-house line | In-house team not confirmed |
| Quote within 7 days; weekly check-ins; budget reporting | `[QUOTE TURNAROUND]`; "clear, honest updates throughout" | Only confirmed commitments used |
| — | Introductions to architects and engineers | Confirmed Sawmill offer, fits the design stage |
| Calls 30 min before arriving | Kept as an optional line | Operational promise, needs confirming |
| Easy Plans mobile number | 0131 370 2949 | Sawmill's number |
| `[project type]` left unfilled in the original | "On an extension or renovation" | Fixed the gap in the source copy |
