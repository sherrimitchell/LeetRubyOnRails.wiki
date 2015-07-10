Notes from discussion with Princess this morning regarding app functionality:

* add a field to a user's profile to display/not display flight created - on flight creation
* get a user for a flight
* get all users for a particular flight
* at an airport at a certain time which users will be there
* All Users have layovers
* layovers are created from the flight information - airport + date/time
* layover = airport + date/time
* layover = display (true/false)
* for a layover, there are n number of users
* airport + date/time + users

After analyzing the flight api implementations and costs, it was decided that the flight functionality will be will be done at a future date. Flight api use has associated costs, which does not fit into the original vision of offering a free app. Princess would instead like to provide users the ability to input information for their layovers including airport code, city, start and end time and user id. This will allow the for flexible queries via the api, which will fit into the vision for the MVP. Princess is planning out future functionality including flight creation, text alerts/communication, Linked In integration, and real-time flight updates/alerting. These features will be implemented as time permits.

* Layovers
  * A user has many layovers
  * A layover belongs to a user
  * A layover has an airport code, city, start_time, end_time, user_id
  * Create, edit, delete, search layover
  * Search
	* Find users for any layovers that are at this airport during this time
	* Find overlap
* EOD - Layover functionality to be implemented
* Friends - Friend functionality to implemented in future iteration