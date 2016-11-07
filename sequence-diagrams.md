# Sequence Diagrams
In this wiki page, you can find sequence diagrams which show interactions between system components in an ordered way. To draw these diagrams shown below, an online sequence diagrams tool, https://www.websequencediagrams.com/, is used.

```
title A user is typing
User->Dashboard: typing food name
Dashboard->RESTful API: ask for matching food names
RESTful API->USDA API: query food names
USDA API-->RESTful API: matching food names
RESTful API-->RESTful API: format the result
RESTful API->DB: fetch user's past consumptions\n matching the query
DB-->RESTful API: user's matching past consumptions
RESTful API->DB: fetch user's menus
DB-->RESTful API: user's matching menus
RESTful API-->RESTful API: merge the three results
RESTful API-->Dashboard: matching names
Dashboard-->User: shows a suggestion list 
```

![GET_food_suggestions](https://raw.githubusercontent.com/muatik/Swe573HW2016F/master/docs/sequence_diagrams/GET_food_suggestion.png)


```
title A user selects a food name on the suggestion
User->Dashboard: select a food name
Dashboard->RESTful API: <<HTTP GET Request>>\n/api/food/{{ndbno}}/measures/
RESTful API->FoodReport: redirect request
FoodReport->USDA API Wrapper: get_measures(ndbno)
USDA API Wrapper->USDA API: get a full report by ndbno
USDA API-->USDA API Wrapper: full report of associated food
USDA API Wrapper-->USDA API Wrapper: extract measures
USDA API Wrapper-->FoodReport: list of possible measures
FoodReport-->FoodReport: format the result
FoodReport-->Dashboard: <<JSONResponse(...)>>\nmatching names
Dashboard-->User: update measure selection form 
```

![GET_measures](https://raw.githubusercontent.com/muatik/Swe573HW2016F/master/docs/sequence_diagrams/GET_food_measures.png)

```
title A user is adding his/her consumption
User->Dashboard: submit consumption form
Dashboard->RESTful API: <<HTTP POST Request>>\n/api/entries/
RESTful API->EntryView: redirect request
EntryView->EntryView: entry.save()
EntryView->EntryView: insert_nutrients(entry, post)
EntryView->USDA API Wrapper: get_nutrients(ndbno)
USDA API Wrapper-->USDA API: fetch full report
USDA API-->USDA API Wrapper: full report of associated food
USDA API Wrapper-->USDA API Wrapper: extract measures
USDA API Wrapper-->EntryView: full report
EntryView-->EntryView: calculate nutrients by selected measure
EntryView-->Dashboard: <<JSONResponse(...)>>\nentry
Dashboard-->User: show consumption entry to user
```

![POST_consumption](https://raw.githubusercontent.com/muatik/Swe573HW2016F/master/docs/sequence_diagrams/POST_consumption.png)

```
title A user is typing an activity name
User->Dashboard: typing activity name
Dashboard->RESTful System: ask for matching activity names
RESTful System->ActivityDB: query activity names
ActivityDB-->RESTful System: matching activity names
RESTful System-->RESTful System: format the result
RESTful System-->Dashboard: matching activity names
Dashboard-->User: display a suggestion list
```

```
title A user is adding his/her activity
User->Dashboard: submit activity form
Dashboard->RESTful System: post form data
RESTful System-->RESTful System: calculate energy burnt
RESTful System->Database: save activity as an entry
RESTful System->Database: save outtake nutrients
RESTful System-->Dashboard: activty entry record
Dashboard-->User: display the activty \nin the entry list
```

```
title A user is displaying consumption history
User->Dashboard: display consumption history view
Dashboard->RESTful API: <<HTTP GET Request>>\n/api/entries/
RESTful API->EntryView: redirect request
EntryView->EntryModel: Entry.objects.all()
EntryModel->EntryView: list of entries
EntryView-->Dashboard: <<JSONResponse(...)>>\n entry list
Dashboard-->User: show entries to user
```

![GET_entries](https://raw.githubusercontent.com/muatik/Swe573HW2016F/master/docs/sequence_diagrams/GET_entries.png)