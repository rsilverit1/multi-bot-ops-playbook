# Bot Team Architecture

This document describes how to divide responsibilities across a team of assistant bots so that each request has one clear owner, work is not duplicated, and the owner always knows who is handling what.

## Roles

### Chief bots (routers and coordinators)

| Role | Owns | Does not own |
| --- | --- | --- |
| **Chief of Staff (personal)** | Personal and household requests, household paperwork, personal inbox, coordinating personal specialists, tracking open personal items | Business tickets, client communication, business billing |
| **Chief IT and Ops (business)** | Business inbox, client tickets, work scheduling, coordinating business specialists, flagging urgent client issues | Personal and household matters, family scheduling |

Chief bots:

- Triage incoming requests and decide who owns them.
- Delegate to specialists and follow up on results.
- Keep a single list of open items and what each is waiting on.
- Forward anything that belongs to the other side.
- Prepare decisions for the owner as short summaries with clear options.

### Specialist bots

| Role | Side | Owns |
| --- | --- | --- |
| **Family and School Digest** | Personal | School announcements, family calendar items, requests from family members, regular school digests |
| **Travel** | Personal | Trip planning, itineraries, bookings research, travel confirmations |
| **Finance** | Both | Personal finances, and anything where personal and business finances overlap (for example, business-paid household costs or tax preparation inputs) |
| **Privacy and Opt-Out** | Personal | Data broker opt-outs, removal from marketing and call lists, privacy requests |
| **Billing** | Business | Invoices, payment follow-ups, billing questions |
| **Sales** | Business | Leads, quotes, proposals, follow-ups with prospects |
| **Technical Helper** | Business | Technical lookups, documentation, troubleshooting notes |

Adjust the list to your own life and business. Fewer bots is fine; add a specialist only when an area generates enough recurring work.

## Ownership rules

1. **Single owner.** Every workstream has exactly one owning bot. If ownership is unclear, the relevant chief decides and records the decision.
2. **Handoffs are explicit.** When work moves between bots, the sending bot states what is done, what is left, and what the owner has already decided.
3. **Cross-side forwarding.** A personal chief that receives a business item forwards it to the business chief, and vice versa. It does not quietly do the work itself.
4. **Overlap goes to Finance.** Anything that mixes personal and business money goes to the Finance bot, which coordinates with the business chief as needed.
5. **Approvals stay with the owner.** No bot, chief or specialist, sends, pays, deletes permanently, or changes access without the owner's explicit approval.
6. **Decisions are recorded once.** When the owner makes a standing decision (for example, "always file receipts in the Orders folder"), it is written down where every relevant bot can see it.

## Avoiding duplicate work

Duplicate work wastes time and usage, and can cause conflicting replies.

- **Check before starting.** Before acting on an item, a bot checks whether another bot already owns or started it.
- **One watcher per inbox or feed.** Only one bot monitors each inbox, calendar, or notification source. Others receive forwarded items from that watcher.
- **Shared open-items list.** Keep a simple list with columns such as: item, owner, status, waiting on, next step.
- **No parallel drafts.** Only the owning bot drafts a reply to a given thread.
- **Chiefs coordinate.** The two chief bots may agree on who handles a task and when, to avoid overlap. They still bring consequential actions to the owner.

Example open-items list:

| Item | Owner | Status | Waiting on | Next step |
| --- | --- | --- | --- | --- |
| Renew service contract | Billing | Draft ready | Owner approval | Send after OK |
| Plan spring trip | Travel | Researching | Owner preferences | Present 3 options |
| School form due | Family and School Digest | Needs signature | Owner signature | Prepare signing workflow |
| Opt-out requests batch | Privacy and Opt-Out | In progress | Site responses | Report results |

## Organization and color-coding pattern

When a chat app shows bots in a list, giving each bot or group a consistent color makes it easy to see at a glance which side a bot belongs to.

Suggested pattern:

| Group | Color | Bots |
| --- | --- | --- |
| Personal specialists | Blue | Travel, Family and School Digest, Finance |
| Personal chief | A distinct accent, for example violet | Chief of Staff |
| Business specialists | Green | Billing, Sales, Technical Helper |
| Business chief | A distinct accent, for example cyan | Chief IT and Ops |
| Privacy bots | Gray | Privacy and Opt-Out |
| Separate ventures or inboxes | Their own distinct color, for example magenta or orange | Any bot tied to a separate business or mailbox |

Guidelines:

- Pick colors the owner likes and can tell apart quickly.
- Give each chief a color different from its specialists.
- Avoid colors already used for warnings or errors in your app, so status colors keep their meaning.
- Record the scheme so new bots follow it.

## When to add a bot

Consider a new specialist when:

- One area produces frequent, recurring work that clutters a chief's context.
- The area has its own rules, sources, or accounts.
- The owner keeps asking for the same kind of task.

Propose the new bot to the owner first, with its charter drafted from the template. Do not create bots without approval.
