# **1.INTRODUCTION**

The aim of the project is to teach the solution of these risks by considering the risks that may occur in recruitment of people working in human resources. In this way, human resource employees know how to act with the same risks in real life.

## **1.1 Purpose**

This SDD aims to implement the details of the project titled "HR Risk Management System with Virtual Reality Simulation".
Users of the product are HR employees. Simulation includes the choices that employees will make to eliminate some of the risks they will face while working. We offer users an environment that contains objects from real offices that should be when recruiting in an office environment.
The HR simulation project aims to design "teaching the risks that may arise in the recruitment process" as both a standalone application and a VR system that includes realistic scenarios. The simulation includes 3 different modes: education, office, Office Suite mode. The purpose of the Training Mode is to guide the user on how to use the simulation. In this mode, it teaches you how to choose from a few questions. If the user is playing for the first time, the simulation starts with the training mode, and if it is not the first time, they can choose one of the 3 modes instead of the training mode. The purpose of office mode is to measure risk management by asking users questions such as job instructions, duties, and responsibilities. The purpose of the office-team mode is to teach the teams, created by the manager, by playing simulation together. Assignment information is kept in each mode in the database.
To give a better understanding, this SDD includes numerous diagrams such as activity diagram, block diagram, and UML diagram of the project.
	
## **1. 2 Scope**

In this SDD document, it is clear and detailed how the project was designed. The simulation environment in the project and the events that occur in this created environment are created using Unreal Engine. Creating figures, organizing the educational environment ,testing where the HR employee will be subjected, and providing VR support will be provided using the Unreal Engine game engine. Unreal Engine is an open source game development engine. Unreal Engine can work with many operating systems such as Windows, Linux and IOS. Although multiple factors were effective in selecting Unreal Engine for our project, one of the most important factors was that it provided high quality graphics performance. The second most important factor is the blueprint feature that Unreal Engine provides. Thanks to this feature, we can save time and effort, and provide better access to visual debugging. Since we will use VR technology in our project, we aimed to achieve the best quality. In terms of image quality, Unreal Engine has proven itself on most platforms and devices. Rendering technology is fairly fast in Unreal Engine. Considering all the reasons mentioned, Unreal Engine was the best option for our project as a game engine.

For the script part of our project , it mainly consists of C++ scripts. C++ is a high-performance ,object-oriented programming language that runs on many platforms. Because all members of our group are familiar with C++ and Unreal Engine uses the C++ language, we chose this language as the main programming language of our project.

The user can use three different modes. The first mode is a kind of training mode for users who use the simulation for the first time. Users try to answer the quiz by following the instructions. The second mode is office mode. In this mode, users answer the quiz without instructions. Answer the questions they face by selecting the answer they think is correct from the answer panel. In this section , users can see their scores from the score panel. In the third mode, users can join the quiz as a team. As a team, they can view the score of the quiz they answered from the score panel. Users can edit their own profiles from the GameMaster page and view their own information.

## **1.3 Glossary**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/glossary.JPG)

## **1. 4 Overview of Document**

The summary of our document is listed below.
In section2, we talked about the database, its design and diagram, and explained the operation of our application and the modes available in our application.
In Section3, we talked about our objects in our simulation in the environment design section and the user interface in our gui design section. We also talked about the sound arrangements of the application and the quizzes that are the main application of our project.
Section 4 is about the environment. We have shown the sample outline of the environment from the prototype and have described the scenario.
We attached our references to Section5. 

## **1.5 Motivation**

We are a group interested in artificial intelligence, VR simulation and Unreal Engine fields. For VR image quality, we found it appropriate to work with the Unreal engine engine in this project. We have also taken an Unreal Engine course for this project. We purchased VR glasses to include virtual reality technologies in our project.

# **2. SYSTEM DESIGN AND ARCHITECTURE DESIGN**

## **2.1 Simulation Design Approach**

To develop this simulation, we planned to use the waterfall development methodology that allows for step-up and control. We set a schedule with deadlines for each development phase, and this project progresses one by one through the development process model phases without any disruption. Although the current stage designs, it is almost complete in this process. Our project team participates at least 4 days a week and at least 1 hour to complete these stages. The next step, the implementation part will be done through the documents we have created.

