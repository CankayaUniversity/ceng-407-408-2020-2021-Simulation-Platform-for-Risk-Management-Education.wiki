# **1. INTRODUCTION**
## **1.1    Version Control**
-----
-----

## **1.2 Overview**
HRSm use case: Tests will be made in accordance with the use of human resources and manager, who are the users of the specified features of SRS and SDD. 

## **1.3 Scope**
This document includes the test plan corresponding to the test plan of use cases, test design specifications and test cases.

------
------

# **2. FEATURES TO BE TESTED**

This section lists and gives a brief description of all the  components to be tested such as animations, widgets,buttons etc. For each component there will be a Test Design Specification added at the end of this document.

## **2.1 Graphical User Interface (GUI )**

 In this project graphical user interface components are used and are divided into 7 parts which options, Login, Profile, Admin add/delete questions, Training, office and office team mode. Each part of the GUI also contains smaller parts. GUI part contains testing of the functions of GUI components which are utilized in the project such as panels, buttons , etc. 

## **2.2 Training Mode**

This part includes test cases and test plans for Training Mode. This part includes test cases and test plans for Training Mode. Training Mode includes a quiz panel and practice scene. The expectation from participants is to understand how to take a quiz and use the buttons.

## **2.3 Office Mode**

This part includes test cases and test plans for Office Mode.  In this mode, participants shall explore and interact with the virtual world. Moreover, the user must  take the quizzes. Testing of the stated requirements will be formed in this document. HRSim: Human Resource Simulation VR in Office mode Conditions.

## **2.4 Office-Team  Mode**

This part includes test cases and test plans for Office Team Mode.  In this mode, participants shall explore the environment with the virtual team with the virtual world. Moreover, the user must take the quizzes. Testing of the stated requirements will be formed in this document. HRSim: Human Resource Simulation VR in Office-Team mode Conditions.

# **3. ITEM PASS/FAIL CRITERIA**

## **3.1 PASS Criteria**

* Some conditions of testing the product are considered successful.  These are:
* 100% of the test cases are executed.
* 95% of the test cases passed.
* Interval between %90 and %95 rate of the test case is tolerable.
* All High and Medium Priority test cases passed.

## **3.2 FAIL Criteria**

If the rate of the test case is less than 90%, the test is failed.
 
# **4. REFERENCES**
[1] Group13_SRS, December of 2, 2020
[2]Group13_SDD, December of 24,2020

# **5. TEST DESIGN SPECIFICATIONS**

## **5.1    Graphical User Interface(GUI)**

### **5.1.1 Subfeatures to be tested**

### **5.1.1.1  Start Button (GUI.Start_BTN)**
Participants can select a simulation mode with selecting the “Start” button. After the start button is selected, a panel is displayed which includes three different simulation mode buttons. If a user's first time to open  directly to the simulation, training mode will be started.

### **5.1.1.2  Login as Admin (GUI.Start_LA)**
Admin have to login to the system by entering a password for being able to add/delete/change questions of the quizzes.

### **5.1.1.3 Exit Button (GUI.Ext_BTN)**
Participant can close the application with selecting “Exit” button

### **5.1.1.4 Forgot Password Button (GUI.FPB_BTN)**
A random generated password will be sent by email and the current database will be refreshed.

### **5.1.1.5  Pause Button (GUI.PAU_BTN)**
Users can pause simulation by clicking the “Pause” button.

### **5.1.1.6 Continue Button (GUI.CNT_BTN)**
Users can continue simulation by clicking the “Continue” button. 

### **5.1.1.7 Change Volume Settings Button (GUI.CVS_BTN)**
Users can adjust volume by clicking the “Volume Setting” button.

### **5.1.1.8 Start Over Button (GUI.SO_BTN)**
Users can start over quizzes by clicking the “Start Over” button.

### **5.1.1.9 Display Instructions Button (GUI.DI_BTN)**
Users can gain information about how to use the simulation by clicking the  “Display Instruction” button. This button displays a panel which contains instructions about how to use the simulation and VR. 

### **5.1.1.10 Exit Button (GUI.Ext_BTN)**
Participants can close the current window by selecting the “Exit” button.

### **5.1.1.11 See the assignments result Button (GUI.STAR_BTN)**
Users can see the assignment results  by clicking the “assignment result” button.

### **5.1.1.12 Start the quiz Button (GUI.STQ_BTN)**
Users can start the quiz by clicking “ Start the quiz Button”.

### **5.1.1.13 See the team score that were enrolled Button (GUI.STSTWE_BTN)**
Users can see the team score by clicking the “See the team score that were enrolled” button.

