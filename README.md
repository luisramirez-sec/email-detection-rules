# Email Detection Rules

I spent several years in anti-money-laundering and financial crime compliance, which taught me how fraudsters think and how they move.

As I grow in my career, writing detection rules is the skill I most want to master. My goal is to move into detection engineering, and this repo is where I practice. It covers the full range of email threats: impersonation, business email compromise, password phishing, lookalike domains, malicious attachments, and new attack types as they show up.

I write each rule in plain logic first, then test it against made-up emails, then document what went wrong and what could still slip through. Every rule here was a chance to get something wrong and learn why.

## What's in here

| Folder | Attack type |
| --- | --- |
| [01-executive-impersonation](01-executive-impersonation/) | Fake executives asking for money, gift cards, or payroll changes |
| [02-brand-impersonation](02-brand-impersonation/) | Fake Microsoft, DocuSign, shipping, and bank emails that steal passwords |
| [03-lookalike-domains](03-lookalike-domains/) | Typosquatted vendor and company domains |
| [04-payloads](04-payloads/) | Attachments, QR codes, and callback phone numbers |
| [05-emerging-threats](05-emerging-threats/) | Calendar invites, app-consent phishing, AI-written phishing, fake recruiters |
| [06-tuning-case-studies](06-tuning-case-studies/) | Rules that had problems, and how I fixed them |
| [word-bank.md](word-bank.md) | Signals and wording variations I reuse across rules |
| [TEMPLATE.md](TEMPLATE.md) | The write-up format every rule follows |

## How each rule is written

Every rule file has the same parts:

1. **The attack** – who is being impersonated and what the scammer wants
2. **Example email** – a made-up sample
3. **Signals** – required, bonus, and "do not flag" conditions
4. **The rule** – plain logic (`FLAG IF ... AND ... AND ANY OF ...`), not tied to any one product's syntax
5. **The prompt I gave the AI** – I use AI to draft and stress-test rules
6. **What the AI got wrong** – mistakes I caught and corrected
7. **Test results** – attack samples and normal emails, and whether the rule flagged each
8. **Known gaps** – what could still get through
9. **What I learned**

## Ground rules

- Every sample email is invented. Company names are fake (Acme Corp) and domains use reserved example domains (`example.com`, `example.net`, `example.org`).
- No real email samples, customer data, or employer material of any kind.
- Rules are written as product-neutral logic so they can be translated into any email security platform's rule language.

## Contact

- GitHub: [luisramirez-sec](https://github.com/luisramirez-sec)
- LinkedIn: www.linkedin.com/in/luis-ramirez-696336180
