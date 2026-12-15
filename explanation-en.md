# How I Use AI to Quickly Break Down a Process and Its Risks

Most security problems do not start with a clever attack. They start with an ordinary process nobody has looked at carefully. New employee onboarding is a good example: one person, six or seven systems, three departments.

I wanted a fast way to turn "a process" into something I can review. So I wrote one structured prompt and ran it on employee registration. It asks the AI to act as an information security and risk specialist and to return four things: process stages, risks per stage, controls with an owner and a way to check them, and what can be automated.

## What came out

The AI split onboarding into eight stages, from HR data entry to a 30-day access review. Some risks were obvious (weak passwords, no MFA). The more useful ones were quieter:

- **Excessive access "just in case"** at the request stage.
- **Badges** issued before checks or never returned.
- **Access reviews** that simply never happen, so extra rights stay for years.

For each risk it proposed a control, an owner and a check. Examples: role-based access templates, mandatory MFA, a standard encrypted PC image, and a 30-day review.

## What AI is good for here

- Producing a complete first draft in a minute instead of an hour.
- Proposing access bundles based on a role.
- Flagging unusual or oversized requests for a human to review.

## What it should not do

AI should not grant access by itself. It suggests; a person approves. And the output is generic: it knows nothing about your company's systems, laws or history. I treat it as a checklist to challenge, not as an audit result.

## How to try it

The prompt and the full result are in the repository. Replace the process description with your own (for example "offboarding" or "vendor access"), run it, and then edit the result by hand. The editing is where the real thinking happens.
