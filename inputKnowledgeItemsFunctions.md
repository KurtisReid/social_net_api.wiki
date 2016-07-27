## General

Processes the user input, and insert it into the inputKnowledgeItems section of the new LFST.

Working   | Yes |
--------- | ------

## Functions 
Function name | elements | function
------------- | -------- | --------
modify_inputKnowledgeItems_prefs | (state_desired, career_field, tuition_cost_ceiling, callback) | Takes attributes and calles functions to find colleges based on user specified prefences
find_in_state_colleges | (state_desired, career_field, tuition_cost_ceiling, callback) | calls get_info_from_api and searches through data to find institutions based in state
get_info_from_api | (url, callback) | sends GET request to server, expects valid information to be recived. Calls check_for_accrediation.
check_for_accrediation | (data, callback) | Checks accreditation of list of institutions and removes institutions with improper accreditation
check_tution | (list, tuition_cost_ceiling, callback) | compares tuition cost of institutions against tuition_cost_ceiling

## Future
- [ ] store info into a hash table
- [ ] insert into LFST