### **5.1.1.14 See the teams Button (GUI.STB_BTN)**
Admin and users can see the team members by clicking “See the teams button”.

### **5.1.1.15  Add Questions Button (GUI.AQB_BTN)**
Admin can add questions by clicking “Add Questions Button”. 

### **5.1.1.16 Delete Questions Button (GUI.DQB_BTN)**
Admin can delete questions by clicking “Delete Questions Button”.

### **5.1.1.17 Update Questions Button (GUI.UQB_BTN)**
Admin can update questions by clicking the “Update Questions” button.

### **5.1.1.18 See all the score of the Participants Button(GUI.SASOP_BTN)**
Admin can see all the score of the users by clicking the “See all Score of the Participant” button.

### **5.1.1.19 Edit Button (GUI.EDT_BTN)**
Users can edit profiles by clicking the “Edit” button.

### **5.1.1.20 Edit the team Button (GUI.EDTT_BTN)**
Admin can edit the team by clicking “Edit the Team Button”.

### **5.1.1.21 Create New Team Button (GUI.CNTB_BTN)**
Admin can create a new team by clicking “Create New Team Button”.

### **5.1.1.22 Delete the Team Button (GUI.DTB_BTN)**
Admin can delete the team by clicking “Delete the Team Button”.

### **5.1.1.23 See the teams’ score Button (GUI.STSB_BTN)**
Users can see their own team score by clicking “See the teams’ score Button”.


### **5.1.2 Test Case**

-----

photos
-----


## **5.2 Training Mode**

### **5.2.1.1 Display Score Button (TM.DSB_BTN)**
The participants can see the score of the training button.

### **5.2.1.2 Display Options Button (TM.DOB_BTN)**
The Participant can see the continue, pause, volume, etc clicking via Options button.

### **5.2.1.3 Take Quiz Button (TM.TQB_BTN)**
The participant can take quizzes by clicking the take quiz button.

### **5.2.1.4 Answer Questions Button (TM.AQB_BTN)**
The participant can answer the question by clicking the answer question button.

### **5.2.1.5 Skip Training Button (TM.STB_BTN)**
The participant can click the skip training by clicking that button.

### **5.2.1.6 Exit Button (TM.EXT_BTN)**
The participant can exit from training mode by clicking the exit button.



## **5.2.2 Test Cases**


----
----

## **5.3 Office Mode**

### **5.3.1.1 Scenario Button (OM.SB_BTN)**
The participant can click the Scenario button to take a quiz.

### **5.3.1.2 Display Score Button (OM.DSB_BTN)**
The participant can display the scores that were taken by clicking the display score button.

### **5.3.1.3 Display Options Button (OM.DOB_BTN)**
The participant can see the options by clicking the display options button.

### **5.3.1.4 Chat Box Button (OM.CB_BTN)**
The participants see the questions inside of the chat box.

### **5.3.1.5 Next Button (OM.NB_BTN)**
The participants can pass the question by clicking the next button.

### **5.3.1.6 Take Quiz Button (OM.TQB_BTN)**
After clicking the scenario button, the participant can take a quiz by clicking the take quiz button.

### **5.3.1.7 Restart Button (OM.ReB_BTN)**
The participant can take the quiz by clicking the restart button.

### **5.3.1.8 Exit Button (OM.ExB_BTN)**
The participant can exit from current mode by clicking the exit button.

## **5.3.2 Test Cases**
---
---

## **5.4 Office-Team Mode**

### **5.4.1 Subfeatures to be tested**

### **5.4.1.1 Scenario Button (OTM.SB_BTN)**
The team can click the scenario button to take a quiz.

### **5.4.1.2 Take Quiz Button (OTM.TQB_BTN)**
The team will take the quiz by clicking the take quiz button.

### **5.4.1.3  Display Score Button (OTM.DSB_BTN)**
The team can see the scores by clicking the display score button.

### **5.4.1.4  Display Options Button (OTM.DOB.BTN)**
The team can see the options by clicking the options button.

### **5.4.1.5  Chat Box (OTM.CB)**
The team will see the questions inside of the chat box and will answer by clicking by a chat box.

### **5.4.1.6  Next Button (OTM.NB_BTN)**
The team can pass the question by clicking the next button.

### **5.4.1.7 Restart Button (OTM.RST_BTN)**
The team can take a quiz again by clicking the restart button.

### **5.4.1.8 Displaying Own Score Button (OTM.DOSB_BTN)**
The participant can see their own score inside of the team by clicking the display own score button.

### **5.4.1.9  Displaying Team Members Score Button (OTM.DTMSB_BTN)**
The team can see their core by clicking the display team members' score button.


### **5.4.2 Test Cases**

