---
name: followup
description: This skill should be used when the user asks for a message about work on a ticket, task or development request — "prepare a follow up", "message to the customer", "hand off to the consultant", "what do I tell the client", "reply to my colleague", "status update for the customer" — or invokes /followup [customer|consultant|colleague] [record ID] [language]. It writes one message the user can post without editing, saves it in the ticket's notes folder and shows it: one line for a development request that needs nothing else, and for a customer what is live, how it works, what to test and the questions that block. Not for researching an answer to a new customer question; that is 360-brain where the session has it.
version: 2.0.0
---

# `/followup` — one message about work you own

```
/followup [customer | consultant | colleague] [ticket, task or request ID] [language]
```

The user posts the message by hand. The draft is right when they post it
without editing it. These rules come from comparing earlier drafts with what
the user really posted: they cut most of a consultant draft, and in a customer
draft the causes, the edge cases and the questions at the end.

## When it is another skill's job

- **A new question that needs research** (why does Odoo do this, is it
  standard, was it solved before): `360-brain` reads the customer's setup and
  360's history and drafts the reply. Use it when the session has the
  `360-support` plugin; come back here only to save the agreed text.
- **What to answer is not decided yet**: `decide`.

## Steps

1. **Collect the facts**, cheapest source first: the ticket's `brief.md` (see
   "Ticket notes" in the agent instructions), this session, the open PRs. When
   a record ID is given and the brief is missing or older than the last
   chatter, read the record with `development-request`.
2. **Read the user's own last three messages** to this reader: `mail.message`
   on the record, its ticket or its parent task, with the user as author,
   newest first, and the message you are answering. They show the greeting, the
   tone and what the reader already knows. Do not repeat what they already
   said, and do not copy their typos. What was posted counts, not what an
   earlier draft in `messages/` says. Skip this step without the 360 MCP.
3. **Pick the reader** from the argument. Without one: the consultant when a
   consultant other than the user is the contact on the record, otherwise the
   customer. Name the reader in your reply when you picked it.
4. **Write it** as the reader's section below says, then check it against
   *Leave out*.
5. **Save and show** (see *Your reply*). The file is
   `<ticket notes folder>/messages/<YYYY-MM-DD>-<reader>.md` (add `-2`, `-3`
   when the name exists) and holds only the message: no title, status or notes.
   A spreadsheet or guide that goes with it is saved in the same folder. When
   the user already edited a file there, change their file; never regenerate it.
6. **Update `brief.md`**: what the message says under "Promised", and what you
   left out but still needs an answer under "Open questions", marked as drafted
   on today's date. It becomes "sent" when the user says they sent it.

## Consultant or colleague

Start with `@Full Name`, as 360 shows it, and the state. Then ask yourself:

- Do they have to set something up?
- Is there something they cannot know from the request: it works differently
  than asked, it has a limit they will run into, or you changed data?
- Do you need a decision or information from them?
- Does testing it take several actions in a fixed order: scanning in the
  Barcode app, a sale in the Point of Sale, a report with options, a sync
  someone has to start?

**Four times no: one line, nothing else.** They wrote or read the request, so
they know what was asked and how to test it. This is the normal case, and a
second round on the same request nearly always is.

> @Anna Smit deployed on staging, let me know if it can go to production

**Any yes: the same line, plus only that.** For setup and for a test in several
actions: two to five numbered steps, also when the request describes them, and
a screenshot when there is one. Not a yes: repeating what was asked, old
records that stay as they are, a side effect they will not notice.

> @Anna Smit deployed on staging. The discount only applies to new orders;
> should I also update the open quotations (about 40)?

A colleague who has to build on it (a mapping, an import, a review) also gets
the exact names: fields, values, the PR link.

## Customer

In this order, leaving out what does not apply:

1. `Hi <first name>,` or `Hi everyone,` when more than one person from the
   customer is involved on the record.
2. **What is live now and where**, in one or two sentences, with what the user
   already did or ran ("I synced last week's orders") and a link to one example.
