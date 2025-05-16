# Table of Contents

1. [INTRODUCTION](#1-INTRODUCTION)  
   1.1 [Version Control](#11-version-control)  
   1.2 [Overview](#12-overview)  
   1.3 [Scope](#13-scope)  
   1.4 [Terminology](#14-terminology)  

2. [FEATURES TO BE TESTED](#2-features-to-be-tested)  
   2.1 [Graphical User Interface (GUI)](#21-graphical-user-interface-gui)  

3. [FEATURES NOT TO BE TESTED](#3-features-not-to-be-tested)  
   3.1 [Database (DB)](#31-database-db)  
   3.2 [Artificial Intelligence (AI)](#32-artificial-intelligence-ai)  

4. [ITEM PASS/FAIL CRITERIA](#4-item-passfail-criteria)  
   4.1 [Exit Criteria](#41-exit-criteria)  

5. [REFERENCES](#5-references)  

6. [TEST DESIGN SPECIFICATIONS](#6-test-design-specifications)  
   6.1 [Graphical User Interface (GUI)](#61-graphical-user-interface-gui-1)  

7. [Detailed Test Cases](#7-detailed-test-cases)  
   7.1 [GUI](#71-gui) 

8. [TEST RESULTS](#7-detailed-test-cases)  
   8.1 [Test Results Table](#71-gui)  
   8.2 [Exit Criteria](#71-gui)  
   8.3 [Known Problems](#71-gui)  
   8.4 [Conclusion](#71-gui)
 
---

## 1. INTRODUCTION

### 1.1 Version Control  
| **Version No** | **Description of Changes** | **Date**         |
|-----------------|----------------------------|------------------|
| 1.0             | First Version              | March 28, 2025  |


### 1.2 Overview
This document will be used to test the core functionalities of the application, mainly artificial intelligence (AI), database (DB), and graphical user interface (GUI) related functionalities. 

### 1.3 Scope
This document consists of terminology, features to be tested, features not to be tested, item pass / fail criteria, and detailed test case descriptions in various formats. 

### 1.4 Terminology

| **Acronym** | **Definition** 
|-----------------|----------------------------
| AI           |Artificial Intelligence (AI) is a technology that allows computers and machines to replicate human intelligence.    
| DB           |A database (DB) is a systematically organized collection of data stored electronically, which can include text, numbers, images, videos, and various other file types.  
| GUI           |Graphical User Interface (GUI) is an interface that allows users to interact with electronic devices such as computers, laptops, tablets, and smartphones using graphical elements as per their requirements. 
| Firebase           |Firebase is a set of services that help users to create backend components of an application like user authentication, data storage, sending notifications, serverless functions etc. 
| RPM           |Request per minutes 
| N/A           |Not applicable 
| TPM           |Token per minutes 


---

## 2. FEATURES TO BE TESTED 
This section lists and gives a brief description of all the major features to be tested. The major features are inspected individually in the following subsections. 

### 2.1 Graphical User Interface (GUI) 
In this project's test plan, we tested the GUI by examining individual objects such as buttons and text views. Each test case outlines its purpose, related SRS requirements, priority, estimated time, dependencies, and steps for setup, procedure, and cleanup to ensure comprehensive testing and clear documentation. 


---

## 3. FEATURES NOT TO BE TESTED 

### 3.1 Database (DB) 
The database features, including Firebase and its related tools, will not be explicitly tested. 

#### Cloud Firestore
| **Stored data** | **Network egress** | **Document writes**         | **Document reads**| **Document deletes** |
|-----------------|----------------------------|------------------|------------------|------------------|
| 1 GiB total          | 10 GiB/month              | 20K writes/day   |50K reads/day | 20K deletes/day

<div align="center" ><i>Cloud Firestore usage limits for Spark Plan resource: https://firebase.google.com/pricing </i></div>



#### Cloud Storage
| **GB stored** | **GB downloaded** | **Upload operations**         | **Download operations**| **Multiple buckets per project** |
|-----------------|----------------------------|------------------|------------------|------------------|
| 5 GB          | 1 GB/day              | 20K/day   |50K/day | N/A

<div align="center" ><i>Cloud Storage usage limits for Spark Plan resource: https://firebase.google.com/pricing  </i></div>



#### Authentication
| **Phone Auth - All regions** | **Other Authentication services** | **Monthly active users**         | **Monthly active users - SAML/OIDC**|
|-----------------|----------------------------|------------------|------------------
| N/A          | Yes              | 50k/month   |50/month 

<div align="center" ><i>Authentication usage limits for Spark Plan resource: https://firebase.google.com/pricing  </i></div>


<br>
<br>

### 3.2 Artificial Intelligence (AI) 
The features related to image and story generation will not be explicitly tested.  


| **Model Name** | **Model Version** | **Model Retirement Date**         | **Content Filter**| **Capacity** | **Rate Limit (tokens per minute)** |
|-----------------|----------------------------|------------------|------------------|------------------|------------------|
|      <b>gpt-4     | 0613              | Jun 6, 2025   |Default V2 | 1K TPM | 1000 (RPM) = 6
|      <b>dall-e-3     | 3.0              | Jun 30, 2025   |Default | 1 CU | N/A

<div align="center" ><i> Used models table during Image & Story generation  </i></div>

<br>
<br>

<div align="center">

| **Category** | **User prompts (Input)** | **Model completions (Output)**         |
|-----------------|----------------------------|------------------|
| Violence             | Medium              | Medium  |
| Hate             | Medium              | Medium  |
| Sexual             | Medium              | Medium  |
| Self-harm             | Medium              | Medium  |

</div>

<div align="center" ><i> Default/V2 Content filter restrictions while generating image & story  </i></div>

---

## 4. ITEM PASS/FAIL CRITERIA 
A test case is considered as passed if it performs its expected behavior (executes successfully), and it is considered as failed if the test case causes the application to throw an exception or causes it to crash completely. 

### 4.1 Exit Criteria  
To consider the testing phase as successful, the following conditions should be met:  

- 100% of the test cases are executed 
- 95% of the test cases passed 
- All High and Medium Priority test cases passed 


---

## 5. REFERENCES  
- <i>https://github.com/CankayaUniversity/ceng-407-408-2024-2025-Artificial-Intelligence-Based-Art-Gallery-Mobile-Application/wiki/Software-Requirements-Specification</i> 

- <i>https://github.com/CankayaUniversity/ceng-407-408-2024-2025-Artificial-Intelligence-Based-Art-Gallery-Mobile-Application/wiki/Software-Design-Description </i> 

---

## 6. TEST DESIGN SPECIFICATIONS
### 6.1 Graphical User Interface (GUI)
#### 6.1.1 Sub features to be tested
##### 6.1.1.1 Login Button (GUI.LG.BTN)
User can log-in the user into the application. 
##### 6.1.1.2 Forgot Password Button (GUI.FP.BTN)
User can reset his/her password  
##### 6.1.1.3 Sign Up (GUI.SU)
User can create a new account 
##### 6.1.1.4 Like an Artwork (GUI.LAA)
User can like an artwork post  
##### 6.1.1.5 Share an Artwork (GUI.SAA)
User can share the artwork with third party application  
##### 6.1.1.6 Filter Post (GUI.FP)
User can filter (sort) the posts 
##### 6.1.1.7 Comment (GUI.CMT)
Allows the users to post comment(s) on artworks.  
##### 6.1.1.8 Visit Another User's Profile (GUI.UVP)
The user visits by clicking on the profile picture in the Posts or visits by clicking on the results.  
##### 6.1.1.9 Follow Another User (GUI.FAU)
Allows the users to follow another user. 
##### 6.1.1.10 Homepage Navigation (GUI.HPN)
Allows the users to navigate between the pages. 
##### 6.1.1.11 Complete Achievements (GUI.CMPA)
User can complete designated achievements by fulfilling the specified conditions 
##### 6.1.1.12 More Options (GUI.MOROPT)
Allow the users to change the settings of the application.  
##### 6.1.1.13 Search Users (GUI.SRCH.PG.01)
User can search users to searchbar. 
##### 6.1.1.14 Search Artworks (GUI.SRCH.PG.02)
User can search artworks by inputting tagname 
##### 6.1.1.15 Visit Another User’s Profile (GUI.SRCH.PG.03)
User can view another user’s profile. 
##### 6.1.1.16 Inspect Artwork (GUI.SRCH.PG.04)
User views selected artwork in detail 
##### 6.1.1.17 View Notifications and Visit Profiles (GUI.NOT.PG.01, GUI.NOT.PG.02) 
Users can view notifications about who liked, commented, and users who followed, etc. Additionally, they can navigate to other user’s profiles  
##### 6.1.1.18 View Challenges (GUI.CH.ACH.PG.01) 
Users view challenges and see completed or not completed challenges. 
##### 6.1.1.19 View Achievements (GUI.CH.ACH.PG.02) 
Users view achievements and they can observe progress of those achievements. 
##### 6.1.1.20 Change Profile Picture and Username (GUI.OP) 
Allows the user to change his/her profile picture and/or username. 
##### 6.1.1.21 See Followers’ List (GUI.FLL) 
Allows the user to see his/her followers’ list. 
##### 6.1.1.22 See Follows’ List (GUI.FOL) 
Allows the user to see his/her follows’ list.  
##### 6.1.1.23 Sign Out (GUI.SGNO) 
Allows the user to sign out of his/her account.  
##### 6.1.1.24 Update Challenges & Track Challange Progress (GUI.SGNO) 
Allows the user to track his/her challenge progress and the periodically updated challenges.  
##### 6.1.1.25 Change Password Button (GUI.CHNG.PWD.BTN) 
User can change the account password 
##### 6.1.1.26 Change Theme Button (GUI.CHNG.THM.BTN) 
User can change the theme  
##### 6.1.1.27 Search Artwork Button (GUI.SRCH.ART.BTN) 
User can search an artwork, or a user account based on a query. 
##### 6.1.1.28 Prompt Text Box (GUI.PRMT.TB) 
User can enter prompt to specify the image content. If the prompt exceeds the allowed character range stops to show the rest of the prompt. 
##### 6.1.1.29 Negative Prompt Text Box (GUI.NGT.PRMT.TB) 
User can enter negative prompt on to indicate that the image doesn’t contains the given prompt properties. 
##### 6.1.1.30 Preset Styles Buttons (GUI.PSTL.BTN) 
User can choose any of the predefined style options. So that the image will be created based on that style 
##### 6.1.1.31 Add Story Switch (GUI.STRY.SWT) 
User can select switch to generate story which describes the generated image  
##### 6.1.1.32 Generate Image Button (GUI.GEN.IMG.BTN) 
User should click the button to create the image and if story switch is enabled creates a story of that image   
##### 6.1.1.33 Image View (GUI.IMG.VW) 
User must see an image related to the given prompt and other configuration options (negative prompt, style option) 

##### 6.1.1.34 Download Image Button (GUI.DL.IMG.BTN) 
User can download the image showed in Image View on their local storage  
##### 6.1.1.35 Story Content Text View (GUI.STRY.CNT.TW) 
User should observe the result of the image story text 
##### 6.1.1.36 Share Radio Button (GUI.SHR.RB) 
Set the image shows property as public so that anyone can see the generated artwork or set private so that only followers can see the artwork. 
##### 6.1.1.37 Tag Display Text View (GUI.TAG.DSPLY.TW) 
User can see the unique tag for that
##### 6.1.1.38 Share Button (GUI.SHR.BTN) 
User can share the artwork to the third-party applications. 
##### 6.1.1.39 Send Button (GUI.SND.BTN) 
User can save the generated artwork to her/his profile 
##### 6.1.1.40. Image Generation Mode (GUI.IMG.GEN.SWT) 
User can select the Image Generation Mode switch to generate an image from a story generated according to his/her prompt. 



---



# 6. TEST DESIGN SPECIFICATIONS
## 6.1 Graphical User Interface (GUI)

<div align="center">

| TC ID | Requirements | Priority | Scenario Description |
| --- | --- | --- | --- |
| GUI.LG.01 | R1 | H | The previously registered user logs into the application by entering the correct and valid email and password. |
| GUI.LG.02 | R1 | H | The previously registered user logs into the application by entering the correct and valid email and incorrect or invalid password. |
| GUI.LG.03 | R1 | H | The previously registered user logs into the application by entering the incorrect or invalid email and correct and valid password. |
| GUI.LG.04 | R1 | H | The unregistered user tries to log in to the application by filling in the required fields. |
| GUI.FP.01 | R2 | M | Enter an email signed up in the application. |
| GUI.FP.02 | R2 | M | Enter an email that is not signed up in the app. |
| GUI.SU.01 | R3 | H | Enter a valid email and invalid password (it's not long enough, it's too long, it doesn't contain the different characters it should.) |
| GUI.SU.02 | R3 | H | Enter a invalid email (not in email format) and valid password. |
| GUI.SU.03 | R3 | H | Enter username, including capital letters. |
| GUI.SU.04 | R3 | H | Enter a username that is already signed up with the app. |
| GUI.LG.01 | R1 | H | The previously registered user logs into the application by entering the correct and valid email and password. |
| GUI.LG.02 | R1 | H | The previously registered user logs into the application by entering the correct and valid email and incorrect or invalid password. |
| GUI.LG.03 | R1 | H | The previously registered user logs into the application by entering the incorrect or invalid email and correct and valid password. |
| GUI.LG.04 | R1 | H | The unregistered user tries to log in to the application by filling in the required fields. |
| GUI.FP.01 | R2 | M | Enter an email signed up in the application. |
| GUI.FP.02 | R2 | M | Enter an email that is not signed up in the app. |
| GUI.SU.01 | R3 | H | Enter a valid email and invalid password (it's not long enough, it's too long, it doesn't contain the different characters it should.) |
| GUI.SU.02 | R3 | H | Enter a invalid email (not in email format) and valid password. |
| GUI.SU.03 | R3 | H | Enter username, including capital letters. |
| GUI.SU.04 | R3 | H | Enter a username that is already signed up with the app. |
| GUI.SU.05 | R3 | H | Enter an email that is already registered with the app. |
| GUI.SU.06 | R3 | H | Enter all input fields as valid. |
| GUI.SU.07 | R3 | H | Password and Confirm Password fields do not match |
| GUI.LAA.01 | R4 | L | Click on the like button of a post. |
| GUI.LAA.02 | R4 | L | Click on the like button of a post to remove the like. |
| GUI.SAA.01 | R5 | L | Click on the share button of a post the action is completed successfully |
| GUI.SAA.02 | R5 | L | You clicked on the share button of a post and the action was not completed successfully. |
| GUI.FP.01 | R6 | L | Don't select one of the filter options. |
| GUI.FP.02 | R6 | L | Select one of the filter options. |
| GUI.CMT.01 | R7 | H | The user writes a comment without exceeding the character limit and clicks the comment button. |
| GUI.CMT.02 | R7 | M | If the user tries to make an empty comment, it warns that there will be no empty comments. |
| GUI.CMT.03 | R7 | M | If the user writes the comment and exits without clicking the button, the comment is not saved. |
| GUI.CMT.04 | R7 | H | If the user's comment exceeds the 2000-character limit, it gives a warning message. |
| GUI.UVP.01 | R8 | H | User visits by clicking on the profile picture in the posts |
| GUI.UVP.02 | R8 | H | User visits by clicking on the search results. |
| GUI.UVP.03 | R8 | M | If the user's internet connection is interrupted, they will receive an error saying there is no internet connection when they click on the profile picture. |
| GUI.UVP.04 | R8 | L | If the user's internet connection is interrupted, when the user searches for a place to visit, there will be no results to visit. |
| GUI.FAU.01 | R9 | H | If the user clicks the follow button once, they follow. |
| GUI.FAU.02 | R9 | M | If the user clicks the follow button more than once, it changes according to the number of clicks. If the user clicks the follow button evenly, they follow the user. If the user clicks the follow button oddly, they follow the user. |
| GUI.HPN.01 | R10 | H | The user can go to other pages by clicking on the icons in the bottom and top bars. |
| GUI.HPN.02 | R10 | H | If the user goes from one page to another and comes back, they will see the refreshed version, not the old version. |
| GUI.CMPA | R11 | H | The user's status on the assigned achievements is tracked and if they complete one, it appears as completed. |
| GUI.MOROPT.01 | R12 | H | On this page, the user sees various settings and the sign up section. When he clicks, he sets that setting. |
| GUI.MOROPT.02 | R12 | M | If the user does not have an internet connection when he clicks on one of these settings or if the change process fails, the setting will not change and he will receive an error message. |
| GUI.SRCH.PG.01 | R13 | H | The system allows the users to search by username or tag name of the artwork. |
| GUI.SRCH.PG.02 | R13 | H | The system lets the user enter an input for searching artworks. Database looks for the matching tagnames with input and brings them to the page. |
| GUI.SRCH.PG.03 | R8, R20 | M | The system lets the user click onto other users' profiles and navigates to their profile pages. |
| GUI.SRCH.PG.04 | R14 | M | The system lets the user click onto artworks and views artwork in detail. The systems enlarges the artwork and shows the number of likes, comments and who shared the artwork. |
| GUI.NOT.PG.01 | R15 | M | The system lets the user views the notifications on notification page. |
| GUI.NOT.PG.02 | R8,13 | L | The system lets the user visit other people's profiles by clicking on their profile images. |
| GUI.CH.ACH.PG.01 | R17 | H | The system lets the user to observe challenges, and user can see whether or not the challenges are completed. |
| GUI.CH.ACH.PG.02 | R18 | H | The system lets the user to observe achievements and their current situation whether or not which ones are completed. |
| GUI.CHNG.PWD.BTN.01 | R25 | M | User can change the password with a valid new password |
| GUI.CHNG.PWD.BTN.02 | R25 | M | User can't change the password with a not valid new password |
| GUI.CHNG.THM.BTN | R26 | L | User can switch the existing theme between light or dark modes |
| GUI.SRCH.ART.BTN.01 | R32 | H | User can search a user account |
| GUI.OP.01 | R23 | M | The user sees his/her own artworks. |
| GUI.OP.02 | R20 | M | The system lets the user update his/her profile picture from the device's gallery. |
| GUI.OP.03 | R20 | M | The system lets the user update his/her profile picture from the device's camera. |
| GUI.OP.04 | R20 | M | The system lets the user update his/her username. |
| GUI.FLL | R21 | M | The system lets the user see his/her followers' list. |
| GUI.FOL | R21 | M | The system lets the user see his/her follows' list. |
| GUI.SGNO | R24 | M | The user logs out of his/her account. |
| GUI.CHAL.01 | R19 | L | The system lets the user to see his/her challenge progress. |
| GUI.CHAL.02 | R19 | L | The system updates the user's challenge progress. |
| GUI.CHAL.03 | R19 | L | The system periodically updates the current challenges. |
| GUI.COM | R22 | M | The system lets the user see the comments that are made on a related artwork. |
| GUI.SRCH.ART.BTN.02 | R32 | H | User can search an artwork |
| GUI.PRMT.TB.01 | R28 | M | Enter a valid prompt do not exceeds 300 characters |
| GUI.PRMT.TB.02 | R28 | M | Enter a valid prompt exceeds 300 characters |
| GUI.PRMT.TB.03 | R28 | M | Do not enter any prompt |
| GUI.NGT.PRMT.TB.01 | R28 | L | Enter a valid prompt do not exceeds 300 characters |
| GUI.NGT.PRMT.TB.02 | R28 | L | Enter a valid prompt exceeds 300 characters |
| GUI.NGT.PRMT.TB.03 | R28 | L | Do not enter any prompt |
| GUI.PSTL.BTN.01 | R28 | L | Choose any of the style option |
| GUI.PSTL.BTN.02 | R28 | L | Don't choose any style option |
| GUI.STRY.SWT.01 | R29 | L | Enable switch to add story |
| GUI.STRY.SWT.02 | R29 | L | Disable switch to not add story |
| GUI.GEN.IMG.BTN | R28 | L | Click generate button to create an image and optional a story based on story switch status |
| GUI.IMG.VW.01 | R28 | M | Shows the generated image picture |
| GUI.IMG.VW.02 | R28 | M | Don't shows the generated image picture |
| GUI.DL.IMG.BTN | R30 | L | Download the image showed on Image View |
| GUI.STRY.CNT.TW.01 | R29 | H | Shows the generated image story |
| GUI.STRY.CNT.TW.02 | R29 | H | Don't shows the generated image story |
| GUI.SHR.RB.01 | R28,R29 | M | Shows the artwork to all users |
| GUI.SHR.RB.02 | R28,R29 | M | Shows the artwork to only followers |
| GUI.TAG.DSPLY.TW | R28,R29 | L | Shows the artwork unique tag generated by the system |
| GUI.SHR.BTN | R28,R29 | L | Shares the artwork generated |
| GUI.SND.BTN | R28,R29,R31 | L | Save the artwork both to the his/her profile page and the firebase. |
| GUI.IMG.GEN.SWT  | R33 | H | Generate an image from a story generated according to his/her prompt.  |
</div>




# 7. Detailed Test Cases

## 7.1 GUI

### GUI.LG.01
<div align="center">

| Field | Details |
|-------|---------|
| **TC_ID** | GUI.LG.01 |
| **Purpose** | Logs the user into the application |
| **Requirements** | R1 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | - The application must open successfully and display the Login page<br>- The user must already have an account in the application |
| **Setup** | Wait for Firebase to find and match the user |
| **Procedure** | [A01] Go to Login page<br>[A02] Fill in the email and password input fields correctly<br>[V01] Observe that the application has successfully logged in and redirected to the Home page |
| **Cleanup** | - |

</div>

### GUI.LG.02

<div align="center">

| Field | Details |
|-------|---------|
| **TC_ID** | GUI.LG.02 |
| **Purpose** | Blocking login with wrong password |
| **Requirements** | R1 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | - The application must open successfully and display the Login page<br>- The user must already have an account in the application |
| **Setup** | Wait for Firebase to find and match the user |
| **Procedure** | [A01] Go to Login page<br>[A02] Fill in the email field correctly and password field incorrectly<br>[V01] Observe that the app shows the 'email or password is incorrect' pop-up message |
| **Cleanup** | - |

</div>

### GUI.LG.03

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.LG.03 |
| **Purpose** | Blocking login with wrong email |
| **Requirements** | R1 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | - The application must open successfully and display the Login page<br>- The user must already have an account in the application |
| **Setup** | Wait for Firebase to find and match the user |
| **Procedure** | [A01] Go to Login page<br>[A02] Fill in the email field incorrectly and password field correctly<br>[V01] Observe that the app shows the 'email or password is incorrect' pop-up message |
| **Cleanup** | - |

</div>

### GUI.LG.04

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.LG.04 |
| **Purpose** | Notifying unregistered users |
| **Requirements** | R1 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The application must open successfully and display the Login page |
| **Setup** | Wait for Firebase to find and match the user |
| **Procedure** | [A01] Go to Login page<br>[A02] Fill in the required fields with an email that is not previously registered<br>[V01] Observe that the app shows a pop-up message saying 'no such user is registered' |
| **Cleanup** | - |

</div>

### GUI.FP.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.FP.01 |
| **Purpose** | Users can change their passwords if they forget them |
| **Requirements** | R2 |
| **Priority** | Medium |
| **Estimated Time Needed** | 1 minute |
| **Dependency** | - The application must open successfully and display the Login page<br>- The user must already have an account in the application<br>- Firebase database's mail sending service must be running |
| **Setup** | - Wait for Firebase to find and match the user<br>- Wait for Firebase to send email |
| **Procedure** | [A01] Go to Login page<br>[A02] Click on the Forgot Password button<br>[V01] Observe that the application redirects to the Forgot Password page<br>[A03] Enter an email registered with the application into the Email input field<br>[V02] Observe the pop-up message regarding the mail being sent<br>[A04] Go to your email and click on the link you received<br>[V03] Observe that the web page opens with the fields required to set a new password<br>[A05] Fill in the required fields to set your new password and confirm it<br>[V04] Observe the pop-up message Your password has been changed successfully<br>[A06] Go back to the app and log in with your new password<br>[V05] Go back to the app and log in with your new password |
| **Cleanup** | - |

</div>

### GUI.FP.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.FP.02 |
| **Purpose** | Notification that an unregistered user cannot attempt to change their password |
| **Requirements** | R2 |
| **Priority** | Medium |
| **Estimated Time Needed** | 30 seconds |
| **Dependency** | The application must open successfully and display the Login page |
| **Setup** | Wait for Firebase to find and match the user |
| **Procedure** | [A01] Go to Login page<br>[A02] Click on the Forgot Password button<br>[V01] Observe that the application redirects to the Forgot Password page<br>[A03] Enter an email that is not registered with the application in the Email input field<br>[V02] Observe the pop-up message "A user is not registered with this email address." |
| **Cleanup** | - |

</div>

### GUI.SU.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SU.01 |
| **Purpose** | Blocking attempts to register with incorrect password format |
| **Requirements** | R3 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The application must open successfully and display the Sign Up page |
| **Setup** | Collect the username, name, surname, email, password and confirm password |
| **Procedure** | [A01] Go to Sign Up page<br>[A02] Fill in the required input fields<br>[A03] Fill in the password input field in the wrong format (Ex. Less than 6 characters) and click the sign up button<br>[V01] Observe the pop-up message regarding the incorrect password format |
| **Cleanup** | - |

</div>

### GUI.SU.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SU.02 |
| **Purpose** | Blocking attempts to register with invalid email format |
| **Requirements** | R3 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The application must open successfully and display the Sign Up page |
| **Setup** | Collect the username, name, surname, email, password and confirm password |
| **Procedure** | [A01] Go to Sign Up page<br>[A02] Fill in the required input fields<br>[A03] Fill in the email input field in the wrong format and click the sign up button<br>[V01] Observe the pop-up message regarding the invalid email format |
| **Cleanup** | - |

</div>

### GUI.SU.03

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SU.03 |
| **Purpose** | Blocking attempts to register with incorrect username format |
| **Requirements** | R3 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The application must open successfully and display the Sign Up page |
| **Setup** | Collect the username, name, surname, email, password and confirm password |
| **Procedure** | [A01] Go to Sign Up page<br>[A02] Fill in the required input fields<br>[A03] Fill in the username input field in the wrong format (including uppercase letters) and click the sign up button<br>[V01] Observe the pop-up message regarding the incorrect username format |
| **Cleanup** | - |

</div>

### GUI.SU.04

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SU.04 |
| **Purpose** | Preventing registration with a username that is already registered to the application |
| **Requirements** | R3 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The application must open successfully and display the Sign Up page |
| **Setup** | Collect the username, name, surname, email, password and confirm password |
| **Procedure** | [A01] Go to Sign Up page<br>[A02] Fill in the required input fields<br>[A03] Enter a username that is already registered to the application in the username input field and click the sign up button<br>[V01] Observe the pop-up message that such a username is already in use |
| **Cleanup** | - |

</div>

### GUI.SU.05

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SU.05 |
| **Purpose** | Preventing registration with a email that is already registered to the application |
| **Requirements** | R3 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The application must open successfully and display the Sign Up page |
| **Setup** | Collect the username, name, surname, email, password and confirm password |
| **Procedure** | [A01] Go to Sign Up page<br>[A02] Fill in the required input fields<br>[A03] Enter a email that is already registered to the application in the email input field and click the sign up button<br>[V01] Observe the pop-up message that such a email is already registered |
| **Cleanup** | - |

</div>

### GUI.SU.06

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SU.06 |
| **Purpose** | New users can register to the application |
| **Requirements** | R3 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The application must open successfully and display the Sign Up page |
| **Setup** | Collect the username, name, surname, email, password and confirm password |
| **Procedure** | [A01] Go to Sign Up page<br>[A02] Fill in the required input fields correctly, valid and click the sign-up button<br>[V01] Observe the pop-up message "Signed up successfully" and the application redirects to the Login page |
| **Cleanup** | - |

</div>

### GUI.SU.07

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SU.07 |
| **Purpose** | Warning the user if the Password and Confirm Password fields do not match |
| **Requirements** | R3 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The application must open successfully and display the Sign Up page |
| **Setup** | Collect the username, name, surname, email, password and confirm password |
| **Procedure** | [A01] Go to Sign Up page<br>[A02] Fill in the required input fields<br>[A03] Enter different entries in the Password and Confirm Password fields and click the sign up button<br>[V01] Observe that the application displays the pop-up message Password and Confirm Password fields do not match |
| **Cleanup** | - |

</div>

### GUI.LAA.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.LAA.01 |
| **Purpose** | Like a post |
| **Requirements** | R4 |
| **Priority** | Low |
| **Estimated Time Needed** | 3 seconds |
| **Dependency** | The application must open successfully and display the Home page |
| **Setup** | Loads the posts |
| **Procedure** | [A01] Go to Home page<br>[A02] Click the heart-shaped like button on a post that hasn't been liked before<br>[V01] Observe that the heart-shaped button is red<br>[A03] Go to my profile page and click on the heart button under your profile picture<br>[V02] Observe that the post you just liked is displayed here |
| **Cleanup** | - |

</div>

### GUI.LAA.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.LAA.02 |
| **Purpose** | Unlike a post |
| **Requirements** | R4 |
| **Priority** | Low |
| **Estimated Time Needed** | 3 seconds |
| **Dependency** | The application must open successfully and display the Home page |
| **Setup** | Loads the posts |
| **Procedure** | [A01] Go to Home page<br>[A02] Click on the heart button on a post that has already been liked (where the heart shaped button is red)<br>[V01] Observe that the heart-shaped button is white |
| **Cleanup** | - |

</div>

### GUI.SAA.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SAA.01 |
| **Purpose** | Share a post succesfully |
| **Requirements** | R5 |
| **Priority** | Low |
| **Estimated Time Needed** | 1 minutes |
| **Dependency** | The application must open successfully and display the Home page.<br>The external service to be shared must be running |
| **Setup** | Loads the posts |
| **Procedure** | [A01] Go to Home page<br>[A02] Click on the share button of the post you want to share<br>[A03] Select one of the third-party services that appear on the screen<br>[A04] Fulfill the requirements of the third-party service in order for sharing to take place<br>[V01] Observe the post you shared on the service you shared it from |
| **Cleanup** | - |

</div>

### GUI.SAA.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SAA.02 |
| **Purpose** | Notifying the user if sharing the post fails |
| **Requirements** | R5 |
| **Priority** | Low |
| **Estimated Time Needed** | 1 minutes |
| **Dependency** | The application must open successfully and display the Home page |
| **Setup** | Loads the posts |
| **Procedure** | [A01] Go to Home page<br>[A02] Click on the share button of the post you want to share<br>[A03] Select one of the third-party services that appear on the screen<br>[V01] Observe the pop-up message in the app that says Something went wrong and sharing couldn't be done if an error occurs |
| **Cleanup** | - |

</div>

### GUI.FP.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.FP.01 |
| **Purpose** | Default filter option |
| **Requirements** | R6 |
| **Priority** | Low |
| **Estimated Time Needed** | 3 seconds |
| **Dependency** | The application must open successfully and display the Home and Search page |
| **Setup** | Loads the posts |
| **Procedure** | [A01] Go to Home page<br>[V01] Observe that the posts are sorted from the last uploaded to the first uploaded<br>[A02] Go to Search page<br>[V02] Observe that the posts are sorted from the last uploaded to the first uploaded |
| **Cleanup** | - |

</div>

### GUI.FP.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.FP.02 |
| **Purpose** | Notification that an unregistered user cannot attempt to change their password. |
| **Requirements** | R2 |
| **Priority** | Medium |
| **Estimated Time Needed** | 30 seconds |
| **Dependency** | The application must open successfully and display the Login page. |
| **Setup** | Wait for Firebase to find and match the user. |
| **Procedure** | [A01] Go to Login page<br>[A02] Click on the Forgot Password button<br>[V01] Observe that the application redirects to the Forgot Password page.<br>[A03] Enter an email that is not registered with the application in the Email input field.<br>[V02] Observe the pop-up message "A user is not registered with this email address." |
| **Cleanup** | - |

</div>

### GUI.SU.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SU.01 |
| **Purpose** | Blocking attempts to register with incorrect password format |
| **Requirements** | R3 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The application must open successfully and display the Sign Up page. |
| **Setup** | Collect the username, name, surname, email, password and confirm password. |
| **Procedure** | [A01] Go to Sign Up page<br>[A02] Fill in the required input fields<br>[A03] Fill in the password input field in the wrong format (Ex. Less than 6 characters) and click the sign up button.<br>[V01] Observe the pop-up message regarding the incorrect password format. |
| **Cleanup** | - |

</div>

### GUI.SU.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SU.02 |
| **Purpose** | Blocking attempts to register with invalid email format |
| **Requirements** | R3 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The application must open successfully and display the Sign Up page. |
| **Setup** | Collect the username, name, surname, email, password and confirm password. |
| **Procedure** | [A01] Go to Sign Up page<br>[A02] Fill in the required input fields<br>[A03] Fill in the email input field in the wrong format and click the sign up button.<br>[V01] Observe the pop-up message regarding the invalid email format. |
| **Cleanup** | - |

</div>

### GUI.SU.03

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SU.03 |
| **Purpose** | Blocking attempts to register with incorrect username format |
| **Requirements** | R3 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The application must open successfully and display the Sign Up page. |
| **Setup** | Collect the username, name, surname, email, password and confirm password. |
| **Procedure** | [A01] Go to Sign Up page<br>[A02] Fill in the required input fields<br>[A03] Fill in the username input field in the wrong format (including uppercase letters) and click the sign up button.<br>[V01] Observe the pop-up message regarding the incorrect username format. |
| **Cleanup** | - |

</div>

### GUI.SU.04

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SU.04 |
| **Purpose** | Preventing registration with a username that is already registered to the application. |
| **Requirements** | R3 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The application must open successfully and display the Sign Up page. |
| **Setup** | Collect the username, name, surname, email, password and confirm password. |
| **Procedure** | [A01] Go to Sign Up page<br>[A02] Fill in the required input fields<br>[A03] Enter a username that is already registered to the application in the username input field and click the sign up button.<br>[V01] Observe the pop-up message that such a username is already in use. |
| **Cleanup** | - |

</div>

### GUI.SU.05

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SU.05 |
| **Purpose** | Preventing registration with an email that is already registered to the application. |
| **Requirements** | R3 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The application must open successfully and display the Sign Up page. |
| **Setup** | Collect the username, name, surname, email, password and confirm password. |
| **Procedure** | [A01] Go to Sign Up page<br>[A02] Fill in the required input fields<br>[A03] Enter an email that is already registered to the application in the email input field and click the sign up button.<br>[V01] Observe the pop-up message that such an email is already registered. |
| **Cleanup** | - |

</div>

### GUI.SU.06

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SU.06 |
| **Purpose** | New users can register to the application. |
| **Requirements** | R3 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The application must open successfully and display the Sign Up page. |
| **Setup** | Collect the username, name, surname, email, password and confirm password. |
| **Procedure** | [A01] Go to Sign Up page<br>[A02] Fill in the required input fields correctly, valid and click the sign-up button.<br>[V01] Observe the pop-up message "Signed up successfully" and the application redirects to the Login page. |
| **Cleanup** | - |

</div>

### GUI.SU.07

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SU.07 |
| **Purpose** | Warning the user if the Password and Confirm Password fields do not match. |
| **Requirements** | R3 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The application must open successfully and display the Sign Up page. |
| **Setup** | Collect the username, name, surname, email, password and confirm password. |
| **Procedure** | [A01] Go to Sign Up page<br>[A02] Fill in the required input fields<br>[A03] Enter different entries in the Password and Confirm Password fields and click the sign up button.<br>[V01] Observe that the application displays the pop-up message Password and Confirm Password fields do not match. |
| **Cleanup** | - |

</div>

### GUI.LAA.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.LAA.01 |
| **Purpose** | Like a post |
| **Requirements** | R4 |
| **Priority** | Low |
| **Estimated Time Needed** | 3 seconds |
| **Dependency** | The application must open successfully and display the Home page. |
| **Setup** | Loads the posts. |
| **Procedure** | [A01] Go to Home page.<br>[A02] Click the heart-shaped like button on a post that hasn't been liked before.<br>[V01] Observe that the heart-shaped button is red.<br>[A03] Go to my profile page and click on the heart button under your profile picture.<br>[V02] Observe that the post you just liked is displayed here. |
| **Cleanup** | - |

</div>

### GUI.LAA.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.LAA.02 |
| **Purpose** | Unlike a post |
| **Requirements** | R4 |
| **Priority** | Low |
| **Estimated Time Needed** | 3 seconds |
| **Dependency** | The application must open successfully and display the Home page. |
| **Setup** | Loads the posts. |
| **Procedure** | [A01] Go to Home page.<br>[A02] Click on the heart button on a post that has already been liked (where the heart shaped button is red).<br>[V01] Observe that the heart-shaped button is white. |
| **Cleanup** | - |

</div>

### GUI.SAA.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SAA.01 |
| **Purpose** | Share a post successfully |
| **Requirements** | R5 |
| **Priority** | Low |
| **Estimated Time Needed** | 1 minute |
| **Dependency** | The application must open successfully and display the Home page. The external service to be shared must be running. |
| **Setup** | Loads the posts. |
| **Procedure** | [A01] Go to Home page.<br>[A02] Click on the share button of the post you want to share.<br>[A03] Select one of the third-party services that appear on the screen.<br>[A04] Fulfill the requirements of the third-party service in order for sharing to take place.<br>[V01] Observe the post you shared on the service you shared it from. |
| **Cleanup** | - |

</div>

### GUI.SAA.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SAA.02 |
| **Purpose** | Notifying the user if sharing the post fails |
| **Requirements** | R5 |
| **Priority** | Low |
| **Estimated Time Needed** | 1 minute |
| **Dependency** | The application must open successfully and display the Home page. |
| **Setup** | Loads the posts. |
| **Procedure** | [A01] Go to Home page.<br>[A02] Click on the share button of the post you want to share.<br>[A03] Select one of the third-party services that appear on the screen.<br>[V01] Observe the pop-up message in the app that says "Something went wrong and sharing couldn't be done" if an error occurs. |
| **Cleanup** | - |

</div>

### GUI.FP.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.FP.01 |
| **Purpose** | Default filter option |
| **Requirements** | R6 |
| **Priority** | Low |
| **Estimated Time Needed** | 3 seconds |
| **Dependency** | The application must open successfully and display the Home and Search page. |
| **Setup** | Loads the posts. |
| **Procedure** | [A01] Go to Home page.<br>[V01] Observe that the posts are sorted from the last uploaded to the first uploaded.<br>[A02] Go to Search page.<br>[V02] Observe that the posts are sorted from the last uploaded to the first uploaded. |
| **Cleanup** | - |

</div>

### GUI.FP.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.FP.02 |
| **Purpose** | Choose a filter option |
| **Requirements** | R6 |
| **Priority** | Low |
| **Estimated Time Needed** | 3 seconds |
| **Dependency** | The application must open successfully and display the Home and Search page. |
| **Setup** | Loads the posts. |
| **Procedure** | [A01] Go to Home page.<br>[A02] Select a filter option from the Filter combobox.<br>[V01] Observe that the posts are reloaded and sorted according to the selected filter.<br>[A03] Go to Search page.<br>[A04] Select a filter option from the Filter combobox.<br>[V02] Observe that the posts are reloaded and sorted according to the selected filter. |
| **Cleanup** | - |

</div>

### GUI.CMT.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.CMT.01 |
| **Purpose** | The user writes a comment without exceeding the character limit and clicks the comment button |
| **Requirements** | R7 |
| **Priority** | High |
| **Estimated Time Needed** | 60 seconds |
| **Dependency** | User must be logged in. |
| **Setup** | - |
| **Procedure** | [A01] The user goes to the home page.<br>[A02] He writes in the comment section of the relevant post.<br>[A03] The user clicks the comment button.<br>[V01] The comment is saved successfully. |
| **Cleanup** | - |

</div>

### GUI.CMT.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.CMT.02 |
| **Purpose** | If the user tries to make an empty comment, it warns that there will be no empty comments |
| **Requirements** | R7 |
| **Priority** | Medium |
| **Estimated Time Needed** | 60 seconds |
| **Dependency** | User must be logged in. |
| **Setup** | - |
| **Procedure** | [A01] The user goes to the home page.<br>[A02] He clicks the comment button without commenting on the relevant post.<br>[V01] He receives a warning message that empty comments cannot be made. |
| **Cleanup** | - |

</div>

### GUI.CMT.03

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.CMT.03 |
| **Purpose** | If the user writes the comment and exits without clicking the button, the comment is not saved |
| **Requirements** | R7 |
| **Priority** | Medium |
| **Estimated Time Needed** | 60 seconds |
| **Dependency** | User must be logged in. |
| **Setup** | - |
| **Procedure** | [A01] User goes to home page.<br>[A02] Writes in the comment section of the relevant post.<br>[V01] User does not click the comment button. Comment is not saved. |
| **Cleanup** | - |

</div>

### GUI.CMT.04

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.CMT.04 |
| **Purpose** | If the user's comment exceeds the 2000-character limit, it gives a warning message |
| **Requirements** | R7 |
| **Priority** | High |
| **Estimated Time Needed** | 60 seconds |
| **Dependency** | User must be logged in. |
| **Setup** | - |
| **Procedure** | [A01] The user goes to the home page.<br>[A02] Writes in the comment section of the relevant post.<br>[A03] The user clicks the comment button.<br>[V01] If the comment has more than 2000 characters, they will receive a warning. |
| **Cleanup** | - |

</div>

### GUI.UVP.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.UVP.01 |
| **Purpose** | User visits by clicking on the profile picture in the posts |
| **Requirements** | R8 |
| **Priority** | High |
| **Estimated Time Needed** | 30 seconds |
| **Dependency** | User must be logged in. |
| **Setup** | - |
| **Procedure** | [A01] The user clicks on the profile picture in the post.<br>[V01] The user is directed to the relevant account. |
| **Cleanup** | - |

</div>

### GUI.UVP.02
<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.UVP.02 |
| **Purpose** | User visits by clicking on the search results |
| **Requirements** | R8 |
| **Priority** | High |
| **Estimated Time Needed** | 30 seconds |
| **Dependency** | User must be logged in. |
| **Setup** | - |
| **Procedure** | [A01] User clicks on one of the search results<br>[V01] User is directed to the relevant account. |
| **Cleanup** | - |

</div>

### GUI.UVP.03

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.UVP.03 |
| **Purpose** | If the user's internet connection is interrupted, they will receive an error saying there is no internet connection when they click on the profile picture |
| **Requirements** | R8 |
| **Priority** | Medium |
| **Estimated Time Needed** | 30 seconds |
| **Dependency** | User must be logged in. |
| **Setup** | - |
| **Procedure** | [A01] User clicks on the profile picture in the post.<br>[V01] If there is no internet connection, they will receive a warning message. |
| **Cleanup** | - |

</div>

### GUI.UVP.04

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.UVP.04 |
| **Purpose** | If the user's internet connection is interrupted, when the user searches for a place to visit, there will be no results to visit |
| **Requirements** | R8 |
| **Priority** | Low |
| **Estimated Time Needed** | 30 seconds |
| **Dependency** | User must be logged in. |
| **Setup** | - |
| **Procedure** | [A01] User clicks on one of the search results.<br>[V01] If there is no internet connection, they will receive a warning message. |
| **Cleanup** | - |

</div>

### GUI.FAU.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.FAU.01 |
| **Purpose** | If the user clicks the follow button once, they follow |
| **Requirements** | R9 |
| **Priority** | High |
| **Estimated Time Needed** | 15 seconds |
| **Dependency** | The user must be connected to the internet.<br>The user must have visited another user's profile. |
| **Setup** | - |
| **Procedure** | [A01] The user clicks the follow button.<br>[V01] The follow operation is successful. |
| **Cleanup** | - |

</div>

### GUI.FAU.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.FAU.02 |
| **Purpose** | If the user clicks the follow button more than once, it changes according to the number of clicks. If the user clicks the follow button evenly, they follow the user. If the user clicks the follow button oddly, they follow the user. |
| **Requirements** | R9 |
| **Priority** | Medium |
| **Estimated Time Needed** | - |
| **Dependency** | [A01] The user must be connected to the internet.<br>[V01] The user must have visited another user's profile. |
| **Setup** | The user clicks the follow button repeatedly.<br>If the number of clicks is odd, it follows, if it is even, it does not follow. |
| **Procedure** | - |
| **Cleanup** | - |

</div>

### GUI.HPN.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.HPN.01 |
| **Purpose** | The user can go to other pages by clicking on the icons in the bottom and top bars |
| **Requirements** | R10 |
| **Priority** | High |
| **Estimated Time Needed** | 5 seconds |
| **Dependency** | User must be logged in. |
| **Setup** | - |
| **Procedure** | [A01] The user clicks on one of the icons in the top and bottom bars.<br>[V01] The user is successfully redirected to the page related to the icon. |
| **Cleanup** | - |

</div>

### GUI.HPN.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.HPN.02 |
| **Purpose** | If the user goes from one page to another and comes back, they will see the refreshed version, not the old version |
| **Requirements** | R10 |
| **Priority** | High |
| **Estimated Time Needed** | 5 seconds |
| **Dependency** | User must be logged in. |
| **Setup** | - |
| **Procedure** | [A01] The user clicks on one of the icons in the top and bottom bars.<br>[A02] The user is successfully redirected to the page related to the icon.<br>[V01] When the previous page returns, it cannot continue where it left off and sees a refreshed version. |
| **Cleanup** | - |

</div>

### GUI.CMPA

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.CMPA |
| **Purpose** | The user's status on the assigned achievements is tracked and if they complete one, it appears as completed. |
| **Requirements** | R11 |
| **Priority** | High |
| **Estimated Time Needed** | - |
| **Dependency** | The user must be connected to the internet. |
| **Setup** | - |
| **Procedure** | [A01] The user tracks the status of assigned achievements.<br>[V01] If the user completes an achievement, it appears as completed. |
| **Cleanup** | - |

</div>

### GUI.MOROPT.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.MOROPT.01 |
| **Purpose** | On this page, the user sees various settings and the sign up section. When he clicks, he sets that setting. |
| **Requirements** | R12 |
| **Priority** | High |
| **Estimated Time Needed** | - |
| **Dependency** | User must be logged in. |
| **Setup** | - |
| **Procedure** | [V01] The user can click on one of the buttons to change the relevant setting or exit with the sign out button. |
| **Cleanup** | - |

</div>

### GUI.MOROPT.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.MOROPT.02 |
| **Purpose** | If the user does not have an internet connection when he clicks on one of these settings or if the change process fails, the setting will not change and he will receive an error message. |
| **Requirements** | R12 |
| **Priority** | Medium |
| **Estimated Time Needed** | - |
| **Dependency** | User must be logged in. |
| **Setup** | - |
| **Procedure** | [A01] The user can click on one of the buttons to change the relevant setting or exit with the sign out button.<br>[V01] If there is no internet connection, they will receive a warning message. |
| **Cleanup** | - |

</div>

### GUI.SRCH.PG.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SRCH.PG.01 |
| **Purpose** | Ensures that user can enter an input for searching users |
| **Requirements** | R13 |
| **Priority** | High |
| **Estimated Time Needed** | 2-3 seconds |
| **Dependency** | The System must be able to connect to Database.<br>User must have a persistent internet connection. |
| **Setup** | Wait for the application queries users that matches entered input by the user from Database |
| **Procedure** | [A01] Go to search and Discovery page<br>[A02] Clicks the search box for searching<br>[A03] Type letters from the phone's keyboard<br>[V01] Observe Search results that matches with typed input |
| **Cleanup** | - |

</div>

### GUI.SRCH.PG.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SRCH.PG.02 |
| **Purpose** | Ensures that user can enter an input for searching artworks |
| **Requirements** | R13 |
| **Priority** | High |
| **Estimated Time Needed** | 5-6 seconds |
| **Dependency** | The System must be able to connect to Database.<br>User must have a persistent internet connection. |
| **Setup** | Wait for the application queries posts that matches entered input with artworks' tag names.<br>Wait for the artworks appear on UI. |
| **Procedure** | [A01] Go to search and Discovery page<br>[A02] Clicks the search box for searching<br>[A03] Type letters from the phone's keyboard<br>[V01] Observe Search results that matches with typed input |
| **Cleanup** | - |

</div>

### GUI.SRCH.PG.03

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SRCH.PG.03 |
| **Purpose** | Ensures that user can click onto other users' profiles and navigates to their profile pages. |
| **Requirements** | R8, R13 |
| **Priority** | Medium |
| **Estimated Time Needed** | 3 seconds |
| **Dependency** | The System must be able to connect to Database.<br>User must have a persistent internet connection.<br>Test case GUI.SRCH.PG.01 must be passed |
| **Setup** | Wait for the application gets the id and profile fragment of the visited user. |
| **Procedure** | [A01] Go to search and Discovery page<br>[A02] Clicks the search box for searching<br>[A03] Type letters from the phone's keyboard<br>[A04] Clicks on one of the searched user profiles<br>[V01] Observe Search results that matches with typed input<br>[V02] Navigate to clicked user's profile page |
| **Cleanup** | - |

</div>

### GUI.SRCH.PG.04

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SRCH.PG.04 |
| **Purpose** | Ensures that user can click onto artworks and views artwork in detail. |
| **Requirements** | R14 |
| **Priority** | Medium |
| **Estimated Time Needed** | 2 seconds |
| **Dependency** | The System must be able to connect to Database.<br>User must have a persistent internet connection.<br>Test case GUI.SRCH.PG.02 must be passed. |
| **Setup** | - |
| **Procedure** | [A01] Go to search and Discovery page<br>[A02] Clicks the search box for searching<br>[A03] Type letters from the phone's keyboard<br>[A04] Clicks on one of the searched artwork's profile<br>[V01] Observe Search results that matches with typed input<br>[V02] Enlarges the clicked artwork and displays details of the artwork. |
| **Cleanup** | - |

</div>

### GUI.NOT.PG.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.NOT.PG.01 |
| **Purpose** | Ensures that user can views the notifications on notification page |
| **Requirements** | R15 |
| **Priority** | Medium |
| **Estimated Time Needed** | 2 seconds |
| **Dependency** | The System must be able to connect to Database.<br>User must have a persistent internet connection.<br>At least one of the other users must have taken an action that triggers notification activity. |
| **Setup** | Wait for the application loading notification information from the database |
| **Procedure** | [A01] Go to search and Notification Page<br>[V01] View the notifications through scrolling down the page to see more |
| **Cleanup** | - |

</div>

### GUI.NOT.PG.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.NOT.PG.02 |
| **Purpose** | Ensures that user can visit other people's profiles |
| **Requirements** | R8, R13 |
| **Priority** | Low |
| **Estimated Time Needed** | 1.5-2 seconds |
| **Dependency** | The System must be able to connect to Database.<br>User must have a persistent internet connection.<br>At least one of the other users must have taken an action that triggers notification activity.<br>Test case GUI.SRCH.PG.03 must be passed |
| **Setup** | Wait for the application loading notification information from the database<br>Wait for the application gets the id and profile fragment of the visited user. |
| **Procedure** | [A01] Go to search and Notification Page<br>[A02] Clicks on one of the user profiles on notification page.<br>[V01] View the notifications through scrolling down the page to see more<br>[V02] Navigate to clicked user's profile page |
| **Cleanup** | - |

</div>

### GUI.CH.ACH.PG.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.CH.ACH.PG.01 |
| **Purpose** | Ensures that user can view challenges |
| **Requirements** | R17 |
| **Priority** | High |
| **Estimated Time Needed** | 1-1.5 seconds |
| **Dependency** | The System must be able to connect to Database.<br>User must have a persistent internet connection.<br>Challenges and achievements must be up to date. |
| **Setup** | Wait for the application loading challenges and achievements from database.<br>Wait for the application loading user completed challenges. |
| **Procedure** | [A01] Go to Challenges and Achievements page<br>[V01] View Challenges.<br>[V02] View completed challenges |
| **Cleanup** | - |

</div>

### GUI.CH.ACH.PG.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.CH.ACH.PG.02 |
| **Purpose** | Ensures that user can view achievements |
| **Requirements** | R18 |
| **Priority** | High |
| **Estimated Time Needed** | 1-1.5 seconds |
| **Dependency** | The System must be able to connect to Database.<br>User must have a persistent internet connection.<br>Challenges and achievements must be up to date. |
| **Setup** | Wait for the application loading challenges and achievements from database.<br>Wait for the application loading user's achievement information. |
| **Procedure** | [A01] Go to Challenges and Achievements page<br>[A01] Click on Achievements bar on the top<br>[V01] View achievements |
| **Cleanup** | - |

</div>

### GUI.OP.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.OP.01 |
| **Purpose** | The user can see his/her own artworks |
| **Requirements** | R20 |
| **Priority** | Medium |
| **Estimated Time Needed** | 30 Seconds |
| **Dependency** | The user must be successfully logged in to his/her account. |
| **Setup** | Open the application. |
| **Procedure** | [A01] Click on the "My Profile" button.<br>[V01] Observe the own artworks. |
| **Cleanup** | - |

</div>

### GUI.OP.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.OP.02 |
| **Purpose** | Ensure that the user can update his/her profile picture via a compatible file from the device's gallery |
| **Requirements** | R20 |
| **Priority** | Medium |
| **Estimated Time Needed** | 45 Seconds |
| **Dependency** | The user must be successfully logged in to his/her account. |
| **Setup** | Open the application. |
| **Procedure** | [A01] Click on the "My Profile" button.<br>[A02] Click on the "Pencil" button.<br>[A03] Click on the "Edit Profile Picture" button.<br>[A04] Click on the "Choose from Gallery" button.<br>[A05] Select a picture from the device's gallery.<br>[V01] Observe the new profile picture. |
| **Cleanup** | Load the updated profile page by closing the current pop-ups |

</div>

### GUI.OP.03

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.OP.03 |
| **Purpose** | Ensure that the user can update his/her profile picture via a photo captured from the device's gallery |
| **Requirements** | R20 |
| **Priority** | Medium |
| **Estimated Time Needed** | 45 Seconds |
| **Dependency** | The user must be successfully logged in to his/her account. |
| **Setup** | Open the application. |
| **Procedure** | [A01] Click on the "My Profile" button.<br>[A02] Click on the "Pencil" button.<br>[A03] Click on the "Edit Profile Picture" button.<br>[A04] Click on the "Take Photo" button.<br>[A05] Capture a photo.<br>[A06] Confirm the update operation via clicking the "tick" button.<br>[V01] Observe the new profile picture. |
| **Cleanup** | Load the updated profile page by closing the current pop-ups |

</div>

### GUI.OP.04

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.OP.04 |
| **Purpose** | Ensure that the user can update his/her username correctly |
| **Requirements** | R20 |
| **Priority** | Medium |
| **Estimated Time Needed** | 45 Seconds |
| **Dependency** | The user must be successfully logged in to his/her account. |
| **Setup** | Open the application. |
| **Procedure** | [A01] Click on the "My Profile" button.<br>[A02] Click on the "Pencil" button.<br>[A03] Click on the "Edit Username" button.<br>[A04] Enter a new username.<br>[A05] Click on "Change Username" button.<br>[V01] Observe the updated username. |
| **Cleanup** | Load the updated profile page by closing the current pop-ups |

</div>

### GUI.FLL

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.FLL |
| **Purpose** | Ensure that the user can see his/her followers' list properly |
| **Requirements** | R21 |
| **Priority** | Medium |
| **Estimated Time Needed** | 30 Seconds |
| **Dependency** | The user must be successfully logged in to his/her account. |
| **Setup** | Load the followers' list. |
| **Procedure** | [A01] Click on the "My Profile" button.<br>[A02] Click on the "Followers" text.<br>[V01] Observe the followers list. |
| **Cleanup** | - |

</div>

### GUI.FOL

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.FOL |
| **Purpose** | Ensure that the user can see his/her follows' list properly |
| **Requirements** | R21 |
| **Priority** | Medium |
| **Estimated Time Needed** | 30 Seconds |
| **Dependency** | The user must be successfully logged in to his/her account. |
| **Setup** | Load the followers' list. |
| **Procedure** | [A01] Click on the "My Profile" button.<br>[A02] Click on the "Follows" text.<br>[V01] Observe the follows list. |
| **Cleanup** | - |

</div>

### GUI.SGNO

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SGNO |
| **Purpose** | Ensure that the user can successfully logs out of his/her account |
| **Requirements** | R24 |
| **Priority** | Medium |
| **Estimated Time Needed** | 1 Minute |
| **Dependency** | The user must be successfully logged in to his/her account. |
| **Setup** | The internet connection must be consistent. |
| **Procedure** | [A01] Click on the "Hamburger" button.<br>[A02] Click on the "Sign Out" button.<br>[V01] Observe that application navigates to "Sign In" page. |
| **Cleanup** | If the remember me button was activated loads the username and password |

</div>

### GUI.CHAL.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.CHAL.01 |
| **Purpose** | Ensure that the system correctly displays the user's challenge progress |
| **Requirements** | R19 |
| **Priority** | Low |
| **Estimated Time Needed** | 3 Minutes |
| **Dependency** | The user must be successfully logged in to his/her account. |
| **Setup** | The user completes a challenge. |
| **Procedure** | [A01] Click on the "Trophy" icon.<br>[V01] Observe the challenge progresses. |
| **Cleanup** | - |

</div>

### GUI.CHAL.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.CHAL.02 |
| **Purpose** | Ensure that the system correctly updates the user's challenge progress |
| **Requirements** | R19 |
| **Priority** | Low |
| **Estimated Time Needed** | 5 Minutes |
| **Dependency** | The user must be successfully logged in to his/her account. |
| **Setup** | The user makes a challenge progress. |
| **Procedure** | [A01] Click on the "Trophy" icon.<br>[A02] See the latest challenges.<br>[A03] Make progress for a desired challenge.<br>[V01] Observe that the system updates the challenge progresses. |
| **Cleanup** | - |

</div>

### GUI.CHAL.03

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.CHAL.03 |
| **Purpose** | Ensure that the system periodically updates the challenges |
| **Requirements** | R19 |
| **Priority** | Low |
| **Estimated Time Needed** | 10 Minutes |
| **Dependency** | The user must be successfully logged in to his/her account. |
| **Setup** | Specified amount of time has passed. |
| **Procedure** | [A01] Click on the "Trophy" icon.<br>[V01] Observe the latest updated challenges. |
| **Cleanup** | - |

</div>

### GUI.COM

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.COM |
| **Purpose** | Ensure that the user can see the comments made on a related artwork properly |
| **Requirements** | R22 |
| **Priority** | Medium |
| **Estimated Time Needed** | 45 Seconds |
| **Dependency** | The user must be successfully logged in to his/her account. |
| **Setup** | Load the comments. |
| **Procedure** | [A01] Click on the "My Profile"/ "My Feed"/ "Home Page" button.<br>[A02] Click on a comment bubble located below the desired artwork.<br>[V01] Observe the comments. |
| **Cleanup** | - |

</div>

### GUI.SRCH.ART.BTN.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SRCH.ART.BTN.01 |
| **Purpose** | Search a user account |
| **Requirements** | R32 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The users must be successfully logged in to their accounts. |
| **Setup** | Enter a username |
| **Procedure** | [A01] Go to discovery page.<br>[A02] Write a username.<br>[A03] Click the search bar or wait 5-10 seconds.<br>[V01] Observe that there is a username account. |
| **Cleanup** | - |

</div>

### GUI.SRCH.ART.BTN.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.SRCH.ART.BTN.02 |
| **Purpose** | Search an artwork |
| **Requirements** | R32 |
| **Priority** | High |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | The users must be successfully logged in to their accounts. |
| **Setup** | Enter an artwork's name |
| **Procedure** | [A01] Go to discovery page.<br>[A02] Write an artwork tag.<br>[A03] Click the search bar or wait 5-10 seconds<br>[V01] Observe that there is an artwork image. |
| **Cleanup** | - |

</div>

### GUI.CHNG.PWD.BTN.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.CHNG.PWD.BTN.01 |
| **Purpose** | Set a new password |
| **Requirements** | R25 |
| **Priority** | Medium |
| **Estimated Time Needed** | 30 seconds |
| **Dependency** | The users must be successfully logged in to their accounts. |
| **Setup** | Enter a not valid prompt which not contains at least 8 characters that contains at least one number, a special character and a big character. |
| **Procedure** | [A01] Go to settings page.<br>[A02] Go to change password page.<br>[A03] Write a new valid password<br>[A04] Confirm the new password<br>[A05] Click the change password button<br>[V01] Observe that there is a success message. |
| **Cleanup** | Direct to the home page |

</div>

### GUI.CHNG.PWD.BTN.02

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.CHNG.PWD.BTN.02 |
| **Purpose** | Set a new password |
| **Requirements** | R25 |
| **Priority** | Medium |
| **Estimated Time Needed** | 30 seconds |
| **Dependency** | The users must be successfully logged in to their accounts. |
| **Setup** | Enter a not valid prompt which not contains at least 8 characters that contains at least one number, a special character and a big character. |
| **Procedure** | [A01] Go to settings page.<br>[A02] Go to change password page.<br>[A03] Write a new valid password<br>[A04] Confirm the new password<br>[A05] Click the change password button<br>[V01] Observe that there is an error message due to the invalid password enter. |
| **Cleanup** | Clean the text boxes |

</div>

### GUI.CHNG.THM.BTN

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.CHNG.THM.BTN |
| **Purpose** | Switch app theme |
| **Requirements** | R26 |
| **Priority** | Low |
| **Estimated Time Needed** | 20 seconds |
| **Dependency** | The users must be successfully logged in to their accounts. |
| **Setup** | - |
| **Procedure** | [A01] Go to settings page.<br>[A02] Click the change theme button<br>[V01] Observe that the current theme changed. |
| **Cleanup** | - |

</div>

### GUI.PRMT.TB.01

<div align="center">

| Field | Details |
|:-----:|:--------|
| **TC_ID** | GUI.PRMT.TB.01 |
| **Purpose** | Enter image prompt less or equal to 300 characters |
| **Requirements** | R28 |
| **Priority** | Medium |
| **Estimated Time Needed** | 1 minute |
| **Dependency** | The users must be successfully logged in to their accounts. |
| **Setup** | Set current prompt length as 0 characters and max prompt length as 300 in promptCounter Label |
| **Procedure** | [A01] Go to generate artwork page.<br>[A02] Enter a valid prompt.<br>[V01] Observe that the given prompt is shows in the textbox panel |
| **Cleanup** | - |

</div>

### GUI.PRMT.TB.02 

<div align="center">

| Field | Details |
|:-----:|:--------|
| *TC_ID* | GUI.PRMT.TB.02  |
| *Purpose* | Enter a image prompt greater than 300 chracters  |
| *Requirements* | R28 |
| *Priority* | Medium. |
| *Estimated Time Needed* | 1 min |
| *Dependency* | Loads the style options  |
| *Setup* | Set current prompt lenght as 0 chracters and max prompt lenght as 300 in promptCounter Label |
| *Procedure* | [A01] Go to generate artwork page. <br>[A02] Enter a valid prompt contains more than 300 characters.<br>[V01] Observe that the given prompt is stop after 300 characters   |
| *Cleanup* | - |

</div>

### GUI.PRMT.TB.03 

<div align="center">

| Field | Details |
|:-----:|:--------|
| *TC_ID* | GUI.PRMT.TB.03 |
| *Purpose* | Don’t enter any prompt  |
| *Requirements* | R28 |
| *Priority* | Medium |
| *Estimated Time Needed* | 1 min |
| *Dependency* | The users must be successfully logged in to their accounts.  |
| *Setup* | Set current prompt lenght as 0 chracters and max prompt lenght as 300 in promptCounter Label  |
| *Procedure* |[A01] Go to generate artwork page<br>[A01] Go to generate artwork page<br>[V01] Observe that the text box will be empty by indicates please enter a prompt.|
| *Cleanup* | - |

</div>

### GUI.NGT.PRMT.TB.01 

<div align="center">

| Field | Details |
|:-----:|:--------|
| *TC_ID* | GUI.NGT.PRMT.TB.01 |
| *Purpose* | Enter negative image prompt less or equal to 300 characters  |
| *Requirements* | R28 |
| *Priority* | Medium |
| *Estimated Time Needed* | 1 min |
| *Dependency* | The users must be successfully logged in to their accounts.  |
| *Setup* | Set current prompt lenght as 0 characters and max prompt lenght as 300 in negativePromptCounter Label |
| *Procedure* |[A01] Go to generate artwork page. <br>[A02] Enter a valid prompt. <br>[A02] Enter a valid prompt. |
| *Cleanup* | - |

</div>

### GUI.NGT.PRMT.TB.02 

<div align="center">

| Field | Details |
|:-----:|:--------|
| *TC_ID* | GUI.NGT.PRMT.TB.02 |
| *Purpose* | Enter negative image prompt less or equal to 300 characters  |
| *Requirements* | R28 |
| *Priority* | Medium |
| *Estimated Time Needed* | 1 min |
| *Dependency* | The users must be successfully logged in to their accounts.  |
| *Setup* | Set current prompt lenght as 0 characters and max prompt lenght as 300 in negativePromptCounter Label |
| *Procedure* | [A01] Enter a valid prompt. <br>[A02] Enter a valid prompt contains more than 300 characters.<br>[V01] Observe that the given prompt is stop after 300 characters 
| *Cleanup* | - |

</div>

### GUI.NGT.PRMT.TB.03 

<div align="center">

| Field | Details |
|:-----:|:--------|
| *TC_ID* | GUI.NGT.PRMT.TB.03 |
| *Purpose* | Don’t enter any negative prompt  |
| *Requirements* | R28 |
| *Priority* | Low |
| *Estimated Time Needed* | 1 min |
| *Dependency* | Set current prompt lenght as 0 chracters and max prompt lenght as 300 in negativePromptCounter Label|
| *Setup* | - |
| *Procedure* | [A01] Go to generate artwork page.  <br>[A01] Go to generate artwork page. <br>[V01] Observe that the text box will be empty by indicates please enter a prompt.   
| *Cleanup* | - |

</div>

### GUI.PSTL.BTN.01 

<div align="center">

| Field | Details |
|:-----:|:--------|
| *TC_ID* | GUI.PSTL.BTN.01 |
| *Purpose* | Choose a style option |
| *Requirements* | R28 |
| *Priority* | Low |
| *Estimated Time Needed* | 5 seconds |
| *Dependency* | |
| *Setup* | The users must be successfully logged in to their accounts.   |
| *Procedure* | [A01] Go to generate artwork page.   <br>[A02] Choose a style option. <br>A02] Choose a style option.   
| *Cleanup* | - |

</div>

### GUI.PSTL.BTN.02 

<div align="center">

| Field | Details |
|:-----:|:--------|
| *TC_ID* | GUI.PSTL.BTN.02 |
| *Purpose* | Choose a style options |
| *Requirements* | R28 |
| *Priority* | High |
| *Estimated Time Needed* | 2 seconds |
| *Dependency* | The users must be successfully logged in to their accounts.  |
| *Setup* | Loads the style options  |
| *Procedure* |[A01] Go to generate artwork page. <br>[A02] Don’t choose a style option. <br>[V01] Observe that all the style options remain as same color. |
| *Cleanup* | - |

</div>

### GUI.STRY.SWT.01 

<div align="center">

| Field | Details |
|:-----:|:--------|
| *TC_ID* | GUI.STRY.SWT.01 |
| *Purpose* | Enable add story switch  |
| *Requirements* | R29 |
| *Priority* | High |
| *Estimated Time Needed* | 5 seconds |
| *Dependency* | The users must be successfully logged in to their accounts.  |
| *Setup* | Load the switch option as diasble  |
| *Procedure* | [A01] The user clicks on one of the icons in the top and bottom bars.<br>[V01] The user is successfully redirected to the page related to the icon. |
| *Cleanup* | - |

</div>

### GUI.STRY.SWT.02 

<div align="center">

| Field | Details |
|:-----:|:--------|
| *TC_ID* | GUI.STRY.SWT.02  |
| *Purpose* | Disable add story switch  |
| *Requirements* | R29  |
| *Priority* | High |
| *Estimated Time Needed* | 5 seconds |
| *Dependency* | The users must be successfully logged in to their accounts. |
| *Setup* | Load the switch option as diasble  |
| *Procedure* |[A01] Go to generate artwork page.<br>[A02] Enable the add story switch. <br>[V01] Observe that the switch’s color changes. |
| *Cleanup* | - |

</div>

### GUI.GEN.IMG.BTN 

<div align="center">

| Field | Details |
|:-----:|:--------|
| *TC_ID* | GUI.GEN.IMG.BTN  |
| *Purpose* | Generate image and optional story |
| *Requirements* | R28, R29 |
| *Priority* | High |
| *Estimated Time Needed* | 1 seconds |
| *Dependency* | The users must be successfully logged in to their accounts. 
The user must enter an image prompt  |
| *Setup* | Collect the image prompt, negative prompt, style choose, and switch status  |
| *Procedure* |[A01] Go to generate artwork page. <br>[A02] Enter image prompt .<br>[A03] Enter negative prompt     (Optional) <br>[A04] Choose style option (Optional) <br>[A05] Enable add story switch  (Optional)<br>[A06] Click generate button. <br>[V01] Observe that the loading creation bar and switch the page to result creation page.  |
| *Cleanup* | - |

</div>

### GUI.IMG.VW.01

| **Field**              | **Details**                                                                                 |
|-------------------------|-------------------------------------------------------------------------------------------|
| **TC_ID**              | GUI.IMG.VW.01                                                                             |
| **Purpose**            | Shows the generated image picture                                                         |
| **Requirements**       | R28                                                                                       |
| **Priority**           | Medium                                                                                    |
| **Estimated Time Needed** | 30 seconds                                                                            |
| **Dependency**         | The users must be successfully logged in to their accounts. <br> Test case GUI.GEN.IMG.BTN must be passed with a meaningful image prompt. |
| **Setup**              | Collect the image prompt, negative prompt, style choice, and switch status                |
| **Procedure**          |  [A01] Go to story result page. <br>  [V01] Observe that after the loading bar, in the result creation page, the generated image is shown. |
| **Cleanup**            | -                                                                                      |



### GUI.IMG.VW.02

| **Field**              | **Details**                                                                                 |
|-------------------------|-------------------------------------------------------------------------------------------|
| **TC_ID**              | GUI.IMG.VW.02                                                                             |
| **Purpose**            | Doesn’t show the generated image picture                                                  |
| **Requirements**       | R28                                                                                       |
| **Priority**           | Medium                                                                                    |
| **Estimated Time Needed** | 30 seconds                                                                            |
| **Dependency**         | The users must be successfully logged in to their accounts. <br> Test case GUI.GEN.IMG.BTN must be passed with a meaningless image prompt. |
| **Setup**              | Collect the image prompt, negative prompt, style choice, and switch status                |
| **Procedure**          |  [A01] Go to story result page. <br>  [V01] Observe that after the loading bar, in the result creation page, an error image is shown. |
| **Cleanup**            | -                                                                                      |



### GUI.DL.IMG.BTN

| **Field**              | **Details**                                                                                 |
|-------------------------|-------------------------------------------------------------------------------------------|
| **TC_ID**              | GUI.DL.IMG.BTN                                                                            |
| **Purpose**            | Download the image shown in Image View to local storage                                   |
| **Requirements**       | R30                                                                                       |
| **Priority**           | Low                                                                                       |
| **Estimated Time Needed** | 5 seconds                                                                             |
| **Dependency**         | The users must be successfully logged in to their accounts. <br> Test case GUI.GEN.IMG.BTN must be passed. |
| **Setup**              | Upload the DALLE API result to the application                                            |
| **Procedure**          |  [A01] Go to story result page. <br>  [A02] Click the download button. <br>  [V01] Observe that there will be a notification message indicating that the image was downloaded. |
| **Cleanup**            | -                                                                                      |



### GUI.STRY.CNT.TW.01

| **Field**              | **Details**                                                                                 |
|-------------------------|-------------------------------------------------------------------------------------------|
| **TC_ID**              | GUI.STRY.CNT.TW.01                                                                        |
| **Purpose**            | Shows the generated image story                                                           |
| **Requirements**       | R29                                                                                       |
| **Priority**           | High                                                                                      |
| **Estimated Time Needed** | 40 seconds                                                                            |
| **Dependency**         | The users must be successfully logged in to their accounts. <br> Test cases GUI.GEN.IMG.BTN and GUI.STRY.SWT.01 must be passed. |
| **Setup**              | Upload the DALLE API result to the application                                            |
| **Procedure**          | [A01] Go to story result page. <br> [V01] Observe that there will be a story about the image. |
| **Cleanup**            | -                                                                                      |

### GUI.STRY.CNT.TW.02

<div align="center">

| Field | Details |
|-------|---------|
| **TC_ID** | GUI.STRY.CNT.TW.02 |
| **Purpose** | Do not show the generated image story |
| **Requirements** | R29 |
| **Priority** | High |
| **Estimated Time Needed** | 5 seconds |
| **Dependency** | - Users must be successfully logged in to their accounts<br>- Test cases GUI.GEN.IMG.BTN, GUI.STRY.SWT.02 must be passed |
| **Setup** | Upload the DALLE API result to the application |
| **Procedure** | [A01] Go to story result page<br>[V01] Observe that there won't be a story about the image |
| **Cleanup** | - |

</div>

### GUI.SHR.RB.01

<div align="center">

| Field | Details |
|-------|---------|
| **TC_ID** | GUI.STRY.CNT.TW.02 |
| **Purpose** | Do not show the generated image story |
| **Requirements** | R29 |
| **Priority** | High |
| **Estimated Time Needed** | 5 seconds |
| **Dependency** | - Users must be successfully logged in to their accounts<br>- Test cases GUI.GEN.IMG.BTN, GUI.STRY.SWT.02 must be passed |
| **Setup** | Upload the DALLE API result to the application |
| **Procedure** | [A01] Go to story result page<br>[V01] Observe that there won't be a story about the image |
| **Cleanup** | - |

</div>

### GUI.SHR.RB.02

<div align="center">

| Field | Details |
|-------|---------|
| **TC_ID** | GUI.SHR.RB.02 |
| **Purpose** | Shows the artwork to followers |
| **Requirements** | R28, R29 |
| **Priority** | Medium |
| **Estimated Time Needed** | 10 seconds |
| **Dependency** | - Users must be successfully logged in to their accounts<br>- Test cases GUI.GEN.IMG.BTN must be passed |
| **Setup** | - Wait to upload the DALLE API result to the application<br>- Wait to upload the GPT API result to the application |
| **Procedure** | [A01] Go to story result page<br>[A02] Click the private radio button<br>[V01] Observe that the radio button color is set by seeing change of the color and the shape |
| **Cleanup** | - |

</div>

### GUI.TAG.DSPLY.TW

<div align="center">

| Field | Details |
|-------|---------|
| **TC_ID** | GUI.TAG.DSPLY.TW |
| **Purpose** | Shows the artwork tag |
| **Requirements** | R28, R29 |
| **Priority** | Low |
| **Estimated Time Needed** | 2 seconds |
| **Dependency** | - Users must be successfully logged in to their accounts<br>- Test cases GUI.GEN.IMG.BTN must be passed |
| **Setup** | Wait to open the story generation result page load |
| **Procedure** | [A01] Go to story result page<br>[V01] Observe that the tag is seen inside the text view |
| **Cleanup** | - |

</div>

### GUI.SHR.BTN

<div align="center">

| Field | Details |
|-------|---------|
| **TC_ID** | GUI.SHR.BTN |
| **Purpose** | Shares the artwork with third-party apps |
| **Requirements** | R28, R29 |
| **Priority** | Low |
| **Estimated Time Needed** | 20 seconds |
| **Dependency** | - Users must be successfully logged in to their accounts<br>- Test case GUI.GEN.IMG.BTN, GUI.STRY.CNT.TW.01 must be passed |
| **Setup** | Wait to open the story generation result page load |
| **Procedure** | [A01] Go to story result page<br>[A02] Click the shareButton<br>[A03] Choose any third-party app<br>[V01] Observe that the artwork will be send to the selected app |
| **Cleanup** | - |

</div>

### GUI.SND.BTN

<div align="center">

| Field | Details |
|-------|---------|
| **TC_ID** | GUI.SND.BTN |
| **Purpose** | Saves the artwork her/his profile along with the firebase |
| **Requirements** | R28, R29, R31 |
| **Priority** | High |
| **Estimated Time Needed** | 30 seconds |
| **Dependency** | - Users must be successfully logged in to their accounts<br>- Test case GUI.GEN.IMG.BTN must be passed |
| **Setup** | Wait to open the story generation result page load |
| **Procedure** | [A01] Go to story result page<br>[A02] Click the sendButton<br>[V01] Observe that the artwork will be saved both to the profile page and the firebase |
| **Cleanup** | - |

</div>

### GUI.IMG.GEN.SWT.01

<div align="center">

| Field | Details |
|-------|---------|
| **TC_ID** | GUI.IMG.GEN.SWT.01  |
| **Purpose** | Enable Image Generation Mode switch  |
| **Requirements** | R33 |
| **Priority** | High |
| **Estimated Time Needed** | 5 seconds.  |
| **Dependency** | - The users must be successfully logged in to their accounts.|
| **Setup** | Loads the Image Generation Mode switch as disabled  |
| **Procedure** | [A01] Go to generate artwork page. <br>[A02] Enable Image Generation Mode switch. <br>[V01] Observe that the switch’s color changes.  |
| **Cleanup** | - |

</div>

### GUI.IMG.GEN.SWT.02

<div align="center">

| Field | Details |
|-------|---------|
| **TC_ID** | GUI.IMG.GEN.SWT.02  |
| **Purpose** | Disable Image Generation Mode switch  |
| **Requirements** | R33 |
| **Priority** | High |
| **Estimated Time Needed** | 5 seconds.  |
| **Dependency** | - The users must be successfully logged in to their accounts.|
| **Setup** | Loads the Image Generation Mode switch as disabled  |
| **Procedure** | [A01] Go to generate artwork page. <br>[V01] Observe that the switch’s color is gray.  |
| **Cleanup** | - |

</div>

**8\. TEST RESULTS**

**8.1. Test Results Table**

&nbsp;

| **TC ID** | **Date Run** | **Priority** | **Run By** | **Results** | **Explanation** |
| --- | --- | --- | --- | --- | --- |
| **GUI.LG.01** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS | The previously registered user can successfully login to the application. |
| **GUI.LG.02** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS | The previously registered user is presented by the “Authentication Failed” message as he/she provided invalid password. |
| **GUI.LG.03** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS | The previously registered user is presented by the “Authentication Failed” message as he/she provided an invalid email address. |
| **GUI.LG.04** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS | The unregistered user is presented by the “Authentication Failed” message as he/she is not a registered user of the application. |
| **GUI.FP.01** | 14.05.2025 | M   | Emre Şahin Demirbaş | PASS | The user is presented by the Google Firebase’s “the email is in use” error and is prevented to create another account with an already signed up email address. |
| **GUI.FP.02** | 14.05.2025 | M   | Emre Şahin Demirbaş | PASS | The user can successfully create a new account with an email address, which is not already signed up to the application. |
| **GUI.SU.01** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS | The application does not let the user sign up with a weak password, invokes the “weakPasswordException” Toast message of the Google Firebase. |
| **GUI.SU.02** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application does not let the user sign up with an invalid email address (i.e. the address does not contain the @ symbol), invokes the “invalidCredentialsException” Toast message of the Google Firebase. |
| **GUI.SU.03** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application does not let the user sign up with an invalid username (which includes capital letters) and invokes the hard-coded “Username must not contain uppercase letters” Toast message. |
| **GUI.SU.04** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application does not let the user sign up with an existing username and invokes the hard-coded “This username is already taken. Please choose another one.” Toast message. |
| **GUI.SU.05** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application does not let the user sign up with an already existing email address invokes the “userCollisionException” Toast message of the Google Firebase. |
| **GUI.SU.06** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application lets the user successfully create a new account. |
| **GUI.SU.07** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application does not let the user sign up if the two password fields do not match and invokes the hard-coded “Password fields do not match.” Toast message. |
| **GUI.LAA.01** | 14.05.2025 | L   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application lets the user click on the like button, the heart icon changes its color to black and the system displays “Post liked!” Toast message. |
| **GUI.LAA.02** | 14.05.2025 | L   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application lets the user click on the already clicked like button, the heart icon changes its color to white again and the system displays “Post unliked!” Toast message. |
| **GUI.SAA.01** | 14.05.2025 | L   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application successfully lets the user share a desired user’s artwork on a third-party application. |
| **GUI.SAA.02** | 14.05.2025 | L   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application successfully informs the user whether the sharing on a third-party application is successful or not. |
| **GUI.FP.01** <br><br>&nbsp; | 14.05.2025 | L   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application, by default, will display the artworks on the search page according to most likes and by newest on the homepage regardless of an input from the user to pick a filter option. |
| **GUI.FP.02** <br><br>&nbsp; | 14.05.2025 | L   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application will let the user observe the artworks according to their filtering choice. |
| **GUI.CMT.01** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application lets the user post a comment on the related artwork and displays it on the comments section of that artwork. |
| **GUI.CMT.02** | 14.05.2025 | M   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application does not let the user to make an empty comment and invokes the hard-coded “Comment cannot be empty!” Toast message. |
| **GUI.CMT.03** | 14.05.2025 | M   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application successfully resets the unsent comments written in the comment box. |
| **GUI.CMT.04** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application limits the user’s number of character entry to 2000 characters to prevent possible errors. |
| **GUI.UVP.01** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application lets the user visit the desired user’s profile upon clicking on the profile picture below the post. |
| **GUI.UVP.02** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application lets the user visit the desired user’s profile upon clicking on the name of a related user upon searching from the search page’s search bar. |
| **GUI.FAU.01** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application lets the user follow another user upon clicking on the “Follow” button. |
| **GUI.FAU.02** | 14.05.2025 | M   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application successfully lets the user follow or unfollow the related user upon odd and even number of clicks respectively. |
| **GUI.HPN.01** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The application lets the user successfully navigate between pages by clicking on the icons at the top and bottom navigation bars. |
| **GUI.HPN.02** | 14.05.2025 | H   | Emre Şahin Demirbaş | PASS | The application successfully refreshes its content upon page reopening. |
| **GUI.CMPA** <br><br>&nbsp; | 12.05.2025 | H   | Mehmet Emre Kılınç | PASS | Achievement progress is visible on the page and marked as completed when completed. |
| **GUI.MOROPT.01** <br><br>&nbsp; | 12.05.2025 | H   | Mehmet Emre Kılınç | PASS | Settings changes were applied to the application and when signed out it directed to the Login page. |
| **GUI.SRCH.PG.01** | 12.05.2025 | H   | Mehmet Emre Kılınç | PASS | The user with the searched username and their posts are visible. |
| **GUI.SRCH.PG.03** | 12.05.2025 | M   | Mehmet Emre Kılınç | PASS | The profile of the clicked user has been opened. |
| **GUI.SRCH.PG.04** | 12.05.2025 | M   | Mehmet Emre Kılınç | PASS | A detailed view of the clicked artwork appears. |
| **GUI.NOT.PG.01** | 12.05.2025 | M   | Mehmet Emre Kılınç | PASS | Incoming notifications appeared on the page. |
| **GUI.NOT.PG.02** | 12.05.2025 | L   | Mehmet Emre Kılınç | PASS | The profile of the clicked user has been opened. |
| **GUI.CH.ACH.PG.01** | 12.05.2025 | H   | Mehmet Emre Kılınç | PASS | Challenges and completed challenges appeared. |
| **GUI.CH.ACH.PG.02** | 12.05.2025 | H   | Mehmet Emre Kılınç | PASS | The Achievements page was opened, and the achievements appeared. |
| **GUI.OP.01** | 12.05.2025 | M   | Mehmet Emre Kılınç | PASS | Our own artworks were displayed on our profile. |
| **GUI.OP.02** | 12.05.2025 | M   | Mehmet Emre Kılınç | PASS | Our profile photo has changed. |
| **GUI.OP.04** | 12.05.2025 | M   | Mehmet Emre Kılınç | PASS | The user's username has changed. |
| **GUI.FLL** | 14.05.2025 | M   | Tunahan Gültekin | FAIL | The user can only see the followers count from his/her profile, but not the followers list. |
| **GUI.FOL** | 14.05.2025 | M   | Tunahan Gültekin | FAIL | The user can only see the follows count from his/her profile, but not the follows list. |
| **GUI.SGNO** | 14.05.2025 | M   | Tunahan Gültekin | PASS | User can sign out. |
| **GUI.CHNG.PWD.BTN.01** | 14.05.2025 | M   | Tunahan Gültekin | PASS | User can enter a not valid prompt which contains at least 6 characters |
| **GUI.CHNG.PWD.BTN.02** | 14.05.2025 | M   | Tunahan Gültekin | PASS | User can enter a valid prompt which does not contain at least 6 characters |
| **GUI.CHNG.THM.BTN** | 14.05.2025 | L   | Tunahan Gültekin | PASS | User can change theme. |
| **GUI.SRCH.ART.BTN** | 14.05.2025 | H   | Tunahan Gültekin | PASS | User can search artwork or user. |
| **GUI.PRMT.TB.01** | 14.05.2025 | M   | Tunahan Gültekin | PASS | User can enter image prompt less or equal to 300 characters |
| **GUI.PRMT.TB.02** | 14.05.2025 | M   | Tunahan Gültekin | PASS | User can enter an image prompt greater than 300 characters doesn’t contains the given prompt properties. |
| **GUI.PRMT.TB.03** | 14.05.2025 | M   | Tunahan Gültekin | PASS | User can’t enter any prompt. |
| **GUI.NGT.PRMT.TB.03** | 14.05.2025 | M   | Tunahan Gültekin | PASS | Do not enter any prompt |
| **GUI.STRY.SWT.01** | 15.05.2025 | L   | Mertcan ZAFER | PASS <br><br>&nbsp; | The user enables add story switch button to add story to the generated image |
| **GUI.STRY.SWT.02** | 15.05.2025 | L   | Mertcan ZAFER | PASS <br><br>&nbsp; | The user disables add story switch button to not add story to the generated image |
| **GUI.GEN.IMG.BTN** | 15.05.2025 | L   | Mertcan ZAFER | PASS <br><br>&nbsp; | Click generate button to create an image and optional a story based on story switch status |
| **GUI.IMG.VW.01** | 15.05.2025 | M   | Mertcan ZAFER | PASS <br><br>&nbsp; | The application shows the generated image picture |
| **GUI.IMG.VW.02** | 15.05.2025 | M   | Mertcan ZAFER | PASS <br><br>&nbsp; | The application doesn’t show the generated image picture |
| **GUI.DL.IMG.BTN** | 15.05.2025 | L   | Mertcan ZAFER | PASS <br><br>&nbsp; | User downloads the image showed on Image View |
| **GUI.STRY.CNT.TW.01** | 15.05.2025 | H   | Mertcan ZAFER | PASS <br><br>&nbsp; | The application shows the generated image story |
| **GUI.STRY.CNT.TW.02** | 15.05.2025 | H   | Mertcan ZAFER | PASS <br><br>&nbsp; | The application doesn’t show the generated image story |
| **GUI.SHR.RB.01** | 15.05.2025 | M   | Mertcan ZAFER | PASS <br><br>&nbsp; | The application shows the artwork to all users |
| **GUI.SHR.RB.02** | 15.05.2025 | M   | Mertcan ZAFER | PASS <br><br>&nbsp;<br><br>&nbsp; | The application shows the artwork to only followers |
| **GUI.TAG.DSPLY.TW** | 15.05.2025 | L   | Mertcan ZAFER | PASS <br><br>&nbsp; | The application shows the artwork unique tag generated by the system. |
| **GUI.TAG.DSPLY.TW** | 15.05.2025 | L   | Mertcan ZAFER | PASS <br><br>&nbsp; | The application lets the user successfully create a new account. |
| **GUI.SHR.BTN** | 15.05.2025 | L   | Mertcan ZAFER | PASS <br><br>&nbsp;<br><br>&nbsp; | The application shares the artwork generated |
| **GUI.SND.BTN** | 15.05.2025 | L   | Mertcan ZAFER | PASS <br><br>&nbsp; | The application saves the artwork both to his/her profile page and the firebase. |
| **GUI.IMG.GEN.SWT.01** | 15.05.2025 | H   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The color of the switch changes. |
| **GUI.IMG.GEN.SWT.02** | 15.05.2025 | H   | Emre Şahin Demirbaş | PASS <br><br>&nbsp; | The switch color changes to gray. |
| **GUI.GEN.IMG.BTN** | 15.05.2025 | H   | Mehmet Emre Kılınç | PASS <br><br>&nbsp; | Page navigates to the results page |

&nbsp;

| **Priority** | **Number of TCs** | **Executed** | **Passed** |
| --- | --- | --- | --- |
| **H** | &nbsp;26 | 26  | 26  |
| **M** | &nbsp;24 | &nbsp;24 | 22  |
| **L** | &nbsp;16 | &nbsp;16 | 16  |
| **Total** | &nbsp;**66** | &nbsp;**66** | **64** |

&nbsp;

&nbsp;

We have successfully executed a total of 66 test cases out of which 64 have passed. Additionally, all high priority test cases as well as 22 medium priority test cases were passed successfully. Given these results, we are pleased to confirm that the exit criteria have been fully met.

**8.2. Exit Criteria**

&nbsp;

| **Exit Criteria** | **Status** |
| --- | --- |
| **Test Coverage:** | &nbsp; |
| **\- All test cases executed** | Met |
| **\- 90% or more test cases passed** | Met |
| **\- All High Priority test cases passed** | Met |
| **Critical Functionality:** | &nbsp; |
| **\- No outstanding high priority or severe bugs** | Met |
| **\- Essential functionalities pass without critical issues** | Met |
| **Stability and Performance:** | &nbsp; |
| **\- Essential functionalities perform within acceptable parameters** | Met |
| **Specific Functionality:** | &nbsp; |
| **\- All essential functionalities pass testing.** | Met |

&nbsp;

&nbsp;

**8.3. Known Problems**

When the internet connection is interrupted, some of the functionalities within the application should have popped up error messages, but as in the last form of the  application, it just fails to perform the respective operations (i.e. like only changes the heart icon color but no notification will be sent or the post will not be liked).

&nbsp;

&nbsp;

**8.4. Conclusion**

Our application has met our pre-determined use case success rate criteria after our detailed testing phase. Some minor problems still exist in the application, and they are listed in the “Known Problems” section of this document or trying to be fixed before the presentation date.