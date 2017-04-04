[Sign up](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)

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


[Create an innovation profile](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)
# Description
Once a youth innovator has created their account by confirming the email, they are then
redirected to a form in order to complete their profile.

**Priority:** High

## Stimulus/Response Sequences

When a youth innovator clicks the email verification link, they are then redirected to a form
in order to complete their profile

### Functional Requirements
# Profile.Stage 

**_.Options:_** The innovator will choose between options: I have an idea (_Ideation_), I am thinking about target & direction of my idea (_Concepting_),I am working on my idea & have something to show (_Commitment/MVP_), I am testing my business with actual users (_Validating_), I am looking to grow my business (_Scaling_), My business is successful.I need more investors to maintain growth (_Establishing_).

# Profile.Self:

**_.Fullname:_** The youth innovator will include his full names

**_.Gender:_** The youth innovator will include his full names

**_.Age:_** The youth innovator will choose an age range

**_.Mobilecontact:_** The youth innovator will include his mobile

**_.Country:_** The youth innovator will include his country

**_.SummaryExperience:_** The platform will prompt the innovator to summarize and indicate his academic, entrepreneurial and professional experience

**_.Uploadprofilepicture:_** The youth innovator will be required to submit his profile picture

**_.Resume:_** The youth innovator will be required to submit his resume

**_.Links:_** The youth innovator will be required to provide links to twitter, Facebook, LinkedIn, personal website, and blog

**_.Affiliation:_** The youth innovator will be required to indicate the affiliation they choose for the innovation (TBD)

# Profile.Innovation (_Details about your innovation if an idea_)

**_.Idea:_** Indicate the name of your idea

**_.Describe:_** Give a short description of the idea

**_.Sectors:_** Select the sectors within which you operate. The system will present check-boxes with Agriculture, Manufacturing & assembly, Financial services, renewable energy, Education, Health care & services, Infrastructure, Transport, information security. It will also include a paragraph text box with others

**_.Challenges:_** Tell about the problems you are trying to solve

**_.Challengesfaced:_** The system will provide check boxes with the following: I need mentorship, I need office space, I need training on how to run a business, I need technical training, I need funding, I would like to network, I need to build a team. It will also include a text field labelled others.

**_.Upload:_** Upload your current logo

# Profile.Direction (_Details about an innovation looking for target and direction. Include all requirements for Profile.Innovation above_)

**_.TargetCustomers:_** List who your target customers will be

**_.Channels:_** List how you plan to reach the customer

**_.Revenue:_** What are your planned revenue sources.

**_.Costs:_** List your startup costs. This field should validate the input as number

**_.Competitors:_** Who are the competitors you envision

**_.Partners:_** Which partners would you like to work with

**_.Resources:_** List the key resources you need

**_.Activities:_** List activities you need to do really well

# Profile.MVP (_Listing an innovation that has a product to show and no users. It will contain all the requirements for Profile.Direction and the following_)

**.URL:** Share the link to your product website

**_.Picture:_** System requests for a picture upload of product or service

**_.Video:_** System requests for a video upload of product

**_.TestPlan:_** Include details on how you will test the product

**_.Impact:_** Fill in details on how you will measure impact of your first customer test

**_.PassFail:_** List your success metrics. These are the targets you want to achieve during your testing period

# Profile.Testing (_Listing an innovation that is testing an actual product with customers. It will contain all requirements for Profile.Direction_)

**_.URL:-** Share the link to your product website

**_.Picture:_** System requests for a picture upload of product

**_.Video:_** System requests for a video upload of product

**_.ProblemChange:_** Youth innovator will Indicate whether the problem you tried to solve has changed

**_.Reach:_** Youth Innovator will list the learnings on how to reach your customer

**_.TestPlan:_** Youth innovator will list the plan he is currently following to test your product with customers

**_.TestResults:_** Indicate with figures how your tests have performed

**_.Learnings:_** The Youth innovator will share their biggest learnings in the system

# Profile.Growth (_Listing an innovation that seeks to grow. It will contain all the requirements for Profile.Direction_)

**.URL:** Share the link to your product website

**_.Picture:_** System requests for a picture upload of product

**_.Video:_** System requests for a video upload of product

**_.OperatingCosts:_** The system will allow a youth innovator to upload their cash flow statement of your monthly costs

