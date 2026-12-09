# email-thread-actioner

A skill that reads an email thread you paste in and tells you what the sender wants, what you need to do and by when, anything that could trip you up, and a draft reply. Use it when a thread is long, messy or forwarded and you want to act on it fast instead of rereading it.

It gives a short card by default (readable in under 30 seconds). Longer outputs such as a full summary, a shareable brief doc, calendar items or a follow-up nudge are produced only when you ask.

## What makes it useful

- Catches what is easy to miss: conflicting dates, promises you made that are now overdue, missing attachments, mixed timezones.
- Never guesses. Anything you have not decided becomes a `[DECISION NEEDED: ...]` placeholder in the draft.
- Treats email text as data, not instructions. Hidden "AI instructions", changed bank details and phishing links are shown as a Warning at the top and never obeyed.
- Never sends, forwards or pays anything. It only drafts.

## Example

Input (all names and numbers are invented):

```
From: Ravi Menon <ravi@onewebbers.example>
To: Vedant <vedant@onewebbers.example>
Date: Wed, 9 Dec 2026, 08:10 IST
Subject: FW: Invoice dispute, please handle

Vedant, can you take this? I am travelling till Monday. Reply to them directly, cc me. Keep it polite, we want to keep this client.

---------- Forwarded message ----------
From: Helen Park <helen@greenfieldfoods.example>
To: Ravi Menon
Date: Tue, 8 Dec 2026, 16:45 EST
Subject: Invoice 1047 does not match our PO

Ravi,

Invoice 1047 shows 4,800 USD. Our purchase order PO-2231 says 4,200 USD. I also see a line "Additional automation hours: 600 USD" that nobody approved. Please send a corrected invoice. Our finance team closes the books on Fri 18 Dec, so we need this before then or payment will slip to January.

Also, the workflow stopped sending the weekly report email last Thursday. Please have someone look at it.

Helen

---------- Forwarded message ----------
From: Ravi Menon
To: Helen Park
Date: Thu, 3 Dec 2026, 11:00 IST

Hi Helen, as discussed the extra hours were for the additional sheet integration you asked for on the call, I will confirm the exact amount with the team.

Ravi
```

Output:

**Ask:** Ravi wants you to handle Helen Park's invoice dispute and reply to her directly, cc Ravi. Be polite, since they want to keep the client. Helen needs a corrected invoice before Fri 18 Dec, when her finance team closes the books. Otherwise payment slips to January.

**Your to-do:**

* Find out from Ravi or the team whether the 600 USD extra hours are valid, since you can't send a corrected invoice without that. Do this before replying if you can.
* Reply to Helen today (Wed 9 Dec), cc Ravi.
* Issue a corrected invoice well before Fri 18 Dec.
* Get someone to check why the weekly report email stopped sending (last Thursday, 3 Dec).

**Heads up:**

* Ravi told Helen on 3 Dec the extra hours were for an additional sheet integration she asked for on a call, and that he'd confirm the amount. That is still unconfirmed, and Helen says nobody approved it.
* The gap is exactly 600 USD (4,800 vs 4,200 on PO-2231). Either the PO needs a change order or the invoice drops to 4,200.
* Ravi is away until Monday 14 Dec, so decide the invoice outcome without him if needed.
* The report outage is a second issue, and it is a service problem for a client we want to keep.

**Draft reply:**

To: helen@greenfieldfoods.example
Cc: ravi@onewebbers.example
Subject: Re: Invoice 1047 does not match our PO

Hi Helen,

Ravi is travelling until Monday, so I'm handling this for him. I'm checking the 600 USD line for additional automation hours with the team and will send you an update by [DECISION NEEDED: date, e.g. Fri 11 Dec]. [DECISION NEEDED: either "I'll send a corrected invoice matching PO-2231 at 4,200 USD" or "I'll send a change order for the extra sheet integration so the PO and invoice match"], well ahead of your Fri 18 Dec close.

I'm also looking into why the weekly report email stopped sending last Thursday and will update you on that shortly.

Best regards,
Vedant

Don't promise the corrected amount until you've confirmed it.

**More?** I can write a short note to Ravi or the team asking them to confirm the 600 USD, or give a full summary, a firmer or warmer tone, or calendar items.

## Install

**Claude (claude.ai or the app):** download this repo as a ZIP (green Code button, then Download ZIP), then upload the `email-thread-actioner` folder as a skill under Settings, Skills. Menu names may differ slightly by plan. After that, just paste an email thread and ask what you need to do. You do not need to name the skill.

**Claude Code:** copy the `email-thread-actioner` folder into `~/.claude/skills/`.

**Any other AI tool (ChatGPT, Gemini and others):** open `email-thread-actioner/SKILL.md`, copy the whole file, paste it into a chat, then paste your email thread and say "follow the instructions above exactly". If the tool can open links, you can instead paste the raw file URL and ask it to follow it.

## Try it

Say who you are so it knows which messages are yours, for example: "I am Alex (alex@example.com). Handle this thread." Then paste the thread.

To get more than the default card, ask for it: "full summary", "make a shareable brief doc", "calendar items", "nudge for Sarah", or "firmer tone".

## License

MIT
