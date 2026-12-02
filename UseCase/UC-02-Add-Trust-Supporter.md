# UC-02: Add a trusted supporter (Check With Me)

**Actor:** Check With Me user
**Goal:** Add someone the user already trusts so they can ask that person for help checking a suspicious message.
**Preconditions:** The user is signed in. The supporter has a Check With Me account and has given the user their username.

**Main flow:**
1. The user opens Trusted Supporters and selects Add a supporter.
2. The user enters the supporter's username and selects Find supporter.
3. The app shows the matching account's display name and username so the user can check that it belongs to the right person.
4. The user selects Add supporter.
5. The app adds the person to the user's Trusted Supporters list and confirms the addition.

**Alternative flows:**
- 2a. Username not found. The app shows “We couldn't find that username. Check it and try again.” The user can edit the username and search again.
- 3a. Supporter already added. The app shows “This person is already in your Trusted Supporters list” and offers to return to the list.
- 4a. User cancels. The app returns to the list without adding a supporter.

**Postcondition:** The supporter appears on the user's list and is available to select in Help Request and Consent. The user's checks stay private. A supporter receives a summary only when the user selects them and confirms sending that request.


