# UC-04: Supporter Review and Reply (Check With Me app)

UC-[CHECK]: Supporter Review and Reply (Check With Me app)
Actor: Chosen trusted supporter
Goal: Review only the summary the user approved and reply in the same support case
Preconditions: The user has selected this supporter, reviewed the sharing preview, confirmed consent, and sent a help request

**Main flow:**
1.The supporter opens the new help request
2.The system shows the user's approved summary in the support conversation
3.The supporter reviews the summary without seeing unrelated checks or chat history
4.The supporter writes a clear and reassuring reply
5.The supporter selects "Send reply"
6.The system adds the reply to the same support case
7.The user sees the supporter's reply in the same conversation

**Alternative flow:**
2a. The user did not approve the original suspicious message → system shows only the approved short summary
2b. The user approved the original suspicious message → system shows the summary and that approved message
3a. The supporter tries to open a case that was not shared with them → system denies access
4a. The reply is empty → system keeps "Send reply" unavailable
6a. The reply cannot be sent → system keeps the written reply and shows "Your reply was not sent. Try again."
7a. The user sends a simple message such as "Thank you" → supporter can reply naturally in the same conversation

**Postcondition:** The supporter's reply is saved in the same support case and is visible only to the user and the chosen supporter

---
## How to turn this into a Figma AI prompt (AI drafts, you decide)

One screen = one prompt (a screen can cover more than one main-flow step).

**Helper prompt A (find gaps).** Paste with the use case above:

> Here is my use case in Markdown. Map it to SCUBA (Screen, Constraints, User,
> Business, Aesthetic). List what is already covered and what is missing, as
> questions for me to answer. Do not invent any details.

Answer the gaps yourself, using your brief and research.

**Helper prompt B (draft the Figma prompt).** Paste with your use case and gap answers:

> Using my use case and my gap answers below, write one Figma AI prompt for the
> [screen] screen using this template. Use only my details. Mark anything you
> assumed with [CHECK].
>
> Create a [fidelity] [device] wireframe of the [screen name] for [product name], a [product type] by [company].
> The target user is [persona: age, context, goals, pain points].
> The business [background, brand values, goal].
> The screen must include [components, top to bottom], and a [error/empty state from the alternative flow].
> Constraints: [accessibility, platform, layout rules].
> Style: [grayscale, placeholder images, label tone].

Review the draft: resolve every [CHECK], replace anything the AI invented, then
paste the approved prompt into the Figma Agents panel.
