# Multi-Bot Ops Playbook

A practical playbook and set of templates for running a **coordinated team of AI assistant bots** for a solo small-business owner (for example, a one-person managed IT services provider) whose work and household life overlap.

Instead of one assistant that tries to do everything, this pattern uses a small team: two "chief" bots that own routing and judgment, and specialist bots that each own one area. The human stays in charge of anything that leaves the building, such as sends, payments, deletions, and access changes.

> This repository is generic. It contains no personal data, no real names, and no real account details. Replace the placeholders with your own setup.

## Why a team of bots?

- **Clear ownership.** Every kind of request has exactly one owner, so work is not duplicated and nothing falls between bots.
- **Smaller context.** A specialist only needs the rules and history for its own area, which keeps answers focused and uses less capacity.
- **Safer boundaries.** Private household details, client data, and credentials stay out of places where they do not belong.
- **Human control.** Draft-first approval gates make sure nothing is sent, paid, or deleted without the owner's OK.

## Architecture

```mermaid
flowchart TD
    H["Owner (human)<br/>approves sends, payments, deletions, access changes"]

    subgraph Personal["Personal and household side"]
        COS["Chief of Staff bot<br/>(personal and household)"]
        FAM["Family and School<br/>Digest bot"]
        TRV["Travel bot"]
        PRV["Privacy and Opt-Out bot"]
    end

    subgraph Shared["Crosses both sides"]
        CFO["Finance bot<br/>(personal money and business overlap)"]
    end

    subgraph Work["Business side"]
        CIT["Chief IT and Ops bot<br/>(business mail, tickets, clients)"]
        BIL["Billing bot"]
        SAL["Sales bot"]
        HLP["Technical Helper bot"]
    end

    H <--> COS
    H <--> CIT

    COS --> FAM
    COS --> TRV
    COS --> CFO
    COS --> PRV

    CIT --> BIL
    CIT --> SAL
    CIT --> HLP

    COS -- "forwards work items" --> CIT
    CIT -- "forwards personal items" --> COS
    CFO -. "coordinates with" .- CIT
```

**How routing works**

1. The owner talks to either chief bot.
2. If a request belongs to the other side, the chief forwards it instead of doing it.
3. If a request belongs to a specialist, the chief delegates it and tracks the result.
4. Anything externally visible comes back to the owner as a draft for approval.

## Design principles

1. **One owner per workstream.** Each recurring responsibility (travel, billing, school updates) has a single bot that owns it end to end.
2. **Chiefs route, specialists execute.** Chief bots triage, delegate, and follow up. Specialists do the detailed work in their area.
3. **Draft first, send only on approval.** Bots prepare drafts. The owner approves every outgoing message, payment, and irreversible change.
4. **Least privilege for data.** Private details live in the smallest possible place, and shared context files hold only non-sensitive preferences and procedures.
5. **Soft-delete only.** Cleanup moves items to trash or archive. Permanent deletion is never automatic.
6. **Make it easy for the owner.** Reduce steps: pre-fill forms, prepare signature workflows, and present decisions as simple choices.
7. **Write rules down.** Standing preferences and decisions are recorded so every bot behaves consistently.

## Repository contents

| Path | What it covers |
| --- | --- |
| [`roster/bot-team-architecture.md`](roster/bot-team-architecture.md) | Role boundaries, ownership rules, avoiding duplicate work, and a color-coding pattern for telling bots apart |
| [`workflows/human-in-the-loop-safety.md`](workflows/human-in-the-loop-safety.md) | Approval gates for external sends, soft-delete only, separating private data and credentials, keeping shared context clean |
| [`workflows/inbox-triage-and-digests.md`](workflows/inbox-triage-and-digests.md) | Generic inbox filing rules, clutter cleanup, and an afternoon digest pattern |
| [`workflows/mail-scanning-pipeline.md`](workflows/mail-scanning-pipeline.md) | Turning mixed batches of scanned paper mail into split, consistently named, filed PDFs |
| [`templates/bot-charter-template.md`](templates/bot-charter-template.md) | A reusable charter for defining a new specialist bot |

## How to adapt it

1. **List your recurring responsibilities.** Write down everything you regularly handle at work and at home: mail, billing, scheduling, travel, school, paperwork, privacy requests.
2. **Group them into areas.** Most solo owners end up with a personal side and a business side, plus a finance area that touches both.
3. **Assign owners.** Give each area to one bot. Create a chief bot for each side if you have more than two or three specialists.
4. **Write a charter for each bot** using [`templates/bot-charter-template.md`](templates/bot-charter-template.md). Include what it owns, what it must hand off, and what needs approval.
5. **Adopt the safety rules** in [`workflows/human-in-the-loop-safety.md`](workflows/human-in-the-loop-safety.md) as standing rules for every bot.
6. **Start small.** Begin with the two workflows that save you the most time (often inbox triage and one specialist area), then add bots as the load grows.
7. **Review regularly.** Once a month, check for duplicated work, stale rules, and bots that are overloaded or idle.

## License

MIT. See [LICENSE](LICENSE).
