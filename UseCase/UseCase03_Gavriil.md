# UC-03: Help Request and Consent (Check with Me(ScamBuddy)app)

**Actor:** Person with intellectual disability (PWID)
**Supporting Actor:** Trusted Supporter
**Goal:** Getting help from a trusted person regarding suspicious message while maintaining control on what information should be shared.
**Preconditions:** 
1. User is logged into the application.
2. User has at least one trusted supporter connected to their account. 
3. User encountering a suspicious message/situation and require assistance.

**Main flow:**
1. User opens the Help Request section.
2. System displays a list of user's available trusted supporter.
3. User to select a trusted supporter for assistance.
4. System displays a form for the user to write a short summary explaining their concern.
5. User explains a summary of the situation.
6. User proceeds to preview screen.
7. Systems displays selected supporter and exact information to be shared.
8. User to review the information and approve their consent.
9. User taps "Send".
10. System saves the request and sends to selected supporter.
11. System displays a confirmation message to indicate that request was successfully sent.

**Alternative flow:**
- 2a. No trusted supporters available→ system asks user to add a trusted supporter first.
- 3a. User does not select a supporter → system asks the user to select someone they trust.
- 5a. Summary is empty → system asks the user to enter a short summary
- 8a. User does not confirm consent → system will not send the request.
- 8b. User wants to make changes → system to allow the user to return and edit request or supporter.
- 9a. User cancels the request → system returns to the previous screen without sending.
- 10a. Request fails to send → system will show an error message and request user to retry.

**Postcondition:** Help request will be saved and sent to the selected supporter only after user gives consent. The request status will then be updated to "Pending".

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
