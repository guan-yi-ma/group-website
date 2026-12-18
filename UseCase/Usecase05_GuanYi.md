# UC-05: Scam Practice (Check with Me)

**Feature Owner:** GuanYi

**Actor:** Person with intellectual disability (PWID)
**Goal:** To allow users to practise identifying potential scams through fictional scam scenarios, make decisions on how they would respond, and receive simple feedback to help them recognise scams and learn safer responses.
**Preconditions:** 
1. User is logged into the application.
2. User has access to the Scam Practice feature.
3. User is ready to participate in the scam practice activity.

**Main flow:**
1. User opens the Scam Practice section.
2. System displays a brief introduction explaining how the scam practice activity works.
3. User taps "Start Practice".
4. System displays a fictional scam scenario (e.g. suspicious text message, fake prize notification or phishing email).
5. User reads the scenario and reviews the message.
6. System displays a few possible responses for the user to choose from (e.g. reply to the message, click the link, ignore the message or ask someone they trust for help).
7. User selects the response they think is the safest.
8. System processes the user's selection.
9. System displays simple feedback explaining whether the selected response is safe or unsafe, with a short explanation of why.
10. System highlights the safer response and provides a simple tip to help the user recognise similar scams in real life.
11. User proceeds to the next fictional scam scenario.
12. System repeats steps 4–10 for a total of two or three scenarios.
13. After completing all scenarios, system displays a summary of the user's practice results.
14. System provides encouraging feedback and reminds the user of basic scam safety tips.
15. User can choose to practise again or return to the main menu.

**Alternative flow:**
- 3a. User does not want to start the practice → System allows the user to return to the previous screen.
- 5a. User does not understand the scenario → System provides a simple explanation or allows the user to review the scenario again.
- 7a. User does not select a response → System prompts the user to choose an answer before proceeding.
- 8a. User selects an unsafe response → System explains why the response may be dangerous and shows the safer action the user should take.
- 11a. User wants to stop practising → System allows the user to exit the activity and return to the main menu.
- 12a. User completes fewer than three scenarios → System displays the results based on the scenarios completed.
- 14a. User wants to practise again → System allows the user to restart the activity with new or repeated scenarios.
**Postcondition:** User completes two or three fictional scam practice scenarios and receives simple feedback on their choices. The system displays the user's practice results and reinforces safer ways to respond to suspicious messages or situations.
---
## How to turn this into a Figma AI prompt (AI drafts, you decide)

One screen = one prompt (a screen can cover more than one main-flow step).

**Helper prompt A (find gaps).** Paste with the use case above:

> Here is my use case in Markdown. Map it to SCUBA (Screen, Constraints, User,
> Business, Aesthetic). List what is already covered and what is missing, as
> questions for me to answer. Do not invent any details.

Answer the gaps yourself, using your brief and research.

1. What device are you designing it for?
Phone App, to make it more accessible to users

2. How many scam scenarios should users complete?
3 scenarios, randomised

3. How should users receive feedback after answering?
Text explanation with a recommended safer action and safety tip

4. Can users retry a question after choosing an unsafe answer?
Yes, allow users to try again

5. Can users exit the practice halfway through?
Yes, show an exit confirmation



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

Design a mobile app UI for **Check with Me**, specifically for its **Scam Practice** feature.

The app is designed for young adults and adults with Intellectual Disabilities (PWIDs). Its purpose is to help users recognise scams by practising with fictional scam messages and learning safer ways to respond.

### Design 6 mobile screens:

**1. Scam Practice Home**
- Title: "Scam Practice"
- Friendly introduction: "Let's learn how to spot scams!"
- Short description of the activity.
- Large "Start Practice" button.
- Friendly online safety illustration.

**2. Scam Scenario**
- Title: "Can You Spot the Scam?"
- Progress indicator: "Scenario 1 of 3"
- Display a fictional suspicious SMS, such as a fake prize notification.
- Show the sender and message in a realistic text message bubble.
- Instruction: "Read the message carefully."

**3. Choose Your Response**
- Title: "What Would You Do?"
- Show 3–4 large answer buttons with simple choices.
- Example: "Click the link", "Reply to the message", "Ignore it and ask someone I trust".
- Include a "Check My Answer" button.

**4. Feedback Screen**
- Show whether the user's answer was safe or unsafe.
- Give a short and simple explanation.
- Include a "Safer Action" section.
- Include a "Safety Tip" section.
- Use encouraging language such as "Good Try!" or "Well Done!"
- Include a "Next Scenario" button.

**5. Next Scenario**
- Similar layout to the first scenario screen.
- Display different fictional scam messages, such as fake delivery notifications or bank impersonation messages.
- Show progress indicators for Scenario 2 of 3 and Scenario 3 of 3.

**6. Practice Results**
- Friendly completion message: "Great Job! You Finished Scam Practice!"
- Show the number of safe answers and answers to improve.
- Display three simple scam safety reminders.
- Include "Practise Again" and "Back to Home" buttons.

### Visual Design Requirements
- Mobile phone interface.
- Large text and buttons.
- Rounded cards and simple icons.
- Simple English with short sentences.
- Clear spacing and uncluttered layouts.
- Use illustrations to make information easier to understand.
- Make safe and unsafe feedback visually distinguishable, without relying on colour.
- Keep all six screens visually consistent.

**Important:** Design specifically for PWIDs. Prioritise simplicity, readability and ease of understanding. Avoid complicated layouts, small text and excessive information. The overall appearance should feel like a friendly educational game rather than a formal test.

Generate all six screens as visual mobile app UI designs, not code.