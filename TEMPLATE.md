# Rule: [Name, e.g. Fake Voicemail With Web Page Attachment]

## The attack
Who is being impersonated, and what the scammer wants.

## Example email (made up)
```
From: ...
Reply-To: ...
Subject: ...

Body:
...
```

## Signals
- **Required:** ...
- **Bonus:** ...
- **Do not flag:** ...

## The rule
```
FLAG IF:
  ...
  AND ...
  AND ANY OF: ...
```

## The prompt I gave the AI
> ...

## What the AI got wrong
- ...

## Test results
| # | Email | Should flag? | Did flag? | Notes |
| --- | --- | --- | --- | --- |
| 1 | Scam example | Yes | | |
| 2 | Real brand email | No | | |

## Known gaps
What could still slip through, and what a second rule would cover.

## What I learned
One or two sentences.
