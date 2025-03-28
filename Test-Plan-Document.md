Test Plan Document

| Section | Subsection | Wiki Page Link |
|---------|------------|----------------|
| 1. Introduction | 1.1 Version Control | [[Version Control]] |
| | 1.2 Overview | [[Overview]] |
| | 1.3 Scope | [[Scope]] |
| | 1.4 Terminology | [[Terminology]] |
| 2. Features to Be Tested | 2.1 Graphical User Interface (GUI) | [[GUI Testing]] |
| 3. Features Not to Be Tested | 3.1 Database (DB) | [[Database Exclusions]] |
| | 3.2 Artificial Intelligence (AI) | [[AI Exclusions]] |
| 4. Item Pass/Fail Criteria | 4.1 Exit Criteria | [[Exit Criteria]] |
| 5. References | - | [[References]] |
| 6. Test Design Specifications | 6.1 Graphical User Interface (GUI) | [[GUI Test Specifications]] |
| 7. Detailed Test Cases | 7.1 GUI | [[Detailed GUI Test Cases]] |


### Test Cases 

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

</div>




# Detailed Test Cases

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
| **Cleanup**            | None                                                                                      |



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
| **Cleanup**            | None                                                                                      |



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
| **Cleanup**            | None                                                                                      |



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
| **Cleanup**            | None                                                                                      |


# BURADA 74 DEN İTİBAREN SİLİN BURAYI

### GUI.STRY.CNT.TW.02

<div align="center">

| Field | Details |
| --- | --- |
| TC_ID | GUI.STRY.CNT.TW.02 |
| Purpose | Don't shows the generated image story |
| Requirements | R29 |
| Priority | High |
| Estimated Time Needed | 5 seconds |
| Dependency | The users must be successfully logged in to their accounts. Test cases GUI.GEN.IMG.BTN, GUI.STRY.SWT.02 must be passed |
| Setup | Upload the DALLE api result to the application |
| Procedure | [A01] Go to story result page. [V01] Observe that there won't be a story about the image. |
| Cleanup | - |

</div>

### GUI.SHR.RB.01

<div align="center">

| Field | Details |
| --- | --- |
| TC_ID | GUI.SHR.RB.01 |
| Purpose | Shows the artwork to all users |
| Requirements | R28, R29 |
| Priority | Medium |
| Estimated Time Needed | 10 seconds |
| Dependency | The users must be successfully logged in to their accounts. Test cases GUI.GEN.IMG.BTN must be passed |
| Setup | Wait to upload the DALLE api result to the application. Wait to upload the GPT api result to the application |
| Procedure | [A01] Go to story result page. [A02] Click the public radio button. [V01] Observe that the radio button color is set by seeing change of the color and the shape. |
| Cleanup | - |

</div>

### GUI.SHR.RB.02

<div align="center">

| Field | Details |
| --- | --- |
| TC_ID | GUI.SHR.RB.02 |
| Purpose | Shows the artwork to followers |
| Requirements | R28, R29 |
| Priority | Medium |
| Estimated Time Needed | 10 seconds |
| Dependency | The users must be successfully logged in to their accounts. Test cases GUI.GEN.IMG.BTN must be passed |
| Setup | Wait to upload the DALLE api result to the application. Wait to upload the GPT api result to the application |
| Procedure | [A01] Go to story result page. [A02] Click the private radio button. [V01] Observe that the radio button color is set by seeing change of the color and the shape. |
| Cleanup | - |

</div>

### GUI.TAG.DSPLY.TW

<div align="center">

| Field | Details |
| --- | --- |
| TC_ID | GUI.TAG.DSPLY.TW |
| Purpose | Shows the artwork tag |
| Requirements | R28, R29 |
| Priority | Low |
| Estimated Time Needed | 2 seconds |
| Dependency | The users must be successfully logged in to their accounts. Test cases GUI.GEN.IMG.BTN must be passed |
| Setup | Wait to open the story generation result page load |
| Procedure | [A01] Go to story result page. [V01] Observe that the tag is seen inside the text view. |
| Cleanup | - |

</div>

### GUI.SHR.BTN

<div align="center">

| Field | Details |
| --- | --- |
| TC_ID | GUI.SHR.BTN |
| Purpose | Shares the artwork with third-party apps |
| Requirements | R28, R29 |
| Priority | Low |
| Estimated Time Needed | 20 seconds |
| Dependency | The users must be successfully logged in to their accounts. Test case GUI.GEN.IMG.BTN, GUI.STRY.CNT.TW.01 must be passed |
| Setup | Wait to open the story generation result page load |
| Procedure | [A01] Go to story result page. [A02] Click the shareButton. [A03] Choose any third-party app. [V01] Observe that the artwork will be send to the selected app. |
| Cleanup | - |

</div>

### GUI.SND.BTN

<div align="center">

| Field | Details |
| --- | --- |
| TC_ID | GUI.SND.BTN |
| Purpose | Saves the artwork her/his profile along with the firebase |
| Requirements | R28, R29, R31 |
| Priority | High |
| Estimated Time Needed | 30 seconds |
| Dependency | The users must be successfully logged in to their accounts. Test case GUI.GEN.IMG.BTN must be passed |
| Setup | Wait to open the story generation result page load |
| Procedure | [A01] Go to story result page. [A02] Click the sendButton. [V01] Observe that the artwork will be saved both to the profile page and the firebase. |
| Cleanup | - |

</div>