3. **How it works**, only what they see or use: one short line per point,
   without the consequence they can work out themselves ("Odoo leads" is
   enough). Keep the facts they need to work with it.
4. **What to do or test**, when it is not obvious.
5. **The questions that block the work.** Each with a proposal: "I'll use the
   sales price unless you want another one." One or two; more only when they
   all block.
6. `Let me know if you have any feedback`, or the one thing you wait for.

- When they asked several things, quote each point in their words and answer
  below it, in their order. Answer only what they asked.
- An answer to one question is two or three sentences. A new sync or feature is
  100 to 200 words. Go over that only when they need every line to act.
- For a proposal: what you suggest, how it will work, `[estimate]`, and "let me
  know if you agree".
- No sign-off, unless the user's earlier messages to this reader have one.

## Leave out

For every reader. The user removes these nearly every time:

- **Why it broke or how you found it.** One clause at most, and only when they
  asked for the cause.
- **PRs, CI, builds, merges, module upgrades** and "once it is deployed". Write
  the message for the moment it is posted, when the change is live.
- **Edge cases, counts, side effects and what does not change**, unless the
  reader will meet them this week. A count stays when it sizes a decision
  ("about 590 orders have no payment, should I map it?").
- **Questions and open points that do not block.** Put them in your reply.
- **Test steps the reader can guess**, and "Expected:" lines for the obvious.
- **Technical names**, except for a colleague who needs them.

When the user asks for a shorter version, drop whole points. Do not squeeze the
same points into denser sentences.

## How it reads

- English, unless a language is given or `brief.md` records one for this
  reader. The chatter being Dutch is not a reason to write Dutch.
- "I" and "we", casual, short sentences, one thought per line.
- The words the customer sees on the screen: `staging` and `production`, the
  English menu path, a field by its label, `company` and `contact` instead of
  your own word for them. For a customer no model, field or module names.
- An assumption reads as one: "I assumed these defaults", "I suggest".
- Facts only from the brief, the record or the code. No hours, price or date
  the user did not give. Mark anything you could not verify as not verified.
- Do not offer custom development or Odoo Studio. When configuration cannot
  do it, say what is possible today and leave the proposal to the user.
- Never mention AI or agents. Never name another customer. No e-mail addresses
  or phone numbers.

**Placeholders** for what only the user can add, at the place where it belongs:
`[screenshot: the new field on the product]` where a picture replaces two
sentences of explanation, `[link: example order]` when you do not have the real
URL, `[estimate]` for work that costs extra hours. At most three. Use the real
link when you know it, and never invent one.

## Your reply

The message comes first, as normal Markdown between two horizontal rules (not
in a code block or a quote, so a table pastes into 360 as a table). Below it,
only the lines that apply:

```
Send after: <what must be live first>
Left out:
- <a risk or question the user may want to add, at most three>
<path of the file>
```

`Left out` is for what could go wrong or cost something if nobody says it, one
line each, never a summary of everything you skipped. Say no more than this:
no introduction, no technical recap, no explanation of your choices.

## Example

The facts: the dealer price sync is built, runs every 30 minutes, was broken by
a renamed field, skips 212 products without a price, and is live on staging.

Too much:

> Hi Tom, the price sync is ready and will be on staging once the build is done.
> The old sync failed because the price field was renamed in March, so every
> run stopped at the first product. It now sends the dealer price every 30
> minutes. 212 of the 4,310 products have no price and are skipped. Products
> archived in Odoo are not touched. Three open points: …

What the user posts:

> Hi Tom,
> The price sync is live on staging. I ran it for all products, here is an
> example: [link: example product]
> When you change a price on the pricelist in Odoo, the webshop shows it within
> 30 minutes. Products without a price are skipped.
> Can you change a few prices and check them in the webshop?
> Let me know if you have any feedback

## Boundaries

Never send, post or e-mail the message, and never write it to 360 (chatter,
notes): the user does that. A file for the customer in 360's look goes through
`360-housestyle` with the PDF, Word or Excel skill when the session has them.
