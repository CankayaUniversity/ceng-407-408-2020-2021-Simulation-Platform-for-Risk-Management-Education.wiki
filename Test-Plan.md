# **1. INTRODUCTION**

You can access full document as pdf -> [TEST PLAN]()
## **1.1    Version Control**
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/TEST_PLAN.pdf)
## **1.2 Overview**
HRSm use case: Tests will be made in accordance with the use of human resources and manager, who are the users of the specified features of SRS and SDD. 

## **1.3 Scope**
This document includes the test plan corresponding to the test plan of use cases, test design specifications and test cases.

| Acronym              | Definition                                      |
| ---------------------| ------------------------------------------------|
| GUI                  | Graphical User Interface (GUI)                  |
|TM                    | Training Mode                                   |
|OM                    | Office Mode                                     |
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
 
### **5.1.1.1 New Game Button (GUI.NG_BTN)**
Participants can start a new game by clicking the “New Game Button”.

### **5.1.1.2 Settings Button(GUI.Set_BTN)**
Participants can change settings by clicking “Settings Button”.

### **5.1.1.3 Quit Button (GUI.QT_BTN)**
Participants can close the application by selecting the “Quit” button.

### **5.1.1.4  Pause Button (GUI.PAU_BTN)**
Users can pause simulation by clicking the “Pause” button.

### **5.1.1.5 Continue Button (GUI.CNT_BTN)**
Users can continue simulation by clicking the “Continue” button. 

### **5.1.1.6 Change Volume Settings Button (GUI.CVS_BTN)**
Users can adjust volume by clicking the “Volume Setting” button.

### **5.1.1.7 Display Instructions Button (GUI.DI_BTN)**
Users can gain information about how to use the simulation by clicking the  “Display Instruction” button. This button displays a panel which contains instructions about how to use the simulation and VR. 

### **5.1.1.8 Exit Button (GUI.Ext_BTN)**
Participants are redirected to the main level by selecting the “Exit” button.


### **5.1.2 Test Case**

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|GUI.NG_BTN_BTN.01  |3.2           | H        | Click on the “New Game” button. It will start the office game mode.|


| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|GUI.Set_BTN_BTN.01 |3.2           | H        |Click on the “Settings” button. The volume settings will appear.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|GUI.QT_BTN_BTN.01  |3.2           | H        |Click on the “Quit Button” button.The program will be terminated.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|GUI.Pau_BTN_BTN.01 |3.2           | H        |Click on the “Pause” button.The game will be stopped.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|GUI.CNT_BTN_BTN.01 |3.2           | H        |Click on the “Pause” button.The game will be stopped.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|GUI.CVS_BTN_BTN.01 |3.2           | H        |Click on the “Change Volume Settings” button. It will increase/decrease volume.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|GUI.DI_BTN_BTN.01  |3.2           | H        |Click on the “Display Instruction ” button. It will show the vr manual instruction.|


| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|GUI.Ext_BTN.01     |3.2           | H        |Click on the “Exit” button, then the panel will be closed.|


## **5.2 Training Mode**

### **5.2.1.1 Display Options Button (TM.DOB_BTN)**
The Participant can see the continue,pause, volume, etc clicking via Options button.

### **5.2.1.2 Display Instruction Button (TM.DIB_BTN)**
Users can gain information about how to use the simulation by clicking the  “Display Instruction” button. This button displays a panel which contains instructions about how to use the simulation and VR. 

### **5.2.1.3 Skip Training Button (TM.STB_BTN)**
The participant can click the skip training by clicking that button.

### **5.2.1.4 Exit Button (TM.EXT_BTN)**
The participant can exit from training mode by clicking the exit button.


## **5.2.2 Test Cases**

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|TM.DOB_BTN.01      |3.2           | H        |Click on the “Display Options” button, the participant will see the options panel.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|TM.DIB_BTN.01      |3.2           | H        |Click on the “Display Instruction ” button. It will show the vr manual instruction.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|TM.STB_BTN.01      |3.2           | H        |Click on the “Skip training” button, the training will be terminated and the main panel will be displayed.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|TM.EXT_BTN.01      |3.2           | H        |Click on the “Exit” button, the main panel will be displayed.|


