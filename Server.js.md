This is a small api program that returns school data.

## API calls
API call | elements | function
------------- | -------- | --------
/getSchoolByZip/ | zip | takes users zip code and returns a list of schools near the zip code
/getSchoolPrice | | returns cost of school (note school is fixed as of right now)
/getSchoolName | | returns name of school (data is fixed)

## Functions

Name | elements | function
------------- | -------- | --------
get_info_by_zip | response, zip, callback(error, data) | returns a list of schools based on proximity to zip code
get_info | response, callback(error, data) | returns list of schools based on fixed (hardcoded) data