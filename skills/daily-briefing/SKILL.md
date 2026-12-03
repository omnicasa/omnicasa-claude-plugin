---
name: daily-briefing
description: Omnicasa daily briefing for a real estate agent, the agenda grouped by property visit plus due and overdue tasks. Use when the user asks what's on today or tomorrow, wants a morning overview, or asks for their schedule and to-dos.
---

# Daily briefing

The briefing covers one day (today unless the user names another), for the current user unless they name a colleague. Times are Belgian time (Europe/Brussels).

## Steps

1. **Agenda.** Call `list_appointments` with `from` and `to` set to that day and `groupBy: "property-user"`. `Groups[]` holds visits for one property and one agent within 180 minutes; `Records[]` holds the remaining appointments. Done when every appointment in `Window` is placed in one or the other; if `Window.Truncated` is true, say the day has more than shown.
2. **Tasks.** Call `list_tasks` with `isNotDone: true`, `fromDate` 30 days before the day and `toDate` the day itself. Tasks dated that day are **due**; earlier ones are **overdue**. Done when every returned task sits in one of the two.
3. **Brief.** Write it in the user's language:

```
**Agenda, Tuesday 3 December**
- 09:00–10:00 Valuation, Rue Haute 12, Brussels (with M. Peeters)
- 10:30–12:00 3 visits, Kerkstraat 5, Ghent
- 14:00 Private

**Due today** (2)
- Call back buyer of ref. GENT-KERK-5
- Send offer to owner, Rue Haute 12

**Overdue** (1)
- Update EPC for ref. BXL-HAUTE-12 (since 28 November)

**Heads-up**
- 10:30 visits overlap with the 11:00 call
```

A group shows as one line with its visit count; colleagues' private appointments show as "Private". Keep **Heads-up** for things that need action today: overlaps, back-to-back appointments in different cities, an empty day with overdue tasks. Leave it out when there are none.

Offer one next step at the end, for example opening a property or rescheduling an overdue task.
