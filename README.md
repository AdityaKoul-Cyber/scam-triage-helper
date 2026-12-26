# scam-triage-helper
# Non-Technical Account & Scam Triage Helper

A lightweight, privacy-first prompt workflow and plain-English guide that helps everyday users pause, spot red flags in suspicious messages or locked-account alerts, and take safe next steps—without clicking links or exposing sensitive personal data.

## The Problem
When a friend, family member, or non-technical user receives an urgent text, email, or account-lockout warning, panic usually leads to one of two bad outcomes: clicking a malicious link or forwarding sensitive details to someone for help. Most cybersecurity guides are either too technical or too long to read in the moment.

## How to Use It (3 Steps)
1. **Redact first (Mandatory Human Step):** Before pasting anything into an AI assistant, remove all real names, email addresses, phone numbers, account numbers, passwords, one-time codes, and live clickable links. Replace them with placeholders like `[SENDER_DOMAIN]`, `[LINK_TEXT]`, or `[PHONE_NUMBER]`.
2. **Paste the message into the Triage Prompt below:** Use Claude (or another text-only AI chat with memory/training disabled if available).
3. **Verify before acting:** Never follow a link, phone number, or recovery step provided inside the suspicious message or blindly inside the AI output. Always navigate directly to the official website or app yourself.

## The Custom Triage Prompt
Copy and paste this into your AI assistant, followed by the redacted message:

> You are a calm, plain-English cybersecurity triage helper for a non-technical user.
> Analyze the redacted message below. Do NOT give legal advice or guarantee whether a message is 100% safe.
>
> Respond strictly in these 4 short sections:
> 1. **Quick Risk Signal:** Low / Medium / High (with a 1-sentence plain-English reason).
> 2. **Red Flags Found:** Bullet points of specific urgency tactics, mismatched sender domains, odd phrasing, or requests for codes/payments. If none are obvious, say "No obvious text red flags—still verify independently."
> 3. **Safe Next Steps (No Links):** 2–3 concrete actions the user should take right now (e.g., opening the official app manually, checking login history, enabling MFA).
> 4. **When to Escalate to a Human:** One clear line telling the user when to stop and contact official bank/IT support or a trusted tech-savvy person.
>
> Redacted message to review:
> [PASTE REDACTED MESSAGE HERE]

## Where Human Review Matters (By Design)
AI is used here to lower panic and organize clues—not to make the final security call. A human must stay in the loop at three points:
* **Data Minimization:** Only a human can confirm no real PII, passwords, or MFA codes are pasted into the prompt.
* **Context Check:** An AI cannot see whether you actually requested a password reset five minutes ago or whether a "boss" email matches your real workplace habits.
* **Final Action & Escalation:** A human must independently look up official support numbers/URLs and decide whether to lock a card, reset credentials, or escalate to IT.

## Built With / Tools Used
* **Workflow & Prompt Testing:** Tested with [e.g., Claude / other tools you actually used] using synthetic and redacted phishing/account-lockout examples.
* **Privacy Note:** This project uses zero tracking, zero backend servers, and requires no account logins.
