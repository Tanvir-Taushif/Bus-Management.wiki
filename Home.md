# SRS

****Software Requirements Specification****



****for****



****Bus Management System****

              Prepared by Umme Habiba Akhter(2054901083)
                          Tanvir Tausif(20549010590)
                          Waliur Rahman Soykot(2054901068)
                          Mahmudun Nabi(2054901097) 
                          Shakil Ahmed Rabbi(2054901096)



            
                                                           
 
**Table of Contents**



Table of Contents	ii



1.	Introduction	1



1.1	Purpose	1



1.2	Document Conventions	1



1.3	Intended Audience and Reading Suggestions	1



1.4	Product Scope	1



1.5	References	1



2.	Overall Description	2



2.1	Product Perspective	2



2.2	Product Functions	2



2.3	User Classes and Characteristics	2



2.4	Operating Environment	2



2.5	Design and Implementation Constraints	3



2.6	User Documentation	3



2.7	Assumptions and Dependencies	3



3.	External Interface Requirements	3



3.1	User Interfaces	3



3.2	Hardware Interfaces	4



3.3	Software Interfaces	4



3.4	Communications Interfaces	4



4.	System Features	4



4.1	System Feature 1	4



4.2	System Feature 2 (and so on)	5



5.	Other Nonfunctional Requirements	5



5.1	Performance Requirements	5



5.2	Safety Requirements	6



5.3	Security Requirements	6



5.4	Software Quality Attributes	6



5.5	Business Rules	6



6.	Other Requirements	7



Appendix A: Glossary	7



Appendix B: Analysis Models	7



Appendix C: To Be Determined List	7








 
**1.	Introduction**



**1.1	Purpose** 



The purpose of this document is to describe an online system to manage BUP bus route to ease the transport management.

**1.2	Document Conventions**



GPS – Global Positioning Systems.



SQL – Standard Query Language




**1.3	Intended Audience and Reading Suggestions**



This project is a prototype for the BUP bus management system and it is restricted with the university premises. This has been implemented under the guidance of university faculties. This project is useful for BUP students, teachers, staffs and associate members.

**1.4	Product Scope**



BUP Bus management system is basically updating the transport system into a Internet-based application. This system will create a convenient and easy to use application for students, teachers and often staff members.
Above all, we hope to provide a comfortable & reliable user experience.

**1.5	References**



https://krazytech.com/projects/sample-software-requirements-specificationsrs-report-airline-database
 https://web.cs.dal.ca/~hawkey/3130/srs_template-ieee.doc




**2.	Overall Description**



**2.1	Product Perspective**



Bus management system is a self-contained product. It is a replacement for the usual or manual management system who is depend on paper work for managing bus schedule and drivers.

**2.2	Product Functions**



This app will provide the admin control for assigning the drivers to their respective vehicles. Assign schedules, monitor the routes of the buses.
The user can see the available buses, bus timing, location, contact with the driver and also see the nearest bus and bus routes as well. 

**2.3	User Classes and Characteristics**



This app has two types of users. One is the admin who monitors and updates the bus schedules and drivers and also can observe the bus schedules and drivers profile. Another use is the Students who can see available buses, their schedules, timing, routes etc.

**2.4  Operating Environment**




The bus management system is a web app and shall offer it in all famous browsers.



	Browser: Microsoft Internet Explorer Google Chrome Mozilla Firefox.



	Operating system: windows



	Database: SQL + database



	Platform: Javascript, PHP, Laravel




**2.5 Design and Implementation Constraints**



•	The information of all users, buses, drivers must be stored in a database that is accessible by the website.



•	MS SQL Server will be used as a SQL engine and database.



•	The online bus system will running on working days and working hours.



•	Browsers may access from any mobile or computer that has Internet browsing capabilities and Internet connection. 



•	Users must have their correct usernames and passwords to enter into their online accounts and do actions.




**2.6 User Documentation**



•	The product needs the following third party products.



•	Microsoft SQL Server to store the database 



**2.7 Assumptions and Dependencies**



We need to use third party applications such as Google Map API, BUP database etc. 




**3.	External Interface Requirements**



**3.1	User Interfaces**



