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








