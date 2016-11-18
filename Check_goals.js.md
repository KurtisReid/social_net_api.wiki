## General

Takes a list of courses taken and courses required and compares them, it then calls the rate my professor api and tries to match up the professor.

Please note: when run by itself this file can act as a driver function to test its functions, the driver function does not need to be run for the functions to function correctly.

Working   | Yes |
--------- | ------

## Functions 
Function name | elements | function
------------- | -------- | --------
check_requirments | classesTaken, classToTake, studentLFST, callback(err, steps) | Takes a list of courses taken and courses required and compares them.
create_steps | steps, callback(null, full_classes) | Matches course numbers to course descriptions and calls the rate my professor api to retrieve reviews of professor.
## Future
- [ ] 