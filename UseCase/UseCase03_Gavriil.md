# UC-03: Help Request and Consent (Check with Me)

**Feature Owner:** Gavriil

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

Using my updated Use Case 03 and the additional features below, create a connected low-fidelity mobile wireframe flow for Check With Me.

Create a low-fidelity mobile phone wireframe for the updated Help Request and Consent feature in Check With Me, a mobile application designed to help Persons with Intellectual Disabilities (PWIDs) seek assistance when encountering suspicious messages.

1. Target User

The target user is a Person with Intellectual Disability (PWID) who may need assistance when encountering suspicious messages or potentially fraudulent online situations.

The user's goals are to:

Ask a trusted supporter or volunteer supporter for help.

Explain what happened through a simple chat interface.

Attach an image of a suspicious message as supporting information.

Review the information before sharing it.

Return to previous conversations through Chat History.

Edit or withdraw a help request after it has been sent.

The user may need simple instructions, clear navigation and an easy-to-understand interface.

2. Business Background and Goals

Check With Me aims to protect PWIDs from AI-enabled scams, phishing and online impersonation while maintaining their privacy, independence and personal control.

The application should allow users to seek assistance without automatically sharing their personal information.

The updated Use Case 03 should also connect with the existing chat history and supporter conversation feature from Use Case 01, allowing users to continue previous conversations instead of starting over.

3. Required Screens and Components

Screen 1: Help Request and Supporter Selection

Include:

Page heading: "Who would you like to ask for help?"

List of existing trusted supporters.

An additional option to connect with or select available volunteer supporters.

Supporter profile pictures, names and labels.

Clear selection indicators.

A Chat History option to access previous conversations.

A Continue button.

Users should be able to choose either an existing trusted supporter or an available volunteer supporter.

[CHECK: Confirm whether volunteer supporters are selected from a pre-approved list or require a separate matching process.]

Screen 2: Tell Us What Happened / Chat Interface

Include:

Page heading: "What happened?"

A simple text input area for users to explain their concerns.

An option to attach an image of a suspicious message.

An image preview before sharing.

An option to remove an attached image.

A clear indication of which supporter will receive the request.

A Continue button to proceed to reviewing the request.

A Chat History option that allows users to return to previous conversations.

The chat interface should connect to the existing supporter conversation from Use Case 01.

Users should be able to revisit previous conversations and continue communicating with the same supporter.

Screen 3: Review Your Request

Include:

Page heading: "Please check your request".

Selected supporter's profile picture and name.

The user's written message summary.

An attached image preview, if an image was added.

Explanation: "This is the information your trusted supporter will receive."

An "Edit Request" button.

A "Change Supporter" option.

A large "Continue" button to proceed to consent.

Users must be able to review the exact information and attachments before sharing them.

Screen 4: Confirm and Send

Include:

Page heading: "Are you ready to send?"

A summary of the selected supporter.

A consent checkbox with the text: "I agree to share this information with my trusted supporter."

A Send Request button that remains disabled until consent is given.

An Edit Request button.

A Cancel option.

The request should only be sent after the user provides consent.

Screen 5: Request Sent / Confirmation

After successfully sending the request, display:

Confirmation message: "Your request has been sent!"

The selected supporter's name.

A simple request status indicator.

An option to open the conversation.

An option to return to Chat History.

An option to edit or withdraw the request.

The sent request should also appear in the user's Chat History so they can return to the conversation later.

Screen 6: Chat History

Include:

Page heading: "Chat History".

A list of previous conversations with trusted supporters and volunteer supporters.

Supporter profile pictures and names.

Short previews of previous messages.

Request status indicators, such as Pending, Replied or Closed.

Date and time of previous conversations.

A button to reopen an existing conversation.

Users should be able to select a previous conversation and continue chatting without creating a completely new conversation.

The Help Request feature should connect with the existing chat history from Use Case 01 instead of creating a separate chat history.

Screen 7: Edit or Withdraw Sent Request

After a request has been sent, users should have the option to manage it.

Include:

Page heading: "Manage Your Request".

A preview of the submitted message.

An "Edit Request" option.

A "Withdraw Request" option.

A Cancel button.

If the user chooses to withdraw the request:

Display a confirmation message asking whether they are sure.

Explain that withdrawing closes the request but does not delete the existing chat history.

Provide a Confirm Withdrawal button.

Provide a Keep Request button.

If the user edits the request:

Allow them to update the message or attachment.

Display the updated information before confirming the changes.

[CHECK: Include a notification reminding users that they can edit or withdraw their request after sending. The exact notification timing and withdrawal availability period have not been confirmed.]

4. Alternative and Error States

Include the following situations:

No trusted supporters available: Inform users that they need to add a trusted supporter or explore available volunteer supporters.

No previous conversations: Display a friendly message explaining that no chat history is available yet.

No image attached: Allow users to continue with only a written message.

Image upload unsuccessful: Display a simple error message and allow users to try again.

No consent given: Keep the Send Request button disabled.

Request successfully withdrawn: Display a confirmation that the request has been closed.

Request already closed: Inform users that the request can no longer be edited or withdrawn.

Volunteer supporter unavailable: Inform users and allow them to select another supporter.

5. Design Constraints

Design for a mobile phone interface.

Use simple English and short instructions.

Use large, readable text and buttons.

Use clear icons with text labels.

Keep the navigation consistent across screens.

Allow users to return to previous screens.

Clearly indicate the selected supporter.

Ensure users can review information before sharing it.

Do not automatically share images or messages without user consent.

Make Edit, Withdraw and Cancel actions easy to identify.

Maintain a connection between Use Case 01 chat history and Use Case 03 help requests.

Keep the interface accessible and uncluttered.

6. Visual Style

Low-fidelity grayscale wireframe.

Use placeholder profile pictures.

Use placeholder images for suspicious messages.

Use simple cards and clearly separated sections.

Use consistent button placement.

Use friendly and reassuring labels.

Avoid excessive text and complicated navigation.

7. Expected User Journey

The overall user journey should follow this sequence:

Select a trusted supporter or volunteer supporter.

Explain what happened through the chat interface.

Attach an image if necessary.

Review the message and attachment.

Give consent before sending.

Receive a request-sent confirmation.

Open the conversation or return to Chat History.

Continue the conversation with the supporter.

Receive a notification reminding the user that they can edit or withdraw their request.

Edit or withdraw the request if necessary.

The final design would demonstrate how Use Case 03 integrates with Use Case 01 while allowing PWIDs to maintain control over their conversations, requests and personal information.