Admin Interface: User interface has a login form for the office. Admin can login. He can add data of new bus or driver information. Assign the driver to any of the bus. Can see the movement of the bus. They have access to all the date of the buses and the drivers. They have 3 windows to operate. One for monitoring, one for assigning drivers and buses. One for bus schedule and driver information.


 
User Interface: Users have login window as well. Users have 2 windows. They can see the location of the bus on the map on their route and their time schedule. Another window shows bus details. Also if they want, they can search the nearest bus route available. 



**3.2	Hardware Interfaces**



This device needs to be connected to GPS. Drivers’ devices will be tracked during the working hours so that bus can not go out of the route. This will be web app that can be run on android, IOS, Windows, Mac etc used.
**3.3	Software Interfaces**



Need software support of HTML,CSS, Javascript, Bootstrap, PHP, Laravel, Mysql etc. 
	
**3.4	Communications Interfaces**



It will follow communication standard of HTTPS. Do the connection would be secured. Authentication & Authorization is available. 

**4.	System Features**



**4.1	System Feature 1**



**4.1.1	Description and Priority**



It is a very important property. There are lots of buses and drivers available. The time schedule and driver for a certain bus keeps changing continuously. To manage this tasks, Admin dashboard helps a lot.



	
**4.1.2	Stimulus/Response Sequences**



	This is a dynamic property where admin can add as many buses and drivers as possible. Admin can assign drivers and routes of the buses. Admin can also update driver’s profile. 
**4.1.3	Functional Requirements**



•	The software should be able to search buses, their respective routes, departure time. 



•	Here the software should upload driver’s profile, assign drivers, assign staffs.




	
REQ-1: Always must be connected with internet.


	
REQ-2: Device must be android 5 or higher. It should support GPS.


	
**4.2	System Feature 2 **



**4.2.1 Admin Login**



In order to manage this software we have admins. The admin should be able to log in with appropriate ID and password. There would be more than one admin for managing this software more smoothly and reliably. 



	
**4.1.2 User Login**



	Here mainly the user will students, teachers, staffs. They should be able to login with valid ID and password. They should search the buses, their routes, see the drivers etc. the main audience of this software is this users. 



**4.2.3 Manage and Maintenance of Buses**



To manage and maintain buses we have admins, staffs. They selects the route, timing of the buses and take decisions based on this. For maintenance of buses we have another function here maintenance. The buses which go under reparation will be listed here. 
	
**4.1.4 Manage Drivers**



	The admin need to manage drivers. The drivers should have a profile and their day to day activities should be recorded there. 



	

**5.	Other Nonfunctional Requirements**



**5.1	Performance Requirements**



The system shall accommodate all type of users and buses without any fault. The system should work as fast as possible and smoothly.




**5.2	Safety Requirements**



System shall not cause any harm to human users. If there is extensive damage to a wide portion of the database due to catastrophic failure such as disk crash, the recovery method restores a past copy of the database that was backed up to achieval storage and reconstructs a more current state by reapplying or redoing the operations of committed transactions from the backed up log, up to the time of failure. In PHP, Laravel system there be bug monitoring process.




**5.3	Security Requirements**



•	System will use secured database.



•	Normal users can just read information but they cannot edit or modify anything except their personal and some other information.



•	System will have different types of users and every user has access constraints.




**5.4	Software Quality Attributes**



Adaptability: The system should adapt in new environment or in new operating system.



Availability: The bus should be available at correct time.



Correctness: The bus should start from correct terminal and reach the correct destination.



Maintainability: The administrators and buses should maintain correct schedules for buses and respective driver.



Usability: The bus schedule should satisfy a maximum number of customer as per needs.




**5.5	Business Rules**



This software won’t support below android 5. The admins will manage any unwanted situation.



 
**6.	Other Requirements**



Here all the datas such as driver list, bus list, staff list will be stored in database. So admins need to know how to query database. To use this software one have to have valid ID and password.



**Appendix A: Glossary**



All the meanings of glossary will be available in goggle. SRS document is easy to interpret because here it is prepared as such the audience who aren’t from technical background can understand the requirements.




**Appendix B: Analysis Models**



Here we will follow a Data-flow-diagram and ER Diagram.



**Appendix C: To Be Determined List**



Collect a numbered list of the TBD (to be determined) references that remain in the SRS so they can be tracked to closure


