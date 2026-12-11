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

1. Privacy and Consent
What exact information should the user be able to review and approve before sending the help request?
Ans: User should be able to review suspicious message, warning signs, the help request summary and selected trusted supporter before sending. The system must obtain the user's consent before sharing any sensitive data.

2. Trusted Supporter Selection
Should users be able to change their selected trusted supporter if they accidentally choose the wrong person?
Ans: Yes. Users should be able to return to previous page to reselect a different trusted supporter before sending the request. This helps to prevent information being shared to the wrong supporter.

3. Editing and Cancellation
Should users be allowed to return to previous screens to edit their summary or cancel their request before sending?
Ans:Yes, user's should be allowed to return to previous page to review or edit any information. They should also be able to cancel any request they want before sharing to prevent any accidental sharing.

4. Accessibility
What accessibility features should the interface include to support PWIDs? For example, simple English, large buttons, clear icons and step-by-step instructions.
Ans: The interface should use simple English, large buttons, clear icons with text labels and step-by-step guide. A consistent layout and readable text should also be provided to make navigation easier for PWIDs user.

5. Error Handling
If the help request fails to send, should the system display an error message and allow the user to retry?
Ans: Yes. The system should display a clear and simple error message explaining why the request was not sent. Users should be given an option to retry sending their request again without having the trouble to re-enter their information.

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

Create a **low-fidelity mobile phone wireframe** of the "Review Your Request" screen for **ScamBuddy**, a mobile application that helps Persons with Intellectual Disabilities (PWIDs) seek assistance when encountering suspicious messages.

The target user is a **Person with Intellectual Disability (PWID)** who needs help from a trusted supporter when encountering suspicious messages. User's goal is to review the information being shared and give consent before sending a help request. The user may need simple instructions and an easy-to-understand interface.

The goal is to help PWIDs seek assistance from trusted supporters while maintaining control over their personal information.

The screen must include the following components from top to bottom:
1. Page heading: "Please check your request".
2. Selected trusted supporter's profile picture and name.
3. A message card displaying the user's written summary.
4. An explanation stating: "This is the information your trusted supporter will receive."
5. An "Edit Request" button.
6. A "Change Supporter" option.
7. A large "Continue" button to proceed to the consent screen.

Include an appropriate empty state if no trusted supporter has been selected, informing the user to select a trusted supporter before continuing.

Constraints:
- Use simple English and short instructions.
- Use large, readable text and buttons.
- Use clear icons with text labels.
- Allow users to return to previous screens to edit their information.
- Clearly separate the supporter details from the message summary.
- Ensure users can review the exact information before proceeding to consent.
- Design for a mobile phone interface.

Style:
- Low-fidelity grayscale wireframe.
- Use placeholder profile pictures.
- Use clear, friendly and reassuring labels.
- Keep the layout simple, uncluttered and accessible for PWIDs.