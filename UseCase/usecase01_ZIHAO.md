# UC-01: Suspicious Message check (Check with Me)

**Feature Owner:** ZiHao

**Actor:** Person with intellectual disability (PWID)
**Supporting Actor:** Supporter
**Goal:** Checking if a message is suspicious and getting help and explaination from supporter
**Preconditions:** 
1. User is logged on to the application.
2. User encounters a message and is not sure whether it is suspicious or not
3. User have a supporter

**Main flow:**
1. User encounters a suspicious message
2. User can start a chat with their trusted supporter and paste the suspicious message in the char
3. Supporter can help user analyse the message
4. Supporter can help identify and explain why the message is or is not a suspicious message
5. Supporter can help provide solutions to keep user safe from the message if it is suspicious
6. Users can ask their supporter questions when they are in doubt
7. Supporter can clarify supporter's doubt

**Alternative flow:**
- 5a. Supporter not able to provide solutions → Supporter can prompt user to use the SCAMSHIELD website where professionals would provide them with the necessary solutions
- 7a. Supporter not able to answer user's doubt → Supporter can prompt user to use the SCAMSHIELD website where professionals will be there to answer their doubts
**Postcondition:** User understands how to use the SCAMSHIELD website

---
## How to turn this into a Figma AI prompt (AI drafts, you decide)

One screen = one prompt (a screen can cover more than one main-flow step).

**Helper prompt A (find gaps).** Paste with the use case above:

> Here is my use case in Markdown. Map it to SCUBA (Screen, Constraints, User,
> Business, Aesthetic). List what is already covered and what is missing, as
> questions for me to answer. Do not invent any details.

Screen: What exact screens, controls, and navigation are required for pasting a message, starting a chat, contacting a supporter, and opening SCAMSHIELD?
-Screen that shows chat with supporter should be implemented
-Controls that can bring user to exit chat or call the supporter should be implemented
-Navigation such as URL link to the official SCAMSHIELD website should be provided by the supporters too

Accessibility constraints: What accessibility requirements apply to PWID users—for example, text size, reading level, audio, icons, or error prevention?
-For text size, reading level, audio and icons. The user should be able to adjust them based on their own personal preferences.
-For error prevention, the supporter and user will be prompted to double check their message before they send it out

User and supporter roles: What are the privacy, authentication, and approval rules for what supporters can view or share? Who can be designated as a supporter?
-Supporter need to seek consent from user when they want to see the full text messages
-Consent can only be granted by user and consent must be granted by user before the user can have access to the chat.
-The supporter should only be a person which the user is comfortable with and feels safe with.
-The supporter must also need to have patience and empathy for the user

Business rules: What determines when a message is escalated to SCAMSHIELD, and what availability or response-time expectations apply to supporters?
-The user and message should only be send and directed to SCAMSHIELD when supporter is not able to provide solutions or answer the user's questions
-The user should expect 3-5 min wait time for supporter to read the message and reply to them.
-The user should expect supporter to be have a 24/7 availability

Aesthetic: What visual style, branding, tone, and interaction patterns are required for the chat and SCAMSHIELD guidance screens?
-The visual style and branding should be causal and easy to navigate so that user will not encounter any problems
-The tone should be a warm and gentle tone so that the user would not feel frightened to share their problens or scare them away
-The SCAMSHIELD guidance screen should be filled with some details to tell user what they are used for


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

Create a [CHECK: fidelity] [CHECK: device] wireframe of the supporter chat screen for Check with Me, an app by [CHECK: company].

The target user is a person with an intellectual disability [CHECK: age], who has encountered a message they are unsure about and wants help from a trusted supporter.

The business goal is to help the user discuss a suspicious message with their supporter and, if the supporter cannot help, guide them to the SCAMSHIELD website. The brand should feel casual, easy to navigate, warm, and gentle.

The screen must include these components, from top to bottom: a chat with the trusted supporter; controls to call the supporter or exit the chat; a way to paste and review a message before sending; a prompt for both user and supporter to double-check messages before sending; and space for the supporter to explain whether the message is suspicious and offer safety solutions. Show the expected 3–5 minute reply wait and 24/7 supporter availability. Include an alternative state for when the supporter cannot answer or provide a solution, with a place for the supporter to share the official SCAMSHIELD website link. The user must grant consent before the supporter can see the full text messages and before the user can access the chat. [CHECK: whether this screen should show the consent step or assume consent was given earlier.]

Constraints: Let the user adjust text size, reading level, audio, and icons to their preferences. Do not display the chat before the user grants consent. Use only a supporter the user is comfortable with and feels safe with.

Style: casual and easy to navigate, with a warm and gentle tone. [CHECK: grayscale, placeholder-image, and label-tone requirements were not specified.]




Review the draft: resolve every [CHECK], replace anything the AI invented, then
paste the approved prompt into the Figma Agents panel.
