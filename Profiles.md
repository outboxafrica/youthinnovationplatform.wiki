# VIEW PROFILE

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


# UPDATE A PROFILE

# Description

When a verified user class visits their profile, they should be able to make edits to the
various fields in order to make changes.

**Priority:** High

## Stimulus/Response Sequences

When a verified user clicks on their profile listing, it should open up with an edit button. When the edit button is clicked, it should turn the fields within the form to be editable.

### Functional requirements
**REQ-1:** The profile page should have an edit button to enable editing form fields

**REQ-2:** The profile page should have a save profile button to enable a user save the edits.