<p align="center">
<img src="https://github.com/rambo009/CS441_Project_Parking/blob/master/Media/PBS_Logo.png" width="50%" height="50%">
</p>

# Test Plan

We mostly did functional testing, with a bit of unit testing during development. As we implemented features (database queries, additional windows) we would include code to test the bounds of the functions. For example, with the basic getParkingSpot9)

## Environmental Testing

### Executable

Verify the functionality of the stand-alone executable on multiple system environments to determine system compatibility. Run the program in the following scenarios: 
* Windows 7 
* Windows 10 
* osX 
* macOS 
* Without mySQL (dll)

`Test Results: executable loads but throws the same error four times when loading without mySQL driver file(s) installed on Windows 10. Application is not able to connect to database server.`
> Resolution: include instructions to install mySQL driver with program release or build into installer

### User Interface

* Test functionality of program in OS taskbar; can program be minimized and maximized from taskbar without issue?
`Test Results: program can be minimized and maximized without issue in Windows.`

## Front End Testing

### User Interface Scaling

Verify the functionality of the GUI when the windows are resized, maximized, or manually sized. Ideally, the application should be able to be resized and maintain both functionality and readability. The functions mapped to the buttons should not move, and all images and text should maintain readability no matter the window size.
* Determine the minimum height and width of the window(s) for application to be usable
* Test dynamic text scaling during window re-sizing
* Test UI element dynamic scaling during window re-sizing (grid elements, buttons, and borders)
* Test image scaling during window re-sizing
`Test Results: Application is statically sized to 900x600 (approx). Application is capable of being resized, but no elements scale due to all elements having statically assigned values.
> Resolution: Possibly reduce window width by 100 pixels to accomodate older resolutions of 800x600. Add UI element scaling to increase program usability on larger monitors.

### Operating System Interaction

Verify all memory is being de-allocated when application is closed or crashes. Perform unit tests to check memory for instances of application to verify nothing is left hanging.
* Test if multiple windows can be created from simultaneous button clicks
* Test if closing windows and application frees up used memory
* Test if program crashing due to exception will free up used memory

### Program Functionality
Verify exceptions are 
