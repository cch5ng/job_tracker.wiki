## BE job form validation

* modify post API route

if required fields are empty or null, return error (status code 400)

message with names of only the missing field names

* modify put API route

see details above

## BE event form validation

same as with job form validation


## FE/BE job form validation

Required fields

* name
* status
* company
* description
* source (?)

## FE/BE event form validation

Required fields

* format (probably set a default)
* contact
* date/time

## UX notes

https://www.nngroup.com/articles/required-fields/

https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400