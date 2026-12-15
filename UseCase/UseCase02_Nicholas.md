# UC-02: Add a trusted supporter (Check With Me)

**Feature:** Trusted Supporter Management. Users can add, view, edit, and remove connections in their own Trusted Supporters list.

**Actor:** A person with intellectual disability who uses Check With Me.
**Goal:** Add someone the user already trusts to their Trusted Supporters list so the person is available for future help requests.
**Preconditions:** The user is signed in to Check With Me. The supporter has completed sign-up, has a profile with a display name and username, and has shared their username with the user.

**Main flow:**
1. The user opens Trusted Supporters and selects Add a supporter.
2. The user types the username their supporter shared into the Supporter’s username field, then selects Find supporter.
3. The app shows the matching account's display name and username so the user can check that it belongs to the right person.
4. The user selects Add supporter.
5. The app returns the user to Trusted Supporters, shows the newly added person in the list, and confirms the addition.

**Alternative flows:**
- 2a. Username not found. The app shows “We couldn't find that username. Check it and try again.” The user can edit the username and search again.
- 2b. Username left blank. If the user selects Find supporter with an empty username field, the app shows “Enter your supporter’s username.” The user can enter the username and select Find supporter again.
- 3a. Supporter already added. The app shows “This person is already in your Trusted Supporters list” and offers to return to the list.
- 4a. User cancels. The app returns to the list without adding a supporter.

**Postcondition:** The supporter appears on the user's Trusted Supporters list and becomes available in UC-03. Adding the connection keeps the user's checks private.

## Related flows for Trusted Supporter Management

The signed-in user starts each flow from their own Trusted Supporters list.

### View trusted supporters

1. The user opens Trusted Supporters.
2. The app shows each linked supporter’s display name, username, and private label if the user has set one. If the list is empty, the app shows an empty state with an Add a supporter action.

### Edit a trusted supporter connection

The user can add, change, or clear an optional private label for each trusted supporter.

1. The user selects Edit on an existing connection.
2. The user adds, changes, or clears the private label and selects Save.
3. The app shows the updated connection in Trusted Supporters. The supporter's account details stay the same.

If the user cancels, the app returns to the list without saving the edit.

### Remove a trusted supporter connection

1. The user selects Remove on an existing connection.
2. The app identifies which supporter will be removed and asks the user to confirm.
3. After confirmation, the app removes the connection from the list. The supporter is no longer available to select for future help requests.

If the user cancels, the connection stays on the list.

## Shared sign-up and profile setup

1. A user or supporter opens **Sign up** and creates a Check With Me account.
2. The app creates a profile with their display name and username. They can use the same account for [UC-01: Suspicious Message Check](usecase01_ZIHAO.md) and UC-02.
3. If the account holder is a professional, they can add a professional label, such as “Psychologist,” and their professional credentials to their profile.
4. The supporter shares their username with the user. The signed-in user can then type it into **Add a supporter** to find the supporter’s account.

## Figma prompts and AI refinement record

### Shared instructions for each Figma prompt

> Create a clickable iPhone 18 wireframe for Check With Me **[CHECK: fidelity and colours]**. Design for people with intellectual disabilities using friendly labels, readable text, and large tap targets. Use fictional accounts. On the first prompt, create **UC-02 · Trusted Supporter Management (Nicholas)** in an empty area of the shared Figma page. Use that new section for each subsequent prompt. Keep prototype links within the section and treat existing team designs as read-only.

### Prompt 1 · Trusted Supporters

> Show the **Trusted Supporters** heading, an **Add a supporter** button, and the list. Each row shows the supporter’s display name, username, optional private label, **Edit**, and **Remove**. Keep **Add a supporter** available in the empty state. After the user adds someone, show the updated list and “Supporter added” **[CHECK: wording]**.

### Prompt 2 · Add a supporter

> Show **Supporter’s username**, **Find supporter**, and **Cancel**. Let the user type the username shown on the fictional supporter’s profile. On a match, show the display name and username together, followed by a separate **Add supporter** button. Adding returns to the updated list. Cancelling returns to the original list.
>
> For a blank field, show “Enter your supporter’s username.” If there is no match, show “We couldn't find that username. Check it and try again.” In both cases, let the user type and retry. For a duplicate, show “This person is already in your Trusted Supporters list” and offer a way back to the list.

### Prompt 3 · Edit private label

> Show the supporter’s name and an optional **Private label** field. Let the user add, change, or clear the label. **Save** returns to the updated list. **Cancel** returns without saving.

### Prompt 4 · Remove supporter

> Show the supporter’s name and ask the user to confirm removal. **Remove supporter** returns to the list with the connection removed. **Cancel** returns with the connection still in the list.

### Shared setup prompt · Sign up

> Create a **Sign up** screen for a new user or supporter. Include fields for a display name and username and a **Create account** action **[CHECK: form labels and sign-up fields]**. Creating the account opens the generated profile.

### Shared setup prompt · Profile

> Show the account holder’s display name and username so the supporter can tell the user their username. Include professional label and credential fields for account holders who are professionals **[CHECK: fields and visibility]**. Keep the professional label distinct from the private label the signed-in user sets in Trusted Supporters.

### AI collaboration record

The use of ChatGPT to draft Figma prompts from UC-02. The first version covered viewing the Trusted Supporters list, searching by username, and adding a supporter.

- **Feature coverage.** I added prompts for editing a private label and confirming removal so the prototype covers all four actions in UC-02.
- **Username lookup.** I added feedback for a blank username, a username with no match, and a supporter who is already on the list so users know what to do next.
- **Four management screens.** I made the account match a state of the search screen and the add confirmation a state of the list.
- **Teacher feedback.** I added **Sign up** and **Profile** prompts to show how a supporter gets the account and username used in UC-02. The profile includes a professional label and credentials where applicable. I also updated **Add a supporter** so the user types the username shown on the supporter’s profile.

