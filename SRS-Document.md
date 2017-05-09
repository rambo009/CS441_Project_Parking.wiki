## Welcome to the CS441_Project_Parking wiki!
<p align="center">
<img src="https://github.com/rambo009/CS441_Project_Parking/blob/master/Media/PBS_Logo.png" width="50%" height="50%">
# Parking Authority Software Requirements Specification
</p>
 # Parking Authority Software Requirements Specification
**## 1. Introduction**
### 1.1 Purpose
The purpose of this document is to give a detailed overview of our parking administration system. The document will explain the system requirements, features, and use cases of the project. The document is intended for both the stakeholders as well as the developers of the system in order to formalize the application.
 
### 1.2 Scope
The software will be used to effectively manage parking lots. The system is designed for use with any parking system; whether it’s made up of multiple campus parking lots, or a multi-level parking structure. The goal of the software is to remove the time each user has to spend searching for a spot. Instead, the user will request a parking spot, and the system will assign them the closest available spot. The user will also have a number of options to choose from (visitor or reserved parking, for example). An admin can utilize a separate interface which allows for an enhanced level of program interaction.
 
### 1.3 Definitions, Acronyms, and Abbreviations
**Qt **– Open Source Cross-Platform Application Development Framework
**MySQL **– Open Source Structured Query Language, type of Database
**Database **– A collection of all information that is used and interacted with by the software
**Cloud **– Service that is hosted on the Internet, no local hardware
**GUI **– Graphical User Interface
**Admin **– Administrator, an end user that has access to the administrative interface which allows for elevated privileges for database interaction
**User **– Any end user (non-administrator) that will use the system solely to obtain a parking spot
**OS **– Operating System
**Windows **– Microsoft’s graphical operating system
**macOS **– Apple’s graphical operating system
 
**## 2. Overall Description**
### 2.1 System Overview
The system has two primary GUI’s that are used by either a user or an admin. Both interfaces will be rendered on the devices OS. The application was tested on Windows and macOS devices, but applications built within Qt can be easily ported to other operating systems or their mobile counterparts.
The user interface is used to request the next available parking spot. The user will first select the type of parking spot they want (visitor, staff, executive, student, faculty, carpool, high-efficiency vehicle, maintenance, and disabled person) and they will be issued a parking spot. The system will query the cloud database for the next available spot, then note that the spot is taken, and display the spot number to the user.
The admin interface is used to manage the entire parking lot. The admin will first select the admin interface, and then has a number of options to choose from. The admin can see an entire overview of the parking lot; which spots are available and which are taken, and also has the option to reserve groups of spots for special events. The admin interface has greater access to the database.

### 2.2 Functional Requirements
### 2.2.1 Basic Use Cases (Implemented)
_### 2.2.1.1 Systematic Parking Spot Selection (General Interface)_
Actor: User
Description: The user will use on-screen button prompts to obtain request an available parking spot that is closest to the destination. For example, if the user is requesting a parking spot in a parking structure, and the entrance to the building is on Level 3 of the parking structure, Level 3 would have the spot assignment priority. The program would assign spots from Level 3 until full, before proceeding to the other levels. Users will be able to select their type of parking: Visitor, Staff, Executive, Student, Faculty, Carpool, HEV, Maintenance, and Handicapped.

_### 2.2.1.2 Parking Availability Info_
Actor: User, Admin
Description: The screen would display current statistics of the parking lot before the user submits the parking spot request. Current statistics would include parking spots available, percentage of total lot full, and average time car remains parked.

_### 2.2.1.3 Administrative Interface_
Actor: User, Admin
Description: The administrative application would be launched from a separate executable than the general interface in order to increase security. It would allow enhanced usage (additional features and functions), such as the re-routing of parking or parking reservations (detailed below). This interface would also allow for parking lot lockdown (severe weather or active shooter scenario). It would also allow the administrator to perform a search for currently parked vehicles, review active user accounts, modify vehicle information changes, and alert parking enforcement to possible violations (staff vehicle parked in handicapped without having registered as one). It would also allow detailed view of statistics for each parking lot as well as spot, selected from a grid view. Selecting the square of an assigned spot would detail user information, vehicle information, time the vehicle parked, when the vehicle is expected to leave (pulling from it's history), and reserve spot when vehicle leaves.

_### 2.2.1.4 Reserve Parking (Administrative Interface)_
Actor: Admin
Description: The administrator would use a separate administrative interface that would enable them to could reserve single parking spots or entire areas. This could be used if there was going to be maintenance on a parking lot light, where maintenance vehicles would require use of the surrounding spots, or for reserving entire sections or levels for special events.


### 2.2.2 Extended Use Cases (Not Implemented)
_### 2.2.2.1 Personal Spot Selection_
Actor: User
Description: The user would have an account registered in the system. This account would include the information of the vehicle they drive (make, model, year, color, license plate). The user could set the parking level or area preference. For example, if the entrance to the building is on Level 3 of the parking structure, the user could set a floor preference of Level 1 to avoid traffic when they leave for the day. Instead of the program trying to assign the user a parking spot on Level 3, it would try to assign them a spot on Level 1.

_### 2.2.2.2 "E-Z Pass" Mobile Application_
Actor: User
Description: The user account would contain billing information for use with the "E-Z Pass" Mobile Application. The Mobile Application would allow the user to remotely request a parking spot at a specific time. This would allow them to reserve a spot based on their estimated time of arrival.

_### 2.2.2.3 Parking Lot Re-Routing (Administrative Interface)_
Actor: User, Admin
Description: In the event of a traffic hazard (broken-down car blocking parking structure ramp) or a maintenance issue (parking structure elevator broken), the administrator could enable notifications to alert users to the hazard, and re-route all future parking spot requests to another lot until the issue would be resolved.

## 2.3 Non-Functional Requirements
The software will need to be run on a Windows or macOS based computer with a mySQL library installed and is capable of rendering GUI windows. The computer will also need a stable connection to the internet while the software is running in order to query, update, and observe for changes within the database.