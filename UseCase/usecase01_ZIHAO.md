# UC-01: Suspicious Message check (Check with Me(ScamBuddy)app)

**Actor:** Person with intellectual disability (PWID)
**Supporting Actor:** Supporter
**Goal:** Getting help annd suggestions from Supporter on how to respond to suspicious message
**Preconditions:** 
1. User is logged into the application.
2. User encountering a suspicious message/situation and require assistance.

**Main flow:**
1. User can start a chat with their supporter
2. User can paste the suspicious message they get in to the chat
3. Supporter then can assist User 
4. Supporter can explain message to user and provide practical solutions
5. User can ask questions to clear their doubt
6. Supporter can answer their User's doubt

**Alternative flow:**
- 3a. Supporter not able to explain message → Supporter can briefly describe the message to them and help them identify if they are good or bad
- 6a. Supporter not able to clarify user's doubt → supporter can refer user to other reliable sources to clarify their doubts

**Postcondition:** User trust the Supporter

---
## How to turn this into a Figma AI prompt (AI drafts, you decide)

One screen = one prompt (a screen can cover more than one main-flow step).

**Helper prompt A (find gaps).** Paste with the use case above:

> Here is my use case in Markdown. Map it to SCUBA (Screen, Constraints, User,
> Business, Aesthetic). List what is already covered and what is missing, as
> questions for me to answer. Do not invent any details.

User: What support or communication methods are required to make the chat understandable and accessible for a person with intellectual disabilities?

Constraint: When must the supporter respond or refer the user to a reliable external source?
-When the supporter is not able to answer the user
-When the user do not understand the supporter

Business: Who qualifies as a supporter, and what training or authorization do they need?
-Someone whom the user trust
-The supporter needs to know how to comfort the user and take care of his emotions
-The supporter needs to know what to do under any circumstances such as when the user loses control of their emotions

Screen: What chat features, controls, or information should be visible during and after the conversation?
-Features such as "help" shoould be visible so that the user can seek help when needed
-Information such as how to control emotions and who to seek help from should be given so that the user know what to do
 when not feeling well


Aesthetic: What tone and visual style should the chat use to help the user feel safe and trust the supporter?
-Visual style such as sunset or paintings can help user to feel more calm when texting as the picture gives off a relaxing vibes
-Tone such as calming and encouraging should be used so that the user will not feel pressuredl;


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

Create a [CHECK: fidelity] [CHECK: device] wireframe of the chat screen for Check with Me (ScamBuddy), a [CHECK: product type] by [CHECK: company]. The target user is a person with an intellectual disability who needs help understanding suspicious messages and deciding how to respond.

Include a chat with the supporter, message input and send button, clear explanations, practical suggestions, follow-up questions, and reliable-source referrals. Show a fallback for when the supporter cannot explain the message: give a brief description and help the user judge it, or refer them to a reliable source.

Use simple language, a calm and reassuring tone, readable text, large buttons, and clear layout. Style: grayscale wireframe.




Review the draft: resolve every [CHECK], replace anything the AI invented, then
paste the approved prompt into the Figma Agents panel.
