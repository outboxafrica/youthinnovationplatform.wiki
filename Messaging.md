# SEND A MESSAGE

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



# READ A MESSAGE

# Description 

Any user class on the platform will be able to read messages received from another verified
user on the platform

**Priority:** High

## Stimulus/Response Sequences

A verified user will click on the messaging icon when logged in. This will open up a page that shows the messages received. Clicking a message should open it up in the same window view just besides the received messages. Similar to web chat apps like Whatsapp or Facebook messenger.

### Functional Requirements

**REQ-1:** A list of messages received in the inbox

**REQ-2:** Read/Unread messages shall be differentiated by bold titles

**REQ-3:** When a received message is opened, the display of messages should be in a conversational thread mode. This means all communication related to the subject should be in one inbox.

**REQ-4:** When a user is reading a message, there must be an option to reply to the message.

**REQ-5:** The Inbox should display the full names of the user (Sender)


# SEND A MESSAGE BUTTON

# Description 

A verified innovator, mentor, community hub manager and investor should be able to view a “Send a message” button on a profile and later use reach out to the party of interest.

**Priority**: Medium

## Stimulus/Response Sequences
An innovator, mentor, investor, program manager or community hub manager whose identity has been verified will be able to view a “Send a message” button on a given profile. Clicking the button should open up a message compose window where one can write a message and send to the profile owner.

### Functional Requirements

**REQ-1:** The Connect button should be on a profile page listing

**REQ-2:** The Send a message button can only be seen by a logged in user whose identity
has been authenticated

**REQ-3:** Clicking the button should show a message compose window without opening a
new window tab or navigating away from profile view.