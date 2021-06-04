# **1.Introduction**

## **1.1 Problem Definition**


Learning methods used in risk management today are limited to traditional methods. According to studies, the duration and rate of memorability of many traditional education methods in the audience is quite low. The listener can remember only 10% of the information after 72 hours. When impressive photo, video and story additions are made to educational tools, this rate rises to 35-40% within 72 hours. On the other hand, when methods such as simulation, gamification and animation, which are among the most impressive methods of experiential learning, are included in the learning process, the memorability duration of knowledge can be 80% even after 6 months. This also applies to risk management training.

This project aims to teach risk management to employees and interested parties through a simulation platform using innovative and modern methods. 

## **1.2 Purpose**

The main reason for creating this document is to explain the HR Risk Management System simulation with Virtual Reality Simulation. This project aims to develop an experiential learning method for business actors in risk management and increase the effectiveness and efficiency of corporate education. With this document, the purpose ,needs and solutions produced in response to these needs are explained in detail and clearly. 

## **1.3 Scope of Project**
This paper aims to clearly explain the project HR Simulation Platform for Risk Management Education Project. It basically includes the requirements scores received by users, and evaluating human resource employees’ performance. 
In this platform, human resources employees try to answer the questions contained in the simulation correctly by starting the simulation. At the end of the game, the user's score is determined according to the answers they answer and the scores of the questions. If she/he can reach a certain score, she/he can move from the level where she/he is located to the next level.
## **1.4 Definitions,Acronyms, and Abbreviations (Glossary)**

**SRS**: Software Requirements Specification
**HR**: Human Resource
**HR Employees**: Human Resource Employees

## **1.5 References**
_[1] IEEE Std 830-1998: IEEE Recommended Practice for Software Requirements Specifications. [Online]“http://cengproject.cankaya.edu.tr/wp-content/uploads/sites/10/2017/12/SRS-ieee-830-1998.pdf” _

## **1.6 Overview of the document**
This SRS document has been arranged so that every user working in the human resources department can easily understand and use the HR VR Simulation Platform for Risk Management Education.

Fundamentally, this document begins with a brief description of the problems.  After that, it proceeds with the specific solutions that we proposed. Furthermore, the diagrams of our solutions to visualize the solutions and the system fairly, non-functional and functional requirements, external interface requirements, limitations that may be encountered while developing software or hardware that may be insufficient.

# **2.Overall Description**
The general description of our project can be expressed as creating and managing VR simulation, developing a clear user interface to make the simulation understandable, logging in from the website to become a member, and providing an authentication mechanism to perform the above-mentioned tasks securely.

## **2.1 Product Perspective**

The aim of this project is to train employees working in the HR department of companies against possible risks through a VR simulation.
In our simulation project, there are two modes: training and office mode. It is intended to clearly explain to the user how to use the simulation with training mode.
 In Office mode, the user encounters questions selected from the question pool. The user tries to find the correct answers to these questions. The application user moves to the stage where they can perform their duties by going step by step on the recruitment process steps. After this part, the user is subjected to two different methods. The user encounters risks and hazards appropriate to the steps he or she has experienced in previous steps. By finding the correct control stage suitable for these risks and dangers, the user tries to get points. In the second method, a risk occurs at the stage in which the user is concerned. The user is asked questions to prevent this risk, and the user tries to eliminate the risk by answering these questions correctly.

### **2.1.1 Development Methodology**
For developing the project, we have planned to use a Waterfall development methodology where stakeholders and our advisor requirements are gathered at the beginning of the project. This methodology is used for long-term and structured projects because requirements  have already been determined, the product has been defined, and the resources to be used are specified already. 
There are some advantages of a Waterfall that is one of the easiest models to manage, because of its nature, each phase is already defined and has terminated. It relies on teams following a sequence of steps. Before the next steps of development, each step must be done.  For our project, another benefit is that when the product is ready, the product can be delivered to the user without any changes.

## **2.2 User Characteristics**
### **2.2.1 HR Employees**

Employees must be an employee in the department of HR.
Since the simulation language is Turkish, employees should understand and read the Turkish language.
Employees should know the basic level of computer usage.


## **2.3 Product Functions**
HR VR Simulation Platform for Risk Management Education implements functions required to meet the desired properties. All of these functions are necessary for the system to work regularly.

### **2.3.1 Process Data**

Our data is about scores and assignments that include different recruitment questions and psychological test questions and their answers. The user's score is determined by the functions used in the game engine and the points belonging to the questions. These management tasks are the basis feature of the simulation. 

## **2.4 Constraints,Assumptions and Dependencies**

**Regularity Policies:**
Users must be part of the company that owns the product and must be a human resources employee. 
**Hardware limitation:**
Our simulation will work on each operating system. User must own VR device.(Oculus Quest 2)
# **3. Requirement Specification**

