# Description 

Any user class should be requested to create an account using their email address and
password before proceeding

**Priority:** High

## Stimulus/Response Sequences

When a user class indicates that they are interested in joining the platform under a given
role, the user will be directed to an account creation form that asks for the email address
and password

### Functional Requirements

**REQ-0:** The account creation form should include full name(of user),role, email address and password

**REQ-1:** Should the user input an email address that has already been taken, the
system should inform him with a message “The email address is already taken”

**REQ-2:** A user shall conform their password by inputting it twice in the sign up form

**REQ-3:** A user shall activate their account in the youth innovation platform by following a link that shall be embedded in a verification email. The link expires after 24 hours after which a user shall request for a another account activation link
