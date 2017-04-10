# CREATE A PROFILE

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


# GENERAL ACCOUNT SETTINGS

## Description

A verified innovator, mentor, community hub manager and investor can change their account settings.

**Priority:** Medium

## Stimulus/Response Sequences

A verified innovator, mentor, community hub manager, program manager or investor will click on their profile picture when logged in. This will show a settings option as a drop-down menu. Clicking the settings will redirect him to a page where he can modify his profile.

### Functional Requirements

**REQ-1:** The settings and sign out should be under the profile picture on the main menu

**REQ-2:** On the settings page, It should open up my profile details in an editable format


# SYSTEM ADMIN USER SETTINGS

# Description 

A system administrator will have all access privileges within the platform. This includes modifying users, modifying listings and modifying industry categories.

**Priority:** Medium

## Stimulus/Response Sequences

A verified system administrator will click on their profile picture when logged in. This will show a settings, admin, and log-out option as a drop-down menu. Clicking the settings will redirect him to a page where he can modify his profile.
Clicking administration should show him the administrative interface with categories of users. This is where he finds users listed, Innovations (Here is a list of innovations), Community hubs (Here is a list of community hubs), Investors (Here is a list of investor organizations), mentors (Here is a list of mentors) and program managers

### Functional Requirements

**REQ-1:** Each listing within a category should have the options to add or change a category listing

**REQ-2:** When editing any listing, the system administrator can change all the fields related to that listing

**REQ-3:** A system admin user role should be created by default

## Admin Dashboard

A verified program manager or system administrator, given that I click the profile icon on the main menu, I should see an additional option of administrator. Clicking this menu item should later take me to the user management page where I can assign permissions and add users