This project has some defined functional/non-functional requirements about the modes and users to be executed.

## **3.1 External Interface Requirement**
This section specifies hardware, software that a system or component should interface with.

### **3.1.1 User Interfaces**
Whole of the users will see the same page when they enter the simulation. On this page, the user can start a game or exit from the application.

Later on the entry page, users will see the interface. This interface includes different tabs according to their role types. These tabs can be named as;New Game Tab,Continue Tab,Change Volume Tab,Exit Tab. These tabs can be explained in detail as:

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/giri%C5%9F.jpeg)
### **3.1.1.1 New Game Tab**
With this tab, the user can start a new game.
### **3.1.1.2 Continue Tab**
With this tab, the user can resume the game from where it left off.
### **3.1.1.3 Change Volume Tab**
With this tab, the user can make changes to the game's sound settings according to their wishes.
### **3.1.1.4 Exit Tab**
The user can close the application with this tab.


### **3.1.2 Hardware Interfaces**
This application will run on computers. The simulation will be played using a VR headset.  
### **3.1.3 Software Interface**
This application will run on computers regardless of operating system. 
### **3.1.4 Communication Interfaces**
The application will use the HTTP protocol for access over the internet. The Web-side of the project will be connected to the internet through Wi-Fi or 3G.
## **3.2 Functional Requirement**
## **3.2.1 Options Menu Use Case for Setting:**
Buttons:

* _Pause_

* _Continue_

* _Change Volume Settings_

* _Start Over_

* _Display Instructions_

* _Exit_


Diagram:

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/fig1.png)

**Brief Description:**
-----------------------
As seen in figure 3 user option menu use case diagram. When the user enters training, office mode or office team mode within the system, he/she can display the options menu. Users can click on  Pause, Continue, Change Volume Settings,Start over, Display Instructions, and exit the Options menu.
Step by Step Description:

* The user must click the pause button to stop the simulation. 
* The user must click the continue button to resume the simulation from where it left off. 
* If the user clicks on the Change Volume Settings button, a voice panel is displayed on the screen.
* The user can increase the volume by selecting the plus sign “+” button.
* The user can decrease the volume by selecting the minus sign “-” button. 
* If the user clicks on  the start over button, the simulation will restart from first level.
* If the user clicks on the display instructions button,  a panel that shows the instructions of the simulation is displayed. 
* If the user clicks on the exit button, simulation will end and the main menu will be seen. 


### **3.2.2 Training Mode Use Case:**

**Buttons:**

* _Display Options_
* _Go back to main menu_
* _Skip Training_
* _Exit_


	
**Diagram:**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/fig2.png)
Figure 2

### **Brief Description:**
This mode is intended to teach office mode for users who have not used the simulation before or want to remember how to use it. There will be a preview of the quiz that the user will be subject to and how to use the application with instructions will be explained. In the preview of the quiz, the user will try to answer the questions asked to her/him with instructions.


### **Step by Step Description:**
* First, if the user receives a quiz for the first time, training mode comes automatically. If the user does not take the first quiz, the user can select the skip training button.
* The user can view the settings by clicking the display options button.
* When training mode starts, the user faces questions that are in office mode.
* After the user answers the questions by clicking on check-boxes under them in the quiz with the instructions, the training mode ends.
* After completing this mode, the user can switch to office mode using the switch office mode button if he wants, or join training mode again with the restart button.
* Finally, the user can see his/her own score by clicking the displaying score button at the end of the quiz.
* If the  employee clicks on the exit button, the employee will log out and the login page will come to display.

### **3.2.3 Office Mode Use Case:**

## **Buttons:**
* _Continue_
* _New Game_
* _Display Options_
* _Change Volume Settings_
* _Next_
* _Previous_
* _Finish_



**Diagram:**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/fig3.png)

**Figure 7: Office Use Case**


## **Brief Description: **
In office mode, the user is asked several questions selected from the questions in the question pool on topics such as business instructions, duties and responsibilities. After the user answers these questions, the application user is tested by two different methods. The first method shows several risks/hazards related to the process step experienced by the application user, from the risks/hazards previously included in the risk pool. The user tries to eliminate the risks by finding the correct control. In the second method, a risk occurs in the area where the user is located (selected from the risks in the risk pool) . The user is asked what to do to prevent this. Scoring is done according to the correct and incorrect answers of the user.