## **5.3 Office Mode**

### **5.3.1.1 Display Options Button (OM.DOB_BTN)**
The participant can see the options by clicking the display options button.

### **5.3.1.2 Question Index Button (OM.QIB_BTN)**
Users go to the question with the same index number with this button. 

### **5.3.1.3   Finish Button (OM.F_BTN)**
Users can finish the Quiz by clicking “Finish Button”.

### **5.3.1.4 Restart Button (OM.ReB_BTN)**
Users can reload the level.

### **5.3.1.5 Quit Button (OM.QTB_BTN)**
Participants can close the application by selecting the “Quit” button.

### **5.3.1.6 Check Box Quiz One(OM.CBWO_BTN)**
With this button, the user selects the correct option in the Quiz1.

### **5.3.1.7 Check Box Quiz Two(OM.CBQT_BTN)**
With this button, the user selects the correct option in the Quiz2.

### **5.3.1.8 Check Box Quiz Three(OM.CBQH_BTN)**
With this button, the user selects the correct option in the Quiz3.

### **5.3.1.9 Check Box Quiz Four(OM.CBQF_BTN)**
With this button, the user selects the correct option in the Quiz4.

### **5.3.1.10 Check Box Quiz Five(OM.CBQFI_BTN)**
With this button, the user selects the correct option in the Quiz5.

### **5.3.1.11 Next Button (OM.N_BTN)**
By clicking to the “Next Button”, the user can move on to the next question.

### **5.3.1.12 Previous Button (OM.P_BTN)**
By clicking to the “Previous Button”, the user can move on to the previous question.

### **5.3.1.13 Switch To Office Mode (OM.SOM_BTN)**
The user can switch to office mode with this button.

## **5.3.2 Test Cases**

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|OM.DOB_BTN.01      |3.2           | H        |Click on the “Display Option” button,  The participant can see the options.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|OM.QIB_BTN.01      |3.2           | H        |Click on the “Question Index” button, Users go to the question with the same index number.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|OM.F_BTN.01        |3.2           | H        |Click on the “Finish” button, Users can finish the Quiz.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|OM.ReB_BTN.01      |3.2           | H        |Click on the “Restart” button, users can reload the level.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|OM.QTB_BTN.01      |3.2           | H        |Click on the “Quit” button, Participants can close the application.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|OM.CBWO_BTN.01     |3.2           | H        |Click on the “Check Box Quiz One” button, the user selects the correct option in the Quiz1.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|OM.CBQT_BTN.01     |3.2           | H        |Click on the “Check Box Quiz Two” button, the user selects the correct option in the Quiz2.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|OM.CBQH_BTN.01     |3.2           | H        |Click on the “Check Box Quiz Three” button, the user selects the correct option in the Quiz3.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|OM.CBQF_BTN.01     |3.2           | H        |Click on the “Check Box Quiz Four” button, the user selects the correct option in the Quiz4.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|OM.CBQFI_BTN.01    |3.2           | H        |Click on the “Check Box Quiz Five” button, the user selects the correct option in the Quiz5.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|OM.N_BTN.01        |3.2           | H        |Click on the “Next” button, the user can move on to the next question.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|OM.P_BTN.01        |3.2           | H        |Click on the “Previous” button, the user can move on to the previous question.|

| TC ID             | Requirements | Priority | Scenario Description |
|-------------------| ------------ | ---------| -------------------- |
|OM.SOM_BTN.01      |3.2           | H        |Click on the “Switch To Office Mode” button, the user can switch to office mode with this button.|


# **6.  Detailed Test Cases**

## **6.1 GUI.NG_BTN**

| TC_ID                | GUI.NG_BTN                              |
| ---------------------| --------------------------------------- |
| Purpose              | Starting the quiz                       |
|Requirements          | 3.2                                     |
|Priority              | High                                    |
|Estimated Time Needed | 1 Minutes                               |
|Dependency            | Add User test cases should pass.        |
|Setup                 | -                                       |
|Procedure             | [A01] Click on the “New Game” button.   |

## **6.2 GUI.Set_BTN**

