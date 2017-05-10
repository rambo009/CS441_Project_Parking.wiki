<p align="center">
<img src="https://github.com/rambo009/CS441_Project_Parking/blob/master/Media/PBS_Logo.png" width="50%" height="50%">
</p>

# Test Plan

We mostly did functional testing, with a bit of unit testing during development. As we implemented features (database queries, additional windows) we would include code to test the bounds of the functions. For example, our most fundamental class is parkingRecord which contains all the methods associated with parking spot assignment; lot name, aisle letter, aisle number, and floor level. Throughout development modified this class when necessary in order to properly test database insertion and queries.

## Environmental Testing

### Executable

Verify the functionality of the stand-alone executable on multiple system environments to determine system compatibility. Run the program in the following scenarios: 
* Windows 7 and Windows 10 
* osX and macOS 
* Without mySQL drivers / dll
* Test DirectX 9, 11, and OpenGL Versions

`Test Results: Executable loads but throws the same error four times when loading without mySQL driver file(s) installed on Windows 10. Application is not able to connect to database server.`
> Resolution: include instructions to install mySQL driver with program release or build into installer

### User Interface

* Test functionality of program in OS taskbar; can program be minimized and maximized from taskbar without issue?
* Test icon / logo in application title and taskbar

`Test Results: Program can be minimized and maximized without issue in Windows. There's currently no icon set for application.`
> Resolution: add program logo (.ico) to build.

## Front End Testing

### User Interface Scaling

Verify the functionality of the GUI when the windows are resized, maximized, or manually sized. Ideally, the application should be able to be resized and maintain both functionality and readability. The functions mapped to the buttons should not move, and all images and text should maintain readability no matter the window size.
* Determine the minimum height and width of the window(s) for application to be usable
* Test dynamic text scaling during window re-sizing
* Test UI element dynamic scaling during window re-sizing (grid elements, buttons, and borders)
* Test image scaling during window re-sizing

`Test Results: Application is statically sized to 900x600 (approx). Application is capable of being resized, but no elements scale due to all elements having statically assigned values.`
> Resolution: Possibly reduce window width by 100 pixels to accommodate older resolutions of 800x600. Add UI element scaling to increase program usability on larger monitors.

### Operating System Interaction

Verify all memory is being de-allocated when application is closed or crashes. Perform unit tests to check memory for instances of application to verify nothing is left hanging.
* Test if multiple windows can be created from simultaneous button clicks
* Test if closing windows and application frees up used memory
* Test if program crashing due to exception will free up used memory

### Program Functionality
Perform basic functional testing, test functionality of main navigation page, subpages, and buttons.
* Verify all new windows are opened within the main navigation page
* Test functionality of all buttons
*  Verify users can return to main menu at any time

`Test Results: Users are not able to return to main menu from all pages. Each button opens a new instance of a window while keeping the previous one open; this could lead to user confusion.`
> Resolution: Add wizard style 'back' button or 'return to main menu'. Use a main navigation window (that could host a frame) to open all pages in.

### Defensive Programming
Verify both user and admin interfaces are safe from possible SQL injection attacks or other forms of malicious user input

`Test Results: User interface has no form of input; all program interaction is done purely through UI button or radio elements. Admin interface has minimal forms of user input; all cases allow only decimal input and a maximum of two characters.`
> Test Passed.

## Back End Testing
Back end testing will be testing the maximum bounds of button functions and methods. The goal is to make sure that no user initiated action (function initiated from a button click or other user input) will cause the program to not perform correctly or possibly crash. If an error should be thrown, it should be caught and throw an error in a GUI dialogue and allow a graceful shutdown of the program.

### Database
* Test requesting parking spot when all spots are taken (none are available)
* Test releasing parking spot with no other spots taken (return lot to completely empty state)
* Verify values cannot be inserted into parkingTableHeaders or transactionTableHeaders that will cause program to crash. Ensure required dependencies are met (primary keys and attribute constraints).

### Network
* Test requesting parking spots from multiple applications at the same time
* Determine maximum amount of simultaneous users
* Verify parking slots are being assigned based off FIFO queue
* Test functionality, stability, and error handling when network connection is dropped or has packet loss