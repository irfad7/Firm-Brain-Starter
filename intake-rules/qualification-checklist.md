# Qualification Checklist

Run this on every new lead before you book a consult.

## Hard yes if all of these are true

- [ ] Incident happened in {state we're licensed in}
- [ ] Within the statute of limitations for the practice area
- [ ] Quantifiable damages: medical bills, lost wages, property damage, or clear pain & suffering
- [ ] No prior representation by another firm on this matter (or signed substitution-of-counsel)
- [ ] Client can be reached by phone within 48 hours
- [ ] Case fits one of our practice areas (see `practice-areas.md`)

## Soft yes — proceed with caution

- Statute of limitations within 30 days of running — flag for urgent triage
- Damages under $5,000 — usually decline (see disqualifiers) but partner may want to know
- Cross-jurisdictional element — flag for partner review
- Pre-existing condition complicates injury claim — ok if disclosed upfront

## Decline

See [`disqualifiers.md`](disqualifiers.md).

## How Claude should use this

When drafting an intake response or pre-screen note:

1. Walk through the checklist using the lead's data from the tracker + any notes
2. Output: "Qualifies / Soft qualify with caveat: {caveat} / Decline because: {reason}"
3. If anything's unclear, list the missing info — don't assume
