### Systematic Parking Spot Selection (General Interface)
* Actor: User
* Description: The user will use on-screen button prompts to obtain request an available parking spot that is closest to the destination. For example, if the user is requesting a parking spot in a parking structure, and the entrance to the building is on Level 3 of the parking structure, Level 3 would have the spot assignment priority. The program would assign spots from Level 3 until full, before proceeding to the other levels. Users will be able to select their type of parking: Visitor, Staff, Executive, Student, Faculty, Carpool, HEV, Maintenance, and Handicapped.

### Parking Availability Info
* Actor: User, Administrator
* Description: The screen would display current statistics of the parking lot before the user submits the parking spot request. Current statistics would include parking spots available, percentage of total lot full, and average time car remains parked.

### Personal Spot Selection
* Actor: User
* Description: The user would have an account registered in the system. This account would include the information of the vehicle they drive (make, model, year, color, license plate). The user could set the parking level or area preference. For example, if the entrance to the building is on Level 3 of the parking structure, the user could set a floor preference of Level 1 to avoid traffic when they leave for the day. Instead of the program trying to assign the user a parking spot on Level 3, it would try to assign them a spot on Level 1.

### "E-Z Pass" Mobile Application
* Actor: User
* Description: The user account would contain billing information for use with the "E-Z Pass" Mobile Application. The Mobile Application would allow the user to remotely request a parking spot at a specific time. This would allow them to reserve a spot based on their estimated time of arrival.

### Administrative Interface
* Actor: User, Administrator
* Description: The administrative application would be launched from a separate executable than the general interface in order to increase security. It would allow enhanced usage (additional features and functions), such as the re-routing of parking or parking reservations (detailed below). This interface would also allow for parking lot lockdown (severe weather or active shooter scenario). It would also allow the administrator to perform a search for currently parked vehicles, review active user accounts, modify vehicle information changes, and alert parking enforcement to possible violations (staff vehicle parked in handicapped without having registered as one). It would also allow detailed view of statistics for each parking lot as well as spot, selected from a grid view. Selecting the square of an assigned spot would detail user information, vehicle information, time the vehicle parked, when the vehicle is expected to leave (pulling from it's history), and reserve spot when vehicle leaves.

### Parking Lot Re-Routing (Administrative Interface)
* Actor: User, Administrator
* Description: In the event of a traffic hazard (broken-down car blocking parking structure ramp) or a maintenance issue (parking structure elevator broken), the administrator could enable notifications to alert users to the hazard, and re-route all future parking spot requests to another lot until the issue would be resolved. 

### Reserve Parking (Administrative Interface)
* Actor: Administrator
* Description: The administrator would use a separate administrative interface that would enable them to could reserve single parking spots or entire areas. This could be used if there was going to be maintenance on a parking lot light, where maintenance vehicles would require use of the surrounding spots, or for reserving entire sections or levels for special events.


Use Case Modeling
________________

Simplification of "What are the inputs and outputs the user sees?"
Actors - Users, Admins, Developers, (Power Users?)
SRS needs to make sense to everyone who reads it, including brand new users.
Who is the user? What can we provide them in terms of functionality? What can they expect when they use our software? What is their process? Think like the user does.

Test Plan (Unit Test? - GUI Centric)