### **2.1.1 Class Diagram**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/classdiagram.JPG)

## **2.2 Architecture Design of Simulation**

### **2.2.1 Login Management**
**_Summary:_** This system is only used by manager and the employees working in the Human resources department. The user must login otherwise the user cannot access the application. 

**_Actor:_** Manager, HR employees

**_Preconditions:_** User must run the simulation.

**_Basic Sequence:_**

1. Users must be added to the system by the manager otherwise he/she cannot access.
2. Users should login to the system using the given company email address  and password.

**_Exception:_**  Database connection can be failed because of low bandwidth.

**_Post Condition:_** There is no post condition.

**_Priority:_**  High


### 2.2.2 Options Management

**_Summary:_** The user can pause the simulation, resume the game from where it left off, change the audio settings, view the instructions, and start the game over.

**_Actor:_** HR employees

**_Preconditions:_** The user must have started the program, logged in to the system, and selected the options button.

**_Basic Sequence:_**

1.The user can pause the simulation by selecting the options button.
2.The user can resume the simulation by selecting the continue button.
3.The user can change the sound settings of the simulation by selecting the change volume settings button.
4.The user can select the display instructions button and view the instructions.
5.The user can exit the simulation by selecting the exit button.

**_Exception:_** None

**_Post Condition:_** None

**_Priority:_** Medium

### **2.2.3 Profile Management**

**_Summary:_**  Users can view their profiles and make changes in certain areas. Manager can delete profiles of users, create profiles for new users and make changes in some areas. 

**_Actor:_** Manager, HR employees

**_Preconditions:_** User must be logged in.

**_Basic Sequence:_**

**_For Admin:_**

1. Admin can create new users and manage with their profile information.
2. Admin can edit whole information about employees except assignment information.
3. Admin can add new questions, delete questions, and edit questions.
4. Admin can view users' scores.
5. Admin can create teams, add new team members, delete teams, delete team members.
6. Admin can view team scores, team members and their own scores.
7. Admin can exit from profile using the exit button.

**_For Users:_**

1. Users can edit every information except  name,surname and assignment scores.
2. Users can view assignment scores.
3. The user can view which team user is in, team sports and user’s own score.
4. Users can exit from profile using the exit button.

**_Exception:_** Database connection may be lost, but data is not lost with synchronization and user information can be saved later.

**_Post Condition:_** User must be logged in and clicks on the profile button.

**_Priority:_** Medium

### **2.2.4 Training Mode**

**_Summary:_** This system is used by the user. User can display scores, display options, take quizzes, answer questions, skip training, switch to the office mode and exit.

**_Actor:_** HR employees

**_Preconditions:_** The user must have started the program, logged in to the system and selected training mode.

**_Basic Sequence:_**

The quiz will be started when the user starts training mode.
The user can answer questions by following the instructions.
The user can complete the training mode and switch to office mode with the switch office mode button at the end.
The user can pass the training with the skip training button.
The user can view the score using the display score button.
The user can view the options by selecting the display options button.
The user can exit training mode with the exit button.

**_Exception:_** None

**_Post Condition:_** None

**_Priority:_** Medium

### **2.2.5 Office Mode**

**_Summary:_** The user encounters multiple questions from the question pool and tries to eliminate the risks by finding the right controls.

**_Actor:_** HR employees

**_Preconditions:_** User must be logged in, past the training mode and entered office mode.

**_Basic Sequence:_**
1. User encounters a question from the question pool
2. While answering the question, if the user chooses the correct control, the risk will be eliminated and this will be given to the user as points.

**_Exception:_** None

**_Post Condition:_** To see the next question, you should say next and transfer the user's score to the database.

**_Priority:_** High

### **2.2.6 Office-Team Mode** 

**_Summary:_**   The team of human resources employees encounters multiple questions from the question pool and tries to eliminate the risks by finding the right controls.

**_Actor:_** HR employees

**_Preconditions:_** Whole human resources employee of teams must be logged in, past the training mode and entered office team mode.

**_Basic Sequence:_** 

1. Team encounters a question from the question pool.
2. While answering the question, if the team chooses the correct control, the risk will be eliminated and this will be given to the team as points.

**_Exception:_** None

**_Post Condition:_**  To see the next question, you should say next and transfer the user's score to the database.

