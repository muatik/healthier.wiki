title A user is adding his/her consumption
User->Dashboard: typing food name
Dashboard->RESTful System: ask for matching food names
RESTful System->USDA API: query food names
USDA API-->RESTful System: matching food names
RESTful System-->RESTful System: format the result
RESTful System->DB: fetch user's past consumptions\n matching the query
DB-->RESTful System: user's matching past consumptions
RESTful System-->RESTful System: merge the two result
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
Dashboard->RESTful System: post form data
RESTful System->USDA API: get full report by ndbno
USDA API-->RESTful System: full report of associated food
RESTful System-->RESTful System: calculate intake nutrients
RESTful System->Database: save consumption as an entry
RESTful System->Database: save intake nutrients
RESTful System-->Dashboard: consumption entry record
Dashboard-->User: display the consumption \nin the entry list

title A user is typing an activity name
User->Dashboard: typing activity name
Dashboard->RESTful System: ask for matching activity names
RESTful System->ActivityDB: query activity names
ActivityDB-->RESTful System: matching activity names
RESTful System-->RESTful System: format the result
RESTful System-->Dashboard: matching activity names
Dashboard-->User: display a suggestion list

title A user is adding his/her activity
User->Dashboard: submit activity form
Dashboard->RESTful System: post form data
RESTful System-->RESTful System: calculate energy burnt
RESTful System->Database: save activity as an entry
RESTful System->Database: save outtake nutrients
RESTful System-->Dashboard: activty entry record
Dashboard-->User: display the activty \nin the entry list
