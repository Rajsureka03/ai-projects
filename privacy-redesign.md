# PII-Strike: a privacy redesign for Claude

A plug-in concept that helps college students get AI help with money questions without handing over more personal information than they mean to. It catches sensitive details before a message is sent, lets you redact them, and explains why they matter.

**Team:** Raj Sureka and a teammate  
**Course:** Georgia Tech CS 8803, Sociotechnical Security, Fall 2026  
**Platform:** web (Claude)  
**Tools:** Figma, Qualtrics, Claude  
A student concept, not an Anthropic product.

## The problem
Chat interfaces invite people to type freely, and personal details slip in mid-task. We asked: how might we reduce unintentional sharing of personally identifiable information in conversations with AI chatbots?

- **Who:** college students, many handling taxes or retirement accounts for the first time.
- **What:** financial personal information, such as tax forms and Social Security numbers.
- **Why Claude:** students already use it, and its incognito mode gave us a clear place to improve privacy.

## Key challenges
1. **Unintentional sharing.** Sensitive details can ride along in a message or a file.
2. **Privacy signals.** An incognito mode needs to show what it actually protects.
3. **Risk awareness.** People may not know why a particular detail is risky.

## The solution
**Protect:** remove personal information before it reaches the AI.  
**Educate:** explain what was found and why it matters.

## Key features

### Normal mode
Attach a file and type a question. A passive color border signals that something sensitive was detected, and a notice says what was found.

![Notice that a file has personal information](privacy-redesign/1-warning.png)

Pick what to redact before anything is sent.

![Choosing what to redact](privacy-redesign/2-choose.png)

Each detail comes with the reason to remove it.

![Why a detail is worth redacting](privacy-redesign/3-why.png)

### Incognito mode
The same redaction controls, built into incognito.

![Redaction choices in incognito mode](privacy-redesign/5-incognito.png)

A summary lists everything that was removed.

![Summary of what was redacted](privacy-redesign/4-summary.png)

All information in these screens is made up.

## Research
1. **Literature review** of security warnings, privacy notices and users' mental models.
2. **Survey** with 21 responses, from students and working professionals.
3. **Interviews** with 9 people: 4 college students and 5 experts in finance and AI.
4. **Low-fidelity prototype** in Figma, comparing passive and active warnings and an updated incognito mode.
5. **Usability testing** with 6 people across 15 tasks, thinking aloud. No real personal information was used.

## What we learned
- People we asked were already wary of giving AI their financial data.
- Color helped people notice the warnings, and they did not want warnings that felt too aggressive.
- Some could not tell what would be removed and what would be kept when choosing what to redact.
- The incognito redesign read as a dark theme, not as added protection.

## What we changed
- A neutral screen before any file is added.
- A warning that says clearly what is removed and what is kept.
- A confirmation that lists each redacted item.
- An incognito mode meant to feel different from a theme change.

## Next steps
- Test the high-fidelity prototype, which has not been usability tested yet.
- Try it in a live setting to see whether it changes what people share.
- Include people beyond privacy-aware students, and areas like health care, education and law.

## Limits
Small samples, mostly privacy-aware people around Georgia Tech, so treat the findings as early signals.