| TC_ID                | GUI.Set_BTN                                                                                         |
| ---------------------| --------------------------------------------------------------------------------------------------|
| Purpose              | Opening the setting page.                                                                           |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | The settings page should be loaded.                                                                 |
|Setup                 | The volume setting should be loaded.                                                                |
|Procedure             | [A01] Go to the menu widget(buttons).                                                               |
|                      | [A02] Click on the “Settings” buttons.                                                              |
|                      | [V01] Observe that the settings widget is loaded successfully and the volume settings should appear.|
|Cleanup               | Exit                                                                                                |

## **6.3 GUI.QT_BTN**
| TC_ID                | GUI.QT_BTN                                                                                          |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Opening the setting page.                                                                           |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | The simulation should be terminated.                                                                |
|Setup                 | The simulation will be closed.                                                                      |
|Procedure             | [A01]  Click the “Quit” button from the main menu.                                                  |
|                      | [V01] The simulation program will be closed.                                                        |
|Cleanup               | Logout and Exit                                                                                     |

## **6.4 GUI.PAU_BTN.01**
| TC_ID                | GUI.PAU_BTN                                                                                         |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Pause the simulation.                                                                               |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 5 Minutes                                                                                           |
|Dependency            | The simulation should be terminated.                                                                |
|Setup                 | Simulation will pause.                                                                              |
|Procedure             | [A01]   Click the “Pause” button from the main menu.                                                |
|                      | [V01] The simulation program will be paused.                                                        |
|Cleanup               | Exit                                                                                                |

## **6.5 GUI.CNT_BTN.01**

| TC_ID                | GUI.CNT_BTN.01                                                                                      |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Simulation will continue.                                                                           |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 5 Minutes                                                                                           |
|Dependency            | The simulation should be terminated.                                                                |
|Setup                 | Users can adjust volume by clicking the “Volume Setting” button.                                    |             
|Procedure             | [A01]Click the “Continue” button from the main menu.                                                |
|                      | [V01]  The simulation program will continue.                                                        |
|Cleanup               | Exit                                                                                                |


## **6.6 GUI.CVS_BTN.01**

| TC_ID                | GUI.CVS_BTN.01                                                                                      |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Users can adjust volume.                                                                            |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 5 Minutes                                                                                           |
|Dependency            | The simulation should be terminated.                                                                |
|Setup                 | Changing the volume.                                                                                |             
|Procedure             | [A01] Go to the simulation page.                                                                    |
|                      | [A02] Click the “Volume Setting” button.                                                            |
|                      | [A03] Adjust the volume.                                                                            |
|                      | [V01]  Observe that volume adjusting is successful.                                                 |
|Cleanup               | Return to the previous page.                                                                        |


## **6.7 GUI.DI_BTN.01**

| TC_ID                | GUI.DI_BTN.01                                                                                       |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Displays a panel which contains instructions about how to use the simulation and VR.                |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 5 Minutes                                                                                           |
|Dependency            | Users should log in to the simulation.                                                              |
|Setup                 | Users get information about how to use the simulation.                                              |                                      
|Procedure             | [A01] Login to the simulation.                                                                      |
|                      | [A02] Click “Display Instructions Button.                                                           |
|                      | [V01] User displays the instructions.                                                               |
|Cleanup               | Exit.                                                                                               |

## **6.8 GUI.EXT_BTN.01**

| TC_ID                | GUI.EXT_BTN.01                                                                                      |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Closing the current page.                                                                           |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | Users should log in to the simulation.                                                              |
|Setup                 | Return to the main page.                                                                            |                                      
|Procedure             | [A01] Click the options button.                                                                     |
|                      | [A02] Click the exit button                                                                         |
|                      | [V01] observes that  the user must return to the main page.                                         |
|Cleanup               | Logout.                                                                                             |

## **6.9 TM.DOB_BTN.01**

| TC_ID                | TM.DOB_BTN.01                                                                                       |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Displaying the option panel.                                                                        |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | Simulation must be started.                                                                         |
|Setup                 | The user must be logged in.                                                                         |  |Procedure             | [A01] Click the “Display Options Button”.                                                           |
|                      | [V01] Option panel appears on the screen.                                                           |
|Cleanup               | Exit.                                                                                               |