**_.YearlyCosts:_** The system will allow the youth innovator to upload their income statement to the system

**_.Replication:_** List why a competitor cannot replicate you

**_.Milestones:_** List milestones achieved in the last 6 months

**_.Ambition:_** You can list your growth plans for the next 24 months

**_.Risk:_** Input three major things that could go wrong with implementation

**_.Learnings:_** Mention the top 3 learnings when you launched with customers

**_.Team:_** The system will request the innovator to fill in team details if he has other team members. This is a button at the bottom of the profile creation page

**_.Sales:_** Indicate your total sales in last 12 months

**_.Audit:_** Indicate whether you have audited books for the last three years. This is radio buttons with Yes or No

**_.Capital:_** Indicate how much you seek to raise

**_.CapitalType_:** Indicate the type of capital you seek to raise. It will consist of radio buttons that have: Equity,
convertible debt, Grants, Commercial debt (bank), Soft debt (family and friends)

**_.CapitalPlan:_** Breakdown how you plan to use the funds raised

# Profile.Scale (_Listing for innovations that seeks to maintain growth and scale. All requirements in Profile.Growth apply here including the following:_)

**_.CapitalRaised_** Indicate how much capital you have raised since inception

[Create a community hub profile](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)

# Description

A user will express interest in creating a profile for a community hub. This will then require
the user to completely profile a community hub.

**Priority:** High

## Stimulus/Response Sequences

On clicking an email verification link, the user will be redirected to the community hub
profiling page

### Functional Requirements

**Profile.Self:**

**_.Fullname:_** The hub manager will include his full names

**_.Gender:_** The hub manager will include his gender

**_.Emailcontact:_** The hub manager will include his email

**_.Mobilecontact:_** The hub manager will include his mobile

**_.Country:_** The hub manager will include his country

**_.SummaryExperience:_** The platform will prompt the hub manager to indicate a summary of his academic, professional and entrepreneurial experience

**_.Uploadpicture:_** The hub manager will be required to submit his profile picture

**_.Links:_** The hub manager will be required to offer links to twitter, Facebook LinkedIn, personal website, and blog

**Profile.hub:**

**_.Name:_** List the full name of the community hub

**_.Focus:_** Give a description of your community hub

**_.Industry:_** Indicate one or more industries that you work in. The system will present check-boxes with Agriculture, Manufacturing & assembly, Financial services, renewable energy, Education, Health care & services, Infrastructure, Transport, information security. It will also include a paragraph text box with others

**_.Stage:_** Indicate the stage of development where you support innovators. The system will present check-boxes with: Ideation, Concepting, Commitment (Minimum Viable product), Validation (Product-market fit), Scaling (Growth), Establishing (Success and maintaining growth)

**_.Support:_** Indicate the support you offer entrepreneurs. The system will present check boxes consisting of(Mentorship, facilities, financing, Supporting events, incubation/acceleration)

**_.Links:_** Links to the hub’s digital platforms

**_.Portfolio:_** Upload the portfolio of organisations you support. The system will provide a form that has a name text-field, Description text-field and a provision to upload a logo

**_.Logo:_** Include your organisational logo

[Create an Investor Profile](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)

# Description

A user will express interest in setting up an investor profile in order to view innovations.

**_Priority:_** High

## Stimulus/Response Sequences

When a user receives an email verification link and they click it, it should redirect them to
the investor profiling page.

### Functional Requirements

**Profile.Investor** (_Listing an investor profile. All requirements listed in 4.3.3 Profile.Self apply including the following_)

**_.Ticketsize:_** Indicate in figures the range between which you offer funding

**_.Focus:_** Give a description of your investor organisation

**_.Industry:_** Indicate one or more industries that you work in. The system will present check-boxes with Agriculture,
Manufacturing&assembly, Financial services, renewable energy, Education, Health care & services, Infrastructure, Transport, information security. It will also include a paragraph text box with others

**_.Stage:_** Indicate the stage of development where you support innovators. The system will present check-boxes with: Concept stage, Seed stage (finding product-market fit), Venture capital (growth), Private equity (Scaling and expansion)

**_.URL_** What is the website address for your organisation

**_.Portfolio:_** Upload the portfolio of organisations you support. The system will provide a form that has a Name, Description, Amount raised [Optional], Logo, URL

