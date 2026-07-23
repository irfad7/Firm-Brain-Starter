# Intake Script

Run this on every prospective client call. Goal: 15 minutes, qualify or disqualify, book the consult.

## Open (30 sec)

> "Thanks for reaching out. I'm {name}. Before we talk specifics, I need to ask a few quick questions so I can tell you honestly whether we can help. Sound good?"

## The questions

1. When did the incident happen?
2. Where (city, state)?
3. Have you talked to any other attorneys?
4. Are you currently being treated by a doctor? Which one?
5. Do you have any of these documents — police report, medical bills, photos?
6. Have you given a recorded statement to any insurance company?
7. What outcome would make this feel worth it for you?

## Close (3 paths)

**Path A — qualify:** "Based on what you've told me, this fits what we handle. I'd like to schedule a consultation. I have {two options}. Which works better?"

**Path B — soft qualify:** "I want to take this to my partner before we commit. I'll call you back within 24 hours. What's the best number?"

**Path C — decline:** Use voice from `voice/how-we-write.md`. Name the reason. Offer a referral.

## After the call

- Log in the Firm Master Tracker with status `contacted`, `qualified`, or `lost`
- If qualified, start a matter folder using `templates/case-summary.md`
- If declined, send the decline email within 2 hours
