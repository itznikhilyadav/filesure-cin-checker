# CIN & LLPIN Checker

A single web page where you paste Indian company CINs and LLPINs, one per line, and get back what each number means.

Built by Nikhil Yadav for the FileSure AI Builder Internship take-home project.

## What it does

For every line it reports:

- Valid format or not — and if not, exactly what is wrong, part by part
- Company or LLP
- Listed or unlisted
- State
- Year of incorporation
- Company type (public, private, one-person company, government company, …)
- Industry (NIC) code and registration number for CINs

It also handles empty input, wrong input, very long lists, lowercase, spaces and hyphens, and works on phone and laptop. Everything runs in the browser; no data is sent anywhere.

## How a CIN works

A CIN is 21 characters in six parts:

| Part | Characters | Meaning |
|---|---|---|
| 1 | 1 letter | L = listed, U = unlisted |
| 2–6 | 5 digits | Industry (NIC) code of the main activity |
| 7–8 | 2 letters | State of the registered office |
| 9–12 | 4 digits | Year of incorporation |
| 13–15 | 3 letters | Company type (PLC public, PTC private, OPC one-person, NPL Section 8, GOI/GAP government, …) |
| 16–21 | 6 digits | Registration number |

An LLPIN looks like `AAA-1234` (3 letters, hyphen, 4 digits). It is only a serial number — it does not encode state, year or type, so the page says so instead of guessing.

## Decisions

- **One static page, no backend.** The task is format checking and explanation, so a server would add cost and failure points for no benefit. It also means pasted numbers never leave the user's browser, which matters for CAs and lawyers pasting client lists.
- **Explain every error, not just "invalid".** Each part is checked separately, so the user learns which characters are wrong and what they should be.
- **Warn, don't reject, on unusual-but-possible combinations** (for example a public company that is unlisted, or a rare company-type code). Rejecting real numbers would be worse than flagging them.
- **Say what the number cannot tell you.** A correctly formed CIN is not proof the company exists or is active, and an LLPIN encodes nothing beyond a serial. The page states both plainly.

## Run it

Open `index.html` in any browser, or serve the folder with any static host (GitHub Pages, Netlify, Vercel).

## AI use

Built with AI assistance, as the task expects. The full AI conversation for this project is in `ai-chats/`.
