# Requirements for tracky app :revolving_hearts:

There are a lot of proposals but this page contains the core functionality required

# Tracking time
## Tracky (time management)
The main scope of app is **tracky**
* `text` - the description of what was done
* `start` - the start time of activity
* `end` - the end time
* `project`(optional) - the project you were working on

### Manually
It should be possible to **create** trackies manually like `PUT /tracky { tracky json }` :horse:

It should be possible to **read** (`GET /trackies` and `GET /tracky?id=1`, **delete** `DELETE /tracky?id=1` and **update** `POST /tracky?id=1 { new tracky json }` trackies as well
### Using timer
It should be possible to **start a timer** the state of which will be held on server. The call to **start timer** can be without arguments - this means that `POST /startTimer` call without arguments is a valid call. It's also possible to start timer with a `{ tracky json }` as an argument.

It should be possible to **stop a timer**. If the timer was started without mandatory arguments (which is only `text` basically) - the arguments should be provided during the `POST /stopTimer` call. If the arguments were not provided by neither start or stop call -> an exception with description should be provided.

## Projects
The idea is to assign a project to a tracked item. The project could be: *work*, *sport*, *my-github-project* or *leisure* or maybe *phylosophy* depending of **what matters to you**

So there should be a CRUD for projects: **create**, **read**, **update** and **delete**

If you gonna **update** a project this means you gonna change it's name -> then be sure that all related trackies are updated as well.

If the project is **deleted** -> there is no necessity to delete associated trackies (we will take absence of FK in Mongo as an advantage here :wink:)

:exclamation: One tracky can have only one project assigned

## Users
There should be a basic user switch mechanism, initially maybe even without authentication. I suggest to have something like `currentUser` on server which by default will be `alex` and `POST /switchUser` to modify this user. All requests connected with user (get all trackies for ex.) will use the `currentUser` server state. Of course this will be the HTTP session (cookie) state, not the application state - in this case multiple users can access the app at the same time.

There should be `GET /users` to get the full users list to get a hint which users to switch between.

:exclamation: The trackies should be bound to user -> this means that different users get different trackies

# Food tracking
## Foody (food management)
* `name` - what is the product
* `person` - the name of person
* `date` - date
* `weight` (optional) - weight in grams of consumed :hamburger: food

## Product
* `name`
* `ccal` (optional) - kilo calories per 100 gram
* `p` (optional) - proteins per 100 gram
* `c` (optional) - carbonades per 100 gram
* `f` (optional) - fat per 100 gram

## PersonProgress
* `name` - Lesha or Kristino4ka :bear: 
* `date` - date :calendar: 
* `weight` (optional) - the number of kilos in your ass + other body parts
* `breast` (optional) - ...
* `waist` (optional) - ...
* `hips` (optional) - ...