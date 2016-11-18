This is a small api program that returns school data taken from the college scorecard api. (You need to get your own api key from [api.data.gov](https://api.data.gov/signup/). This program is expected to run on localhost::8081.

## API calls
API call | elements | function
------------- | -------- | --------
/getSchoolByZip/ | zip | takes users zip code and returns a list of schools near the zip code
/getSchoolPrice | | returns cost of school (note name of school is hardcoded as of right now)
/getSchoolName | | returns name of school (data is hardcoded)

## Functions

Name | elements | function
------------- | -------- | --------
get_info_by_zip | response, zip, callback(error, data) | returns a list of schools based on proximity to zip code
get_info | response, callback(error, data) | returns list of schools based on fixed (hardcoded) data