# UC-02: Add a trusted supporter (Check With Me)

**Feature:** Trusted Supporter Management. Users can add, view, edit, and remove connections in their own Trusted Supporters list.

**Handoff to [UC-03: Help Request and Consent](UseCase03_Gavriil.md):** UC-02 provides the list of linked supporters. UC-03 uses that list when the user chooses a recipient for a specific request and handles drafting, previewing, and sending the request with consent.

**Actor:** A person with intellectual disability who uses Check With Me.
**Goal:** Add someone the user already trusts to their Trusted Supporters list so the person is available for future help requests.
**Preconditions:** The user is signed in to Check With Me. The supporter has created their own Check With Me account and given the user their username.

**Main flow:**
1. The user opens Trusted Supporters and selects Add a supporter.
2. The user enters the supporter's username and selects Find supporter.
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