## **6.10 TM.DIB_BTN**

| TC_ID                | TM.DIB_BTN                                                                                          |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Displaying instructions.                                                                            |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | The level should be loaded.                                                                         |
|Setup                 | -------                                                                                             |
|Procedure             | [A01] See the instruction button.                                                                   |
|                      | [V01]  observes that  the instruction can be seen.                                                  |
|Cleanup               | Logout                                                                                              |

## **6.10 TM.DIB_BTN**

| TC_ID                | TM.DIB_BTN                                                                                          |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Displaying instructions.                                                                            |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | The level should be loaded.                                                                         |
|Setup                 | -------                                                                                             |
|Procedure             | [A01] See the instruction button.                                                                   |
|                      | [V01]  observes that  the instruction can be seen.                                                  |
|Cleanup               | Logout                                                                                              |

## **6.11 TM .STB_BTN.01**

| TC_ID                | TM .STB_BTN.01                                                                                      |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Skipping the training mode.                                                                         |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | Simulation must be started.                                                                         |
|Setup                 | Users must enter training mode.                                                                     |
|Procedure             | [A01] Enter the training mode.                                                                      |
|                      | [A02] Click on the skip button.                                                                     |
|                      | [V01] Observe that the skip button must work and the current page must be the mode page.            |
|Cleanup               | Return to the main page.                                                                            |

## **6.12 TM .EXT_BTN.01**

| TC_ID                | TM .EXT_BTN.01                                                                                      |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Exit from the training mode.                                                                        |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | Simulation must be started.                                                                         |
|Setup                 | Users must be entered training mode.                                                                |
|Procedure             | [A01] Go to training mode.                                                                          |
|                      | [A02] Click on the exit button.                                                                     |
|                      | [V01] Observe that the skip button must work and the current page must be the main page.            |
|Cleanup               | Return to the main page.                                                                            |

## **6.13 OM.DOB_BTN.01**

| TC_ID                | OM.DOB_BTN.01                                                                                       |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Access to options.                                                                                  |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | Simulation must be started.                                                                         |
|Setup                 | Users must be entered training mode.                                                                |
|Procedure             | [A01]Click on the options button.                                                                   |
|                      | [V01]  Observe that the options appear on the screen                                                |
|Cleanup               | Return to the main page.                                                                            |

## **6.14 OM.QIB_BTN.01**

| TC_ID                | OM.QIB_BTN.01                                                                                       |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Display the questions in the desired number.                                                        |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | The user must have started Office mode.                                                             |
|Setup                 | The user must be in the quiz widget.                                                                |
|Procedure             | [A01] Click on the button with the number of questions written on it.                               |
|                      | [V01]  Observe that the desired index problem is reflected on the screen.                           |
|Cleanup               | Return the previous situation.                                                                      |

## **6.15 OM.F_BTN.01**

| TC_ID                | OM.F_BTN.01                                                                                         |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Quiz finish.                                                                                        |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | The user must have started Office mode.                                                             |
|Setup                 | The user must be in the quiz widget.                                                                |
|Procedure             | [A01] Click on the finish button.                                                                   |
|                      | [V01] The relevant message is listened to.                                                          |
|Cleanup               | Return the previous situation.                                                                      |

## **6.16 OM.ReB_BTN.01**

| TC_ID                | OM.ReB_BTN.01                                                                                       |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Reload the current level.                                                                           |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | The user must have started Office mode.                                                             |
|Setup                 | -                                                                                                   |
|Procedure             | [A01]  Click on the restart button.                                                                 |
|                      | [V01] Observe that the found level starts again.                                                    |
|Cleanup               | Return the previous page.                                                                           |

## **6.17 OM.QTB_BTN.01**

| TC_ID                | OM.QTB_BTN.01                                                                                       |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Complete closure of the app.                                                                        |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | The user must have started the game.                                                                |
|Setup                 | -                                                                                                   |
|Procedure             | [A01]Click on the quit button.                                                                      |
|                      | [V01] Observe that the game close.                                                                  |
|Cleanup               | Return the previous page.                                                                           |

