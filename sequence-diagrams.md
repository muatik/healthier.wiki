title A user is adding his/her consumption
User->Dashboard: typing food name
Dashboard->RESTful System: ask for matching food names
RESTful System->USDA API: query food names
USDA API-->RESTful System: matching food names
RESTful System-->RESTful System: format the result
RESTful System-->Dashboard: matching food names
Dashboard-->User: shows a suggestion list

title A user selects a food name on the suggestion
User->Dashboard: select a food name
Dashboard->RESTful System: ask for possible measures
RESTful System->USDA API: get a full report by ndbno
USDA API-->RESTful System: full report of associated food
RESTful System-->RESTful System: extract measures
RESTful System-->Dashboard: possible measures
Dashboard-->User: update measure selection form


title A user is adding his/her consumption
User->Dashboard: submit consumption form
Dashboard->RESTful System: post fomr data
RESTful System->USDA API: get full report by ndbno
USDA API-->RESTful System: full report of associated food
RESTful System-->RESTful System: calculate nutrients
RESTful System->Database: save consumption activity
RESTful System->Database: save nutrients
RESTful System-->Dashboard: consumption activity record
Dashboard-->User: shows the activty in the list
