## Purpose 
This SRS describes the functional and non-functional requirements for the development of a youth innovation platform for youth to present/post their innovations, ideas and bankable projects addressing solutions to key development challenges. This is the first release of the SRS for this platform.

## Document Conventions
No special typographical conventions are used in this software requirements specification (SRS)

## Intended Audience and Reading Suggestions
This document is intended for project managers, business analysts and developers to direct their objectives and purpose of work.

##  Product Scope
The first release of this platform will enable youth innovators post their projects online. It will further allow innovators to search and find the right resources using filters. For the first release, we shall seek to develop a product that enables registration and profiling, search based on filters to return the relevant results as aggregated lists, messaging to enable communication for building of connections, and reporting on user activity.

Great profiling is our biggest priority as it enables innovators create better stories about their projects and be found online.

##  References
N/A

# Overall Description

##  Product Perspective
In Uganda, there isn’t a single platform that maps out the various entrepreneurial ecosystem players while clearly indicating where and how each has built their core competencies.
This product seeks to aggregate all youth entrepreneurial ecosystem players in one location, while matching innovators with the appropriate requirements they need. Given that an innovation moves through various stages of development, the platform seeks to match each innovation with the most appropriate resources for its stage of development.

The platform is expected to evolve over several future releases, ultimately become a platform that uses(....)

##  Product Functions
The product’s first release will focus on the following:
* **User registration and profiling**: ability of various user classes to create profiles on the platform
*  **Search:** this one will be based on filters using entities of interest like persons, organisations, industry and stage of development
* **Messaging:** this will be the best avenue to enable connections on the platform
* **Reporting:** this will be used to track user activity regarding acquisition, activations and engagement

## User Classes and Characteristics
The standard user class is a youth innovator aged 18+ living in Uganda. This user class is usually either at University or done with A level education. They usually keep their ear to the ground and participate in multiple community events. They usually lack insight on what the appropriate resources are depending on the stage of development for their innovation. Profiling is a key challenge as they are not well exposed on how to tell their story. 


Other user classes include the following:

**Mentor:** This is usually an individual aged 27+. Some times they are entrepreneurs themselves or work for large corporate and civic organisations. They love supporting youth entrepreneurs

**Investor:** This one is an individual that works for an investment firm. It is usually one that invests in entrepreneurs solving civic or social problems. They are mainly based out of Nairobi and come to Uganda once in a while to scout potential leads. If in Uganda, they are mainly development organisations.

**Community hub manager:** This is an individual that works at a community hub. They are usually aged 27+ and either have a physical location, or a virtual platform. 

**Community Hub:** These can be physical locations or virtual platforms from which innovators can get the necessary requirements they need to kick-start their startups.These can include incubators, coworking spaces, accelerators and community groups that sometimes discuss online. 

**Program manager:** This is an individual/s that understands the ropes around the entrepreneurship community in Uganda. They are usually aged 28+. This one helps steer the vision for the product.

## Operating Environment
OE-1: The platform will be hosted on Nginx 1.4.6 for webserver, Mysql 14.14 for database, Django 1.9 for the web framework, operating system Ubuntu 14.04.3 LTS. 

OE-2: The initial platform will be hosted on a Google compute engine instance.

OE-3: The youth innovation platform will be accessible on all web browsers.

##  Design and Implementation Constraints

N/A

##  User Documentation
This software requirements specification document will be delivered together with the a design document. These will show the to-be architecture of the website and can be used for reference purposes.

##  Assumptions and Dependencies
N/A


# External Interface Requirements

# User Interfaces

UI-1: Each form field for youth innovators will have sample help text to enable them create good profiles. The text is meant to guide them on how to answer the questions.

UI-2: The web pages will be mobile responsive to enable those using smaller devices interact with the website

UI-3: Keyboard navigation will be enabled for users that prefer using a keyboard alone.


# Hardware Interfaces

No hardware interfaces have been identified

# Software Interfaces
SI-1: Google analytics will be used as the initial reporting interface. It will be customized to track events like account sign-ups, profile creation, website visits, and engagement on messaging.

SI-2: Mandrill will be used to send email verifications to users who open up new accounts. The integration with the youth innovation plan will be done using the Mandrill API.


# Communications Interfaces
CI-1: A logged in and verified user will be able to send email messages to other users on the platform.

CI-1: Email verifications will be sent to visitors that intend to create accounts on the platform



