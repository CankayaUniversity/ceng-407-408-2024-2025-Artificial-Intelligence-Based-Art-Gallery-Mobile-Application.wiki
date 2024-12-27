---
title: "[]{#_7xgrlvfc4mbz .anchor}Table of Contents"
---

[**1.1 Purpose**](#purpose) **1**

[**1.2 Scope**](#scope) **2**

[**1.3 Overview of the Document**](#overview-of-the-document) **2**

[**3.1 Architecture Diagram**](#architecture-diagram) **5**

[**3.2 Class Diagram**](#class-diagram) **6**

[**3.3 ER Diagram**](#er-diagram) **7**

[**3.4 System Modeling**](#system-modeling) **7**

> [3.4.1 Sequence Diagram](#sequence-diagram) 7
>
> [3.4.1.1. Authentication and User Account
> Management](#user-settings-and-navigation-1) 7
>
> [3.4.1.2. Notifications Management](#user-settings-and-navigation-1) 9
>
> [3.4.1.3. Search and Profile
> Navigation](#user-settings-and-navigation-1) 11
>
> [3.4.1.4. Home and Profile
> Interaction](#user-settings-and-navigation-1) 13
>
> [3.4.1.5. Creative Content
> Generation](#user-settings-and-navigation-1) 14
>
> [3.4.1.6. Challenges and
> Achievements](#user-settings-and-navigation-1) 17
>
> [3.4.1.7. User Settings and
> Navigation](#user-settings-and-navigation-1) 17
>
> [3.4.1.8. Personal Profile
> Management](#user-settings-and-navigation-1) 19
>
> [3.4.2 Activity Diagram](#activity-diagram) 21
>
> [3.4.2.1. Authentication and User Account
> Management](#user-settings-and-navigation-1) 21
>
> [3.4.2.2. Notifications Management](#user-settings-and-navigation-1)
> 22
>
> [3.4.2.3. Search and Profile
> Navigation](#search-and-profile-navigation-1) 24
>
> [3.4.2.4. Home and Profile
> Interaction](#user-settings-and-navigation-1) 25
>
> [3.4.2.5. Creative Content
> Generation](#user-settings-and-navigation-1) 26
>
> [3.4.2.6. Challenges and
> Achievements](#user-settings-and-navigation-1) 29
>
> [3.4.2.7. User Settings and
> Navigation](#user-settings-and-navigation-1) 29
>
> [3.4.2.8. Personal Profile Management](#personal-profile-management-1)
> 30

1\. Introduction

# 1.1 Purpose

This Software Design Document (SDD) describes the architecture and
system design of a mobile application designed to empower users to
create artistic content using artificial intelligence (AI). The
application transforms user-provided prompts into visually compelling
images and accompanying narratives. This document is intended for
stakeholders, including project managers, developers, and potential
investors, to outline the technical approach, design decisions, and
system functionality. By fostering a clear understanding of the
application\'s structure and features, this document serves as a guide
for successful implementation and future enhancements.

# 1.2 Scope

The mobile application leverages advanced AI models to enable users to
generate unique images and associated stories based on user-provided
textual prompts. Additionally, the application integrates social media
functionalities, allowing users to follow others, view, like, and
comment on artworks. To foster engagement, it offers in-app challenges
that encourage creativity and community interaction.

The primary goals of the project are to:

1.  Create a dynamic platform for sharing, appreciating, and critiquing user-generated content.

2.  Stimulate user creativity through interactive and gamified challenges.

Key objectives and benefits include:

-   Enhanced Creativity: Enable users to express themselves artistically through intuitive AI tools.

-   Community Building: Facilitate a supportive community for art enthusiasts and creators.

-   Engagement and Retention: Promote sustained user interaction through innovative challenges and social features.

This project aims to provide a unique blend of artistic empowerment and
social connectivity, appealing to a broad spectrum of users ranging from
hobbyists to digital art enthusiasts.

# 1.3 Overview of the Document

This document provides a comprehensive design overview for the software
system being developed. It outlines the architecture, design components,
and user interface aspects to ensure clarity and alignment among all
stakeholders. The document is structured as follows:

-   **System Overview:** Provides a high-level description of the system, including its objectives and functionality.

-   **Architecture and Design:** Includes detailed diagrams for architecture, classes, and entity relationships (ER). This section defines how the system components interact with each other and with external systems.

    -   **3.1 Architecture Diagram:** Visual representation of the system's high-level architecture.

    -   **3.2 Class Diagram:** Illustrates the structure and relationships of the system's classes.

    -   **3.3 ER Diagram:** Defines the system's data model, focusing on entities and their relationships.

    -   **3.4 System Modelling:** Includes activity and sequence diagrams to demonstrate the system's behavior and workflows.

-   **User Interface Design:** Describes the visual and interactive aspects of the system, ensuring usability and alignment with user requirements.

This document serves as a blueprint for the development process, guiding
the implementation, testing, and future scalability of the system.

2\. System Overview

The proposed mobile application is a comprehensive platform designed to
merge artistic creativity with social connectivity. By utilizing
advanced artificial intelligence (AI) models, the system enables users
to generate high-quality images and accompanying narratives based on
textual prompts. This innovative functionality forms the core of the
application, providing an accessible medium for users to explore and
express their creativity.

**General Functionality:**

The application integrates key features to provide a seamless and
engaging user experience:

-   AI-Driven Content Generation:

    -   Using advanced AI models, users can transform textual prompts into unique images and narratives, enabling anyone, regardless of artistic skill, to create original content.

-   Social Networking Features:

    -   Users can follow others, view, like, and comment on content, and curate personal galleries to showcase their creations.

-   Interactive Challenges:

    -   The app offers gamified challenges, such as themed contests and time-limited tasks, to inspire creativity and foster community engagement through recognition and rewards.

**Context and Background**

The development of this application is driven by the vision of
transforming simple image generation into the creation of true art.
While other applications focus solely on generating images, this
platform elevates the creative process by also generating a narrative
for each image, thus turning the output into a complete work of art.

The integration of both visual and textual elements sets this project
apart from competitors, offering a unique value proposition: the ability
to create both an image and a story from a single prompt. This
dual-generation approach allows users to craft more meaningful and
expressive art, bridging the gap between visual and literary creativity.

The application also emphasizes sharing and community interaction. Users
can share their artworks, receive feedback, and engage in discussions
about the narratives behind each piece. This fosters a collaborative
environment where users can appreciate and critique each other\'s
creations. By combining AI-driven imagery, narrative creation, and
social features, the app connects users and inspires creativity.

3\. System Architecture

# 3.1 Architecture Diagram

Our project follows the MVVM (Model-View-ViewModel) architectural
pattern, ensuring a clear separation of concerns between the user
interface and business logic. This approach enhances code
maintainability, testability, and scalability, making it well-suited for
complex applications.

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image28.png){width="6.619792213473316in"
height="4.123624234470691in"}

# 3.2 Class Diagram

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image25.png){width="6.267716535433071in"
height="5.263888888888889in"}

# 3.3 ER Diagram

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image4.jpg){width="6.267716535433071in"
height="4.694444444444445in"}

# 3.4 System Modeling

## 3.4.1 Sequence Diagram

### 3.4.1.1. Authentication and User Account Management

Covers Login, Sign-Up, sending and confirming verification codes, and
the confirmation page.

1.  Diagram 1

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image1.jpg){width="5.927083333333333in"
height="3.65625in"}

2.  Diagram 2

## ![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image10.jpg){width="6.267716535433071in" height="6.25in"}

## 

### 3.4.1.2. Notifications Management

Design and functionality of the notifications page.

## 

## ![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image11.jpg){width="6.267716535433071in" height="3.0833333333333335in"}

### 3.4.1.3. Search and Profile Navigation

Covers the search page, search result page, and basic profile
navigation.

## ![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image15.png){width="4.330550087489064in" height="10.04687554680665in"}

## 

### 

### 

### 

### 

### 

### 3.4.1.4. Home and Profile Interaction

Covers the home page, selected item view on the home page, and basic
profile navigation

## 

## ![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image12.png){width="6.267716535433071in" height="8.36111111111111in"}

### 3.4.1.5. Creative Content Generation

Features related to generating artwork and storytelling, including the
artwork result page.

3.  Diagram 1

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image27.png){width="5.520833333333333in"
height="8.197916666666666in"}

4.  Diagram 2

> ![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image3.png){width="4.71875in"
> height="8.020833333333334in"}

## 

## 

### 3.4.1.6. Challenges and Achievements

Design and functionality of the challenge page and the achievements
page.

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image18.png){width="6.267716535433071in"
height="3.6805555555555554in"}

### 3.4.1.7. User Settings and Navigation

Covers the hamburger menu, settings page, and changes password
functionality.

## ![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image20.png){width="6.267716535433071in" height="6.611111111111111in"}

## 

### 3.4.1.8. Personal Profile Management

Features related to the user\'s profile page.

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image7.png){width="5.005208880139983in"
height="10.322916666666666in"}

## 3.4.2 Activity Diagram

### 3.4.2.1. Authentication and User Account Management

Covers Login, Sign-Up, sending and confirming verification codes, and
the confirmation page.

## ![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image6.jpg){width="6.267716535433071in" height="7.027777777777778in"}

## 

### 3.4.2.2. Notifications Management

Design and functionality of the notifications page.

## 

## ![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image16.jpg){width="4.770833333333333in" height="7.510416666666667in"}

### 3.4.2.3. Search and Profile Navigation

Covers the search page, search result page, and basic profile
navigation.

## ![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image8.png){width="3.994792213473316in" height="5.928778433945757in"}

## 

## 

## 

### 3.4.2.4. Home and Profile Interaction

Covers the home page, selected item view on the home page, and basic
profile navigation

## 

## ![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image5.png){width="6.267716535433071in" height="4.708333333333333in"}

### 3.4.2.5. Creative Content Generation

Features related to generating artwork and storytelling, including the
artwork result page.

1.  Diagram 1

> ![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image9.png){width="6.630208880139983in"
> height="6.614583333333333in"}

2.  Diagram 2

> ![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image21.png){width="4.411458880139983in"
> height="6.455184820647419in"}

## 

## 

### 3.4.2.6. Challenges and Achievements

Design and functionality of the challenge page and the achievements
page.

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image2.png){width="6.267716535433071in"
height="2.2222222222222223in"}

## 

### 3.4.2.7. User Settings and Navigation

Covers the hamburger menu, settings page, and changes password
functionality.

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image17.png){width="6.267716535433071in"
height="3.861111111111111in"}

### 3.4.2.8. Personal Profile Management

Features related to the user\'s profile page.

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image19.png){width="6.267716535433071in"
height="7.680555555555555in"}

4\. User Interface Design

In this section we have provided the screenshots of our application user
interface. An interactive form could be found here:
[[https://www.figma.com/proto/bNAy2sTH5T2GsjlaQSplI7/Free-AI-Art-Generator-App-(Community)?node-id=2250-1851&p=f&t=7XOqqQxlv1CI3VyM-0&scaling=min-zoom&content-scaling=fixed&page-id=2250%3A957&starting-point-node-id=2250%3A1851&show-proto-sidebar=1]{.underline}](https://www.figma.com/proto/bNAy2sTH5T2GsjlaQSplI7/Free-AI-Art-Generator-App-(Community)?node-id=2250-1851&p=f&t=7XOqqQxlv1CI3VyM-0&scaling=min-zoom&content-scaling=fixed&page-id=2250%3A957&starting-point-node-id=2250%3A1851&show-proto-sidebar=1)

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image24.png){width="6.267716535433071in"
height="2.7777777777777777in"}

Figure 1 - Login Page

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image26.png){width="6.267716535433071in"
height="2.6944444444444446in"}

Figure 2 - Home and Generate Artwork Pages

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image22.png){width="6.267716535433071in"
height="3.6805555555555554in"}

Figure 3 - Search and Profile Pages

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image14.png){width="6.267716535433071in"
height="3.1666666666666665in"}

Figure 4 - Challenges & Achievements and Hamburger Pages

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image23.png){width="6.09375in"
height="4.78125in"}

Figure 5 - Settings and Change Password Pages

![](vertopal_2edfd6bf0871427d8d1470d841792e31/media/image13.png){width="3.28125in"
height="4.291666666666667in"}

Figure 6 - Notifications Page
