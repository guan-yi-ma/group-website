# UC-04: Supporter Review and Reply (Check With Me app)

**Feature Owner:** Kayne

**Actor:** Chosen trusted supporter

**Goal:** Review only user-approved information and reply in the same support case.

## Preconditions
- The user selected a trusted supporter.
- The user approved the sharing preview and confirmed consent.
- The user sent a help request.

## Main Flow
1. The supporter opens the Reply Inbox and sees unread messages and new help requests.
2. The supporter selects a new help request.
3. The system displays the approved summary and any suspicious message the user approved sharing.
4. The supporter reviews the information and selects "Open Conversation".
5. The supporter writes a clear and reassuring reply.
6. The supporter selects "Send Reply".
7. The system displays "Sending reply..." and prevents duplicate submissions.
8. The system saves the reply and displays "Reply Sent".
9. The user receives the reply in the same conversation.

## Alternative Flow
- **3a.** Original suspicious message not approved → Only the approved summary is shown.
- **3b.** Unauthorised access → The system displays "Access Denied".
- **5a.** Empty reply → "Send Reply" remains disabled.
- **7a.** Reply fails → The written reply is preserved with a retry option.
- **9a.** User sends a follow-up message → The supporter can continue replying in the same conversation.

## Postconditions
- The reply is saved in the original support case.
- Only the user and chosen supporter can access the conversation.
- Unrelated checks and private chat history remain hidden.