## **Step by Step Description:**
* The user encounters questions.
* The app user answers the questions by clicking on the check-box under the answer they find correct, and their answers are scored.
* The user can switch to the next step with the next button.
* The user can switch to the previous step with the previous  button.
* The application user moves to the stage where they can perform their duties by progressing through the process steps of the recruitment process.
* The first method shows several risks from the risks in the risk pool.
* To avoid these risks, the user is asked to find the correct control activity option.
* If the user has found the right option, the danger is eliminated. If the user does not find the correct option, the danger becomes a risk. The user is given a point.
* Corrective control activities are shown to the user.
* If the user has found the correct control, the risk is reduced or eliminated. The user is given a point.
* The user can view the options from the display options button.
* After the user has finished the quiz or when answering the quiz, he / she can enter the quiz again using the restart button if he / she wishes.
* If the employee clicks on the finish button, quiz ends.
* The user can start a new game by clicking on the new game button.

## **3.3 Non­functional Requirements**

### **3.3.1 Performance Requirement**
Simulation design must run smoothly without any latency to keep the level of immersion high. This requirement depends on the various features of the user's computer. Minimum requirements are  listed below.

* CPU:Intel® Core™ i5-4590 equivalent  or better
* GPU:NVIDIA GeForce GTX 1050 Ti ,AMD Radeon R9 290 equivalent or better
* RAM:4GB of system memory
* Video Output: HDMI 1.4, DisplayPort 1.2 or newer
* USB port:1x USB 2.0 or better port 
* Operating System: Windows 10 (64-bit), Ubuntu 16.10 equivalent operating systems or better versions
## **3.4 Software System attributes**
 
### **3.4.1 Portability**
* This simulation was designed using Unreal Engine 4. 
* This project can run on all types of computer platforms, including Windows, Linux and MAC. 
* This project works in harmony with virtual reality glasses such as Samsung Gear VR,Sony Playstation VR and Oculus Rift.

### **3.4.2 Performance**
Objects, which are not seen by the user, should not be rendered until the user sees the object.
Animations of objects should not be executed until the user sees the object.
### **3.4.3 Usability**
Each quiz in training mode has various number questions and their scores calculated after choice has been made.
When the user has scored 60 points, the user earns a badge and is eligible to advance to the other stage.<
### **3.4.4 Adaptability **
After each new assignment, we need to save the results and make changes in the database because the scores of the people are important for evaluation.
### **3.4.5 Scalability**
According to the teams assigned by the administrator, the application can be used simultaneously by more than one person.

## **3.5 Safety Requirement**
VR glasses can lead to various problems in long term use. Therefore, the duration of use should not be ignored. VR glasses can sometimes lead to various side effects. The effects it “ gives'' are usually the effects that arise from the general effects of using glasses and show temporary properties. These are explained in the form of fatigue, ligament pain and nausea. In order to avoid damage to the glasses, it is necessary to pay close attention to the design and technology of the device. Both the image quality and the transitions of the images should be well adjusted and selected so as not to harm the eye. Because the image is three-dimensional, if there are no quality glasses, the eye has to make an effort to sharpen the image. The point to be noted is that in addition; when using VR glasses, there should be no objects that can be broken around.



# **4.References**
* [1]Cansu Hekim,Bekir Doğru,Zaman Safari,Hamid Siddiqi. Human Resource Management System SRS Document.  25.11.2011, [Online] . Available from: “Microsoft Word - SRS-innovasoft.doc (metu.edu.tr)” .[Latest Accessed: November 3rd 2020].
* [2] Sedanur DOĞAN, Nesil MEŞURHAN, Mert Ali GÖZCÜ. Simulacrum: Simulated Virtual Reality for Emergency Medical Intervention in Battle Field Conditions. 29/12/2016, [Online] . Available from: “SRS_Simulacrum_2ndEd.pdf (cankaya.edu.tr)” .[Latest Accessed: November 3rd 2020].
* [3]Jianhong (Cecilia) Xia, Craig Caulfield,David Baccarini and Shelley Yeo. Simsoft: A game for teaching project risk management .  2-3 February 2012. [Online] .  Available from: “xia.pdf (curtin.edu.au)” .[Latest Accessed: November 3rd 2020].
* [4]Zeynep Havva Dinç,Burak Aydemir,Mercan Boz, Zeliha Yılmaz.Software Requirements Specification Prepared by BlueQuoters for the project QuoteShot. Fall 2015­-2016 . [Online] . Available from: “ BlueQuoters-SRS.pdf (metu.edu.tr)” .[Latest Accessed: November 3rd 2020].
* [5] ReBox Requirement Engineering Box.  External Interface Requirements. [Online] .  Available from:” REBox - Requirement Engineering Box - Wiegers-Template (inesc-id.pt)” . [Latest Accessed: November 3rd 2020].
* [6]Software Testing Help. Features Of Functional Requirements And Non Functional Requirements. [Online] .  Available from: “Functional Requirements And Non Functional Requirements (softwaretestinghelp.com) “ [Latest Accessed: November 3rd 2020].
* [7]Wikipedia. Scalability .  [Online] .  Available from:”Scalability - Wikipedia” [Latest Accessed: November 3rd 2020].

