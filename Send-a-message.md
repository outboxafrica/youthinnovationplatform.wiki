# Description 

Any user class on the platform will be able to send messages to another using the
messaging functionality within the application.

**Priority:** High

## Stimulus/Response Sequences

A verified user will click on the messaging icon when logged in. This will open up a page
that shows the messages received with a feature option to compose a new email.

### Functional Requirements

**REQ-1:** A send button on the compose feature

**REQ-2:** The compose feature should have the following fields. A text box “Type a name” for
including the person to whom one is writing, a subject field and a paragraph text box “Write a
message” where to include the message

**REQ-3:** The “Type a name” text field should auto-complete to enable a user select the right
name on the platform. In this case, it will be the full names of the recipient.

**REQ-4:** Only a signed in user can be able to send messages. Visitors are prohibited.

**REQ-5:** Messages will not moderated for this initial release. They should be set to auto
accept

**REQ-6:** Sending a message should only be allowed for one user and not multiple.

**REQ-7:** A cancel button on the compose window to allow a user cancel sending a message
