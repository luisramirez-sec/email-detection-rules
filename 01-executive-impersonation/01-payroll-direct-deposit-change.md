# Rule: Payroll Direct Deposit Change From a Free Email Address

## The attack
The scammer pretends to be an employee (often an executive) and emails Payroll or Human Resources from a free email account, asking to switch their direct deposit to a new bank account. If Payroll makes the change, the next paycheck goes to the scammer. There is no link and no attachment, so filters that only look for malicious links miss it. The whole attack is the words.

## Example email (made up)
```
From: "Dana Whitfield" <dana.whitfield.ceo@gmail.com>
To: payroll@acme.example.com
Subject: Direct deposit update

Body:
Hi,

I recently changed banks and need to update my direct deposit before the
next payroll run. Can you let me know what you need from me to make the
change? I'm in meetings all day so email is best.

Thanks,
Dana
```
Dana Whitfield is a real (fake) Acme Corp executive. Her real address is `dana.whitfield@acme.example.com`.

## Signals
- **Required:**
  - Sender address is on a free email provider (gmail.com, yahoo.com, outlook.com, hotmail.com, icloud.com, aol.com, proton.me)
  - Body or subject mentions payroll or banking changes (see [word bank](../word-bank.md#payroll-and-banking-changes))
  - Message is going to an internal recipient
- **Bonus (raise confidence):**
  - Display name matches a current employee's name
  - First time this sender has emailed this recipient
  - Urgency or "email only" language ("before the next payroll", "in meetings all day")
  - Reply-to differs from the from address
- **Do not flag:**
  - Messages from the company's own payroll provider domain (for example, a real payroll service sending a change confirmation)
  - Replies inside a thread the internal Payroll team started
  - Senders with an established history of normal back-and-forth with the recipient

## The rule
```
FLAG IF:
  sender domain IS IN free_email_providers
  AND recipient IS internal
  AND (subject OR body) CONTAINS ANY OF:
        "direct deposit", "payroll", "paycheck",
        "bank account", "routing number", "account number",
        "changed banks", "new bank", "update my bank", "banking details"
  AND ANY OF:
        sender display name MATCHES an employee name
        sender has never emailed this recipient before
        body CONTAINS urgency or "email only" language
  AND NOT sender has prior two-way conversation history with recipient
```

## The prompt I gave the AI
> _Fill in after you do this step yourself. Paste the exact prompt you used to have the AI draft or critique this rule._

## What the AI got wrong
- _Fill in with real mistakes you caught. Things to watch for: did it require an attachment or link? Did it only match the exact phrase "direct deposit"? Did it forget to exclude the real payroll provider? Did it flag every Gmail sender who says "paycheck"?_

## Test results
| # | Email | Should flag? | Did flag? | Notes |
| --- | --- | --- | --- | --- |
| 1 | Example above (fake Dana, Gmail, "changed banks") | Yes | | |
| 2 | Same attack, but says "switched to a new credit union" | Yes | | Tests wording variation |
| 3 | Same attack from `dana.whitfield.ceo@outlook.com` with no urgency | Yes | | Display name match alone should carry it |
| 4 | Job applicant on Gmail asking "what is your payroll schedule?" | No | | Mentions payroll, no name match, but first-time sender. Watch this one |
| 5 | Real payroll provider email: "Your direct deposit change was processed" | No | | Provider domain excluded |
| 6 | Employee emailing from personal Gmail to their own manager, ongoing thread about vacation | No | | Prior conversation history |

## Known gaps
- An attacker using a **lookalike company domain** (acme-corp.example.net) instead of a free provider gets past this rule. That's covered in [03-lookalike-domains](../03-lookalike-domains/).
- An attacker using a **compromised real employee mailbox** passes every sender check. A second rule would need to look at behavior (first-ever payroll request from this account, new login location).
- Test 4 is the weak spot: a first-time Gmail sender who mentions "payroll" can trip the rule. Week 6 tuning target.
- A two-step attack ("Hi, are you available?" then the payroll ask) splits the signals across two emails. See the warm-up rule in this folder.

## What I learned
_Fill in in your own words after testing._