**_Priority:_** High 

## **2.3 Software Database Architecture**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/databsediagram.JPG)

The project design by using the MYSQL database and the tables are shown in figures.

### **2.3.1 Table Descriptions**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/playertable.JPG)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/quiz.JPG)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/quizquestion.JPG)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/quizanswer.JPG)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/take.JPG)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/takeanswer.JPG)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/admin.JPG)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/usertype.JPG)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/loginhistory.JPG)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/team.JPG)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/teammember.JPG)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/membership%20history.JPG)

# **3. USE CASE REALIZATIONS**

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Simulation-Platform-for-Risk-Management-Education/blob/main/blokdiagram.JPG)

## **3.1 Brief Description of Figure**

Each box in the block diagram constitutes the components of our project. The main components of our project are its sub-components.

### **3.1.1 GUI Design**

Users can use and interact with the system using the GUI. Our GUI system consists of three main components. The first of these is the Main Menu. In the main menu, users can log in to the simulation using their usernames and passwords. The Game Manager page welcomes logged-in users. On this page ,users can see their own profiles and edit parts of this profile that have edit permissions. They can view the scores they receive from quizzes and the teams they are involved in. Users can start a quiz with the help of the buttons on this page and take the training mode if they want. In the Quiz Panel, users are shown questions and answers that are the content of the quiz. How the user interacts with these panels is described in the quiz design section. The options component can be accessed both on the Game Manager page and on the three modes of the simulation from the buttons in the upper-right corner of the screen. In the Options section , the user can continue the paused game, change the audio settings, start the quiz from the beginning, or display the instructions.

### **3.1.2 Environment Design**

There is just one specific environment, in which the game takes place is the same for all modes and takes place in a certain office environment. 

### **3.1.3 Sound Editing**

In the simulation, it is aimed to increase the reality with sound effect.There are some sound effects during the quiz.

### **3.1.4 Quiz Design**
 
In quizzes, questions are designed to teach managing risks by coming up with an algorithm we have determined, not sequentially. The questions have different score values with different fields. Therefore, users are scored with different solutions according to the risks they take. The answers to the questions can also be of different types such as true / false or alternative. The panel includes answers and also users can see scores from the score panel.

### **3.1.5 Characteristic Mechanic Design**

This module is used to determine the participant's abilities. The participant can answer the quiz questions individually and as a team, and participate in training in training mode.

# **4. ENVIRONMENT**

## **4.1 Modelling Environment**

The office environment, which is the only environment in our project, was designed by three-dimensional modeling and staying true to a real-life office environment. The office environment is created using Unreal Engine.
In our project, the office environment was used in three modes. Because users ' main goal is to complete the quiz, they do not interact with most objects in the office environment. The user starts the game by sitting at a table. Then she/he starts the quiz by entering a dialog with the other person. Quiz questions and answers appear in front of the user by taking part in the panel they are related to. At this stage, the user clicks on the answer that they think is correct and moves to the next question of the quiz. By repeating these steps, the user completes the quiz.
Unlike other modes in training mode, the user is not subjected to a real quiz. Again ,he tries to complete a quiz that takes place in an office environment, a demo of office mode, with the help of instructions that appear on the screen.
In office team mode, users are kept as quiz teams. Again, the office environment is used as the environment. Users move on to the next question by clicking on the answer they think is correct. The correct answer is considered stylish, with the highest number of votes. When users complete the quiz as a team, their scores are recorded and displayed on their profile pages.

# **5. REFERENCES**

[1] Sedanur DOĞAN-201211020, Nesil MEŞURHAN-201211037, Mert Ali GÖZCÜ-201411405. Date: 23/12/2016. Software Design Document,Simulacrum: Simulated Virtual Reality for Emergency Medical Intervention in BattleField Conditions. Link:http://cengproject.cankaya.edu.tr/wp-content/uploads/sites/10/2017/10/SDD_Simulacrum.pdf.

[2] Submitted to: Mr. Serguei Mokhov. Software Design Document, Testing, and Deployment and Configuration Management, Unified University Inventory System (UUIS). Date:Winter 2010. Link:https://arxiv.org/ftp/arxiv/papers/1005/1005.0595.pdf.


