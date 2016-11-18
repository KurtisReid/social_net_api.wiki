## General

Takes a list of courses taken and courses required and compares them, it then calls the rate my professor api and tries to match up the professor.

Working   | Yes |
--------- | ------

## Functions 
Function name | elements | function
------------- | -------- | --------
check_requirments | classesTaken, classToTake, studentLFST, callback(err, steps) | Takes a list of courses taken and courses required and compares them.
create_steps | steps, callback(null, full_classes) | Matches course numbers to course descriptions and calls the rate my professor api to retrieve reviews of professor.
## Future
- [ ] 