## **6.18 OM.CBWO_BTN.01**

| TC_ID                | OM.CBWO_BTN.01                                                                                      |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              |   Selecting the correct option for the Quiz1.                                                       |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | The user must have started Office mode.                                                             |
|Setup                 | The user must be in the quiz widget.                                                                |
|Procedure             | [A01]Enter office mode.                                                                             |
|                      | [A02] Select the correct option for the Quiz2.                                                      |
|                      | [V01]  Observe that the button for selecting the correct option for the Quiz 1 should work.         |
|Cleanup               | Return the previous page.                                                                           |


## **6.19 OM.CBQT_BTN.01**

| TC_ID                | OM.CBQT_BTN.01                                                                                      |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Selecting the correct option for the Quiz2.                                                         |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | The user must have started Office mode.                                                             |
|Setup                 | The user must be in the quiz widget.                                                                |
|Procedure             | [A01]Enter office mode.                                                                             |
|                      | [A02]Select the correct option for the Quiz2.                                                       |
|                      | [V01] Observe that the button for selecting the correct option for the Quiz 2 should work.          |
|Cleanup               | Return the mode page.                                                                               |

## **6.20 OM.CBQH_BTN.01**

| TC_ID                | OM.CBQH_BTN.01                                                                                      |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Selecting the correct option for the Quiz3.                                                         |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | The user must have started Office mode.                                                             |
|Setup                 | The user must be in the quiz widget.                                                                |
|Procedure             | [A01]Enter office mode.                                                                             |
|                      | [A02]Select the correct option for the Quiz3.                                                       |
|                      | [V01] Observe that the button for selecting the correct option for the Quiz 3 should work.          |
|Cleanup               | Return the mode page.                                                                               |

## **6.21 OM.CBQH_BTN.01**

| TC_ID                | OM.CBQH_BTN.01                                                                                      |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Selecting the correct option for the Quiz4.                                                         |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | The user must have started Office mode.                                                             |
|Setup                 | The user must be in the quiz widget.                                                                |
|Procedure             | [A01]Enter office mode.                                                                             |
|                      | [A02]Select the correct option for the Quiz4.                                                       |
|                      | [V01] Observe that the button for selecting the correct option for the Quiz 4 should work.          |
|Cleanup               | Return the mode page.                                                                               |


## **6.22 OM.CBQH_BTN.01**

| TC_ID                | OM.CBQH_BTN.01                                                                                      |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Selecting the correct option for the Quiz5.                                                         |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | The user must have started Office mode.                                                             |
|Setup                 | The user must be in the quiz widget.                                                                |
|Procedure             | [A01]Enter office mode.                                                                             |
|                      | [A02]Select the correct option for the Quiz5.                                                       |
|                      | [V01] Observe that the button for selecting the correct option for the Quiz 5 should work.          |
|Cleanup               | Return the mode page.                                                                               |

## **6.23 OM.CBQH_BTN.01**

| TC_ID                | OM.CBQH_BTN.01                                                                                      |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Moving on to the next question.                                                                     |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | The user must have started Office mode.                                                             |
|Setup                 | The user must be in the quiz widget.                                                                |
|Procedure             | [A01]Enter office mode.                                                                             |
|                      | [A02] Select “Next” button.                                                                         |
|                      | [V01] Observe that the “Next” button should work and the following question appears.                |
|Cleanup               | Return the mode page.                                                                               |

## **6.24 OM.P_BTN.01**

| TC_ID                | OM.P_BTN.01                                                                                      |
| ---------------------| ----------------------------------------------------------------------------------------------------|
| Purpose              | Moving on to the next question.                                                                     |
|Requirements          | 3.2                                                                                                 |
|Priority              | High                                                                                                |
|Estimated Time Needed | 1 Minutes                                                                                           |
|Dependency            | The user must have started Office mode.                                                             |
|Setup                 | The user must be in the quiz widget.                                                                |
|Procedure             | [A01]Enter office mode.                                                                             |
|                      | [A02] Select the “Previous” button.                                                                 |
|                      | [V01] Observe that the “Previous” button should work and the following question appears.                |
|Cleanup               | Return the mode page.                                                                               |
