 #User
  post 'users/register', to: 'users#user_register' # register a new leet user
  post 'users/login', to: 'users#login' # user login to leet
  get '/users/all', to: 'users#get_all_users' # get profile information for all users
  get '/user', to: 'users#get_user' # get profile information for one user
  delete '/user', to: 'users#delete_user' # delete a user
  put 'user/profile', to: 'users#update_user_profile' # update information for a user

 #Flight
  post 'flights/create', to: 'flights#create_flight' # create a new flight
  get 'flight/:id', to: 'flights#lookup_flight' # get information for a flight
  put 'flight', to: 'flights#update_flight_info' # update flight information for user
  delete 'flight/:id', to: 'flights#delete_user_flight' # delete flight information for a user
  get 'flight/:id', to: 'flights#get_user_flight' # get flight information for a user

 #Airport
  post 'airport/create', to: 'airports#add_an_airport' # create a new airport
  get 'airport/:id', to: 'airports#get_airport' # get information for an airport
  get 'airports/all', to: 'airports#all' # get information for all airports