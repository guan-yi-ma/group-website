# UC-02: Trusted Supporter Management (Check With Me)

**Feature Owner:** Nicholas Cheok

**Actor:** A person with an intellectual disability (PWID). Supporters can include someone they trust, a volunteer, or a professional psychologist.

**Goal:** Manage a list of people the user trusts and can ask for help.

**Preconditions:** The user is signed in. Adding requires an eligible supporter account and its shared username. Editing and removing require an existing connection.

### View trusted supporters

**Main flow:**
1. The user opens **Trusted Supporters** from **Home** or the shared navigation.
2. The app shows each supporter’s display name, username, and private label if set. The user can add, edit, or remove a connection.

**Alternative flow:**
- 2a. The list is empty → show **Add a supporter**.
- 2b. The list fails to load → show an error and offer **Try again**.

**Postcondition:** The user can view their list and return to Home.

### Add a trusted supporter

**Main flow:**
1. The user selects **Add a supporter**.
2. The user types the shared username and selects **Find supporter**.
3. The app shows the matching display name and username for verification.
4. The user selects **Add supporter**. The app saves the connection, returns to the list, and shows “Supporter added.”

**Alternative flow:**
- 2a. Username is blank, missing from the system, or belongs to an ineligible account → explain the issue and let the user type again.
- 2b. Lookup fails → keep the username and offer **Try again**.
- 3a. Supporter already added → keep one connection and offer a return to the list.
- 4a. Save fails → keep the match visible and offer **Try again** or **Cancel**.

**Postcondition:** The supporter appears on the list and can be selected for a future help request.

### Edit a private supporter label

**Main flow:**
1. The user selects **Edit**. The app shows the supporter’s name and current label.
2. The user chooses **Parents**, **Friend**, **Sibling**, **Spouse**, **Volunteer**, **Colleague**, or **Other (Custom)**. They can type a custom label or select **Clear label**.
3. The user selects **Save** and returns to the updated list.

**Alternative flow:**
- 1a. Details fail to load → offer **Try again** or return to the list.
- 3a. Custom label is blank or spaces only → ask for a label or offer **Clear label**.
- 3b. Save fails → keep the edit in the form for retry.

**Postcondition:** Only the user sees their label. The supporter’s profile stays the same.

### Remove a trusted supporter

**Main flow:**
1. The user selects **Remove**. The app names the supporter and asks for confirmation.
2. The user confirms removal and returns to the updated list.

**Alternative flow:**
- 2a. Removal fails → explain the error and offer **Try again** or **Cancel**.

**Postcondition:** The supporter is removed from the list and future recipient choices.

For add, edit, or removal, **Cancel** returns to the list. Cancelling or a failed change preserves saved connections and labels.

### Shared setup and privacy

Sign-up creates a profile with a display name and unique username. If the username is taken, ask for another. Supporter profiles can show **Volunteer** or **Psychologist**, with professional credentials where applicable. The supporter shares their username with the user.

The integrated prototype shares **Home** and navigation with **Suspicious Message Check** and **Help Request and Consent**. Linking keeps messages, past checks, and personal information private. Supporters receive only what the user explicitly approves and sends.

**Prototype scope:** Figma simulates sign-up, username lookup, and list changes with fictional data. Real accounts, eligibility checks, and saved changes are proposed application functionality.

## Figma AI prompts

### Shared design specification (SCUBA)

Use this specification with each individual screen prompt.

- **Screen.** Create a clickable mobile wireframe for **Check With Me**. Use iPhone 18 Pro as the design reference and **402 × 874 px** as the portrait Figma frame size. Use rounded screen corners, an iOS-style status bar and home indicator, and a consistent Check With Me header.
- **Constraints.** Keep the existing integrated navigation for **Home**, **Chat**, **Support**, **Ask**, **Reply**, and **Practice**. Keep bottom navigation fixed where it appears and allow content to scroll where needed. Start standalone **Usecase02** at **Trusted Supporters**. Provide clear return, cancellation, and recovery paths. Use fictional profiles and consistent sample usernames.
- **User.** Design for persons with intellectual disabilities (PWIDs). Use simple English, short instructions, readable text, large tap targets, high contrast, and familiar icons with clear text labels. Give content enough space to avoid overlap and clutter.
- **Business.** Check With Me helps users respond to suspicious messages. UC-02 lets users manage trusted supporters they may ask for help later.
- **Aesthetic.** Use the existing low-fidelity grayscale style with white backgrounds, black primary buttons, light-grey cards, and rounded buttons, inputs, and containers. Use Inter with bold 28–30 px headings and 17–19 px body text and button labels. Make primary buttons approximately 54–56 px high and keep spacing and alignment consistent.

### Individual screen prompts

**Trusted Supporters**

> Show the heading, **Add a supporter**, then rows with each supporter’s display name, username, private label if set, **Edit**, and **Remove**. Include empty, load error, and add-success states.

**Add a supporter**

> Show the typed username field, **Find supporter**, and **Cancel**. Show the matching name and username before **Add supporter**. Include the blank, no-match, ineligible, duplicate, and retry states from the use case.

**Edit private label**

> Show the supporter’s name, current label, presets, and a field when **Other (Custom)** is selected. Leave room for instructions and error text. Include **Clear label**, **Save**, and **Cancel**. Show an invalid-label state and a retry path for load or save errors.

**Remove supporter**

> Name the supporter and show **Remove supporter** and **Cancel**. Confirming returns to the updated list. Cancelling or a failed removal preserves the connection. Offer **Try again** if removal fails.

**Sign up**

> Show display name and username fields, then **Create account**. Show the taken-username error and open **Profile** after a successful sign-up.

**Profile**

> Show the display name, username, role, and sample professional credentials where applicable. Use the same sample username on **Add a supporter**.

## AI collaboration

**AI tool used:** ChatGPT assisted in drafting Figma AI prompts and reviewing the use case for alignment with the assessment rubrics.

| Initial AI Output | Issue Identified | Student Refinement |
| --- | --- | --- |
| Existing accounts and a lookup screen | Username source and typed entry were unclear | Added sign-up, profiles, and typed lookup after lecturer feedback |
| Free-text label | Common labels required typing | Added presets, a custom field, and **Clear label** |
| Separate match and success screens | Added screens for short states | Kept the match in lookup and success on the list |
| Custom private label field | Text overlapped in the custom-label layout | Revised the layout so the text stays readable |
| Return links within UC-02 | The route back to shared Home needed to be clearer | Improved the shared Home navigation after lecturer feedback |

**Self-check:** Have reviewed the Figma prompts to ensure they matched the use case flows and covered the required features.