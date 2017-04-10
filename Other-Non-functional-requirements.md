# PERFORMANCE REQUIREMENTS

N/A

# SAFETY REQUIREMENTS

There are no liability issues known.

# SECURITY REQUIREMENTS

**SR-1:** All user classes will be required to login before being able to connect and watch other user profiles. This will serve to provide authorization on what services a user is entitled to access.

**SR-2:** Email verification will be enabled to prevent spam users from maliciously created accounts. Users will be required to login using a username and password

**SR-3:** Django CRSF (Cross-site request forgery protection) will be used to prevent malicious programs from carrying out attacks using credentials of our users when logged in

**SR-4:** The youth innovation platform will implement privacy controls to determine what components of a given user profile should be kept private or public.

**SR-5:** The youth innovation platform will have to implement input validation to ensure data integrity. This will ensure that the required data types are input within the appropriate fields.

**SR-6:** The platform will implement session management in order to keep track of sessions between the user and the application.

**SR-7:** Error pages will be developed as placeholders so that they do not expose internal system details that could allow for exploitation

**SR-8:** Event and system logs will be kept and monitored to keep track of any potential threats or support with the tracking of potential problems

# SOFTWARE QUALITY ATTRIBUTES

**SQ-1:** Ease of use will be enabled by having form fields for youth innovators filled with help text. This will improve usability of the youth innovation platform.

**SQ-2:** The youth innovation platform will be available 24/7 as it is hosted on Google Compute engine which is a service that provides high availability and enables it to scale depending on the load.

**SQ-3:** The youth innovation platform will be able to work well on smaller devices as it will be built to be responsive.

**SQ-4:** To improve manageability for the development team, Sentry will be used to track website crashes and errors in order to determine how to quickly respond to faults within the software

**SQ-5:** The development team will also make use of Jenkins for continuous integration in order to enable software problems to be detected early.

**SQ-6:** The youth innovation platform will be accessible on a domain name to enable potential users reach it without having to remember an IP address.

# BUSINESS RULES

**BR-1:** Only system administrators can add, delete or update users

**BR-2:** Only program managers can approve mentor, community hub and investor profiles

**BR-3:** Investors, entrepreneurship hubs and mentors can connect and watch innovators, however, innovators do not have the same privileges with other user classes

# other requirements

OR-1: For security purposes, an HTTPS certificate will have to be secured in future iterations to
encrypt data communications

**Appendix A:** Glossary
<Define all the terms necessary to properly interpret the SRS, including acronyms and
abbreviations. You may wish to build a separate glossary that spans multiple projects or the entire
organization, and just include terms specific to a single project in each SRS.>

**Appendix B:** Analysis Models

<Optionally, include any pertinent analysis models, such as data flow diagrams, class diagrams,
state-transition diagrams, or entity-relationship diagrams.>

**Appendix C:** To Be Determined List

<Collect a numbered list of the TBD (to be determined) references that remain in the SRS so they
can be tracked to closure.>