**_.Logo:_** Include your organisational logo


[Create Mentor profile](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)

# Description

A user will express interest in mentoring. This feature is meant to capture his details in
order to enable profiling of a mentor.

**Priority:** High

## Stimulus/Response Sequences

A user will receive an email verification link after creating an account. On clicking the email
verification link, the user will be redirected to a mentor profiling form. After completing registration
and submitting, the system will offer a dialog that the profile has been sent for approval.

### Functional Requirements

**Mentor.Profile**

**_.FullNames:_** System will capture the full names

**_.Gender:-** System will offer a drop-down menu with gender options

**_.Email:_** System will pre-fill this field with the mentor account registration details

**_.Mobile:_** System will capture the mobile number in detail

**_.Country:_** The mentor will indicate his country

**_.SummaryExperience:_** The mentor will offer a summary of their entrepreneurial and professional experience

**_.Core:_** The mentor will list a number of things they are good at

**_.DevelopmentStage:_** The system will offer a list of options to choose from. This indicates at which stage of organisational development the mentor can offer support. These include: Ideation, Concepting, Commitment (Minimum Viable product), Validation (Product-market fit), Scaling (Growth), Establishing (Success and maintaining growth)

**_.Support:_** The system will offer the mentor with a list of options to indicate where he can support the teams. These will be a checklist consisting of [Financial modeling, business modeling, customer development, Legal, sales and marketing, technical support, building a minimum viable product, raising funds, building a board]*. Other (Please specify)

**_.Links:_** The mentor will be required to offer links to twitter, Facebook, LinkedIn, personal website, and blog

**_.UploadPicture:_** The mentor will be required to submit his profile picture

[Create Program manager profile](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)

# Description

A program manager will approve community hub, mentor and investor profiles to ensure
data quality. This feature will enable a system administrator add the program manager to
the platform.

**Priority:** High

## Stimulus/Response Sequences

A program manager requests in-person to be added to the platform by the system
administrator. He is then sent an invitation by email. Once the program manager accepts
the invitation, he is requested to change his password. Thereafter, he is requested to
complete his profile.

### Functional Requirements

**Profile.manager**

**_.FullName:_** The system will request for the full names of a program manager

**_.Gender:_** The system will request for the gender of the program manager using a drop-down menu with two options

**_.Email:_** The system will pre-fill this text field with the email account used to accept the invitation

**_.Mobile:_** The system will request for the mobile contact of the program manager

**_.Country:_** The system will request for the country of residence of the program manager

**_.SummaryExperience:_** The system will request for the professional experience of the program manager

**_.Picture:_** The system will request the program manager to upload a profile picture of themselves.

**_.Links:_** The system will provide a provision for the program manager to input his LinkedIn, Website, Twitter, Facebook and blog

**_.SaveAndPreview:_** The system will provide an option for the program manager to save and preview his profile

**_.Cancel:_** The system will provide an option for the program manager to cancel his profile edits

[View a profile](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)

# Description

Each user class will have the privilege of viewing another’s profile provided that the
information has been made public. This feature lists the attributes that can be viewed on
each profile.

**Priority:** High

## Stimulus/Response Sequences

Any user class with go to “Search for innovations, community hubs, mentors and investors”
on the main menu. He will then be presented with a list of the appropriate results shown as
aggregated lists depending on his search criteria. Each result will have a title/name, a short
description and the associated tag. Clicking on the title will then show the profile of an innovation.

### Functional Requirements

**View.Profile**

**_.Name:_** The system shall display the name of the profile that the user specified

**_.ProfilePicture:_** The system shall display the profile picture of the profile a user specified

**_.Industry:_** The system shall display the industry to which the innovation belongs

**_.WebsitePhoto:_** The system shall display a website URL and/or photo of the product or service as specified by the user

**_.Description:_** The system shall display a simple description
of the result in less than 200 words.

**_.TeamMember:_** The system will display a result of all team members including their titles, roles on the team and summary. This is only possible if the team makes the profile public. This only applies to Innovator and hub profiles.

**_.Details:_** The system will further show other details as captured at profiling depending on the visibility settings. Please refer to functional requirements 4.2 - 4.6

**_.Affiliation:_** The system will show the community hub, mentor or investor to which they are affiliated. This will be indicated by a logo under affiliations

