DateActivity(ID, dateID, activityID)
* Primary key - id - a unique identifier for the date activity
* Foreign key - date_id - an id to link to a past date references Dates table
* Foreign key - activity_id - id that links to the Activities table

Date(ID, user_id, time)
* Primary Key - id - a unique id to identify the date 
* Foreign key - user_id - the user id of the user
* time - the datetime representation of the time the date began

User(username, password, preferences)
* Primary Key - username - Unique identifier for each user
* Foreign Keys - None, because we shouldn’t need to cross this with any other tables
* Password - User Password, salted and hashed
* Preferences - JSON data of what user prefers (Movie Rating, Cost, Distance)

Activity(ID, type, active, description, url, cost, duration, location)
* Primary Key - id - a unique identifier for each activity type
* type - broad category that the activity belongs to (movie, restaurant, hike, etc.)
* active - a flag that marks whether an activity requires physical exertion
* description - text description to provide basic info about the activity
* url - optional string containing a link to an external site with further information
* cost - rough cost of the activity
* duration - estimated amount of time that an activity will take
* location - Google/Apple Maps compatible string to be used for externally linking
    * This is liable to change as we research what information we need to store for using the respective APIs
* No Foreign Keys - this is a table containing basal information upon which the other tables elaborate, so it does not need to reference other tables