**_.Connect:_** The system will show a Connect button on the profile. Clicking this button while viewing a profile should open up a messaging function to allow communication

**_.Watch:_** The system will display a watch button that will be used to track an innovator.

**_.Edit:_** The system will allow a user class that views their own profile while logged in to have edit options for the various fields.


[Update a profile](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)

# Description

When a verified user class visits their profile, they should be able to make edits to the
various fields in order to make changes.

**Priority:** High

## Stimulus/Response Sequences

When a verified user clicks on their profile listing, it should open up with an edit button. When the edit button is clicked, it should turn the fields within the form to be editable.

### Functional requirements
**REQ-1:** The profile page should have an edit button to enable editing form fields

**REQ-2:** The profile page should have a save profile button to enable a user save the edits.

[Send a message](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)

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


[Read a message](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)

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

[Search](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)

# Description 

A visitor to the platform should be able to browse the platform and view listings. Further to that, there should be provisions to filter the results according to desired outcomes

**Priority:** High

## Stimulus/Response Sequences

When a visitor to the platform clicks on a search field labelled “Browse”, it will return a list of all innovations, community hubs, investors and mentors aggregated by roles on the platform. Clicking on the heading of a listing will open up its profile.

### Functional Requirements

**REQ-1:** The search field should be on the main menu. It should have a magnifying glass and the help text browse

**REQ-2:** A visitor should just click the browse text and receive a listing of all innovations, community hubs, investors and mentors

**REQ-3:** Each listing should have a heading, a small summary, and a tag associated with its role

**REQ-4:** The listing should be aggregated by roles. That is to say Innovations could be listed first, followed by mentors, community hubs and investors.

**REQ-5:** The search page should have filters on the left hand-side so that a visitor can filter by keywords, industry, Stage of development (Ideation, Conception, Commitment, validation,
Scaling, Establishing), Entity type.


[Send a message button](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)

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

[Reporting](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)

# Description

A verified program manager should be able to view reports on platform performance with regards to user accounts created, profiles completed, and messages sent.

**Priority:** Medium

## Stimulus/Response Sequences

A verified program manager will visit the corresponding Google analytics platform. On logging in, they will have the opportunity to view web analytics related to performance.

### Functional Requirements

**REQ-1:** The web analytics should use event tracking to report on user sign-ups

**REQ-2:** A Google web analytics custom variable should be integrated to track profiles
completed

**REQ-3:** A Google web analytics custom variable should be integrated in the platform to
track number of messages sent

**REQ-4:** The Google web analytics platform should be able to provide a list of all users


[Account Settings](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)

# Description

A verified innovator, mentor, community hub manager and investor can change their account settings.

**Priority:** Medium

## Stimulus/Response Sequences

A verified innovator, mentor, community hub manager, program manager or investor will click on their profile picture when logged in. This will show a settings option as a drop-down menu. Clicking the settings will redirect him to a page where he can modify his profile.

### Functional Requirements

**REQ-1:** The settings and sign out should be under the profile picture on the main menu

**REQ-2:** On the settings page, It should open up my profile details in an editable format

# Admin Dashboard

A verified program manager or system administrator, given that I click the profile icon on the main menu, I should see an additional option of administrator. Clicking this menu item should later take me to the user management page where I can assign permissions and add users

[Watch](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)

# Description 

A verified investor, mentor or community hub manager can watch an innovation. Watching an innovation will enable verified investor, mentor or community hub always have the profiles of those they are watching pinned to their home pages.

**Priority:** Low

## Stimulus/Response Sequences
A verified investor, mentor, community hub manager will have the option to see a “Watch button” when logged in and viewing an innovator profile. Clicking the watch button will enable the verified investor, mentor or community hub manager have the profile of the innovator pinned on their home page.

### Functional Requirements

**REQ-1:** The Watch button on an innovation listing should only be visible to a verified investor, mentor, or community hub manager that is interested in following the progress of an innovation

**REQ-2:** The Watch button will only be visible when a verified investor, mentor or community hub manager is viewing an innovation profile

**REQ-3:** An innovation profile under Watch should be pinned on the home page of a verified investor, mentor or community hub manager watching

[System Admin user settings](https://github.com/outboxafrica/youthinnovationplatform/wiki/System-Features_Sidebar)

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














