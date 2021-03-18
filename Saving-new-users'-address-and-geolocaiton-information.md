1. User submit address from front end UI
2. React layer captures the entered address information from the browser input.
3. Front end will make an Axios call to Mapbox api ( or alternative geolocation api)by sending the address information collected from the strep 2.
4. Axios call will return the geoLocation (latitude and longitude) information about the requested address data.
5. Dispatch second Axios call to trigger api/post or API/put request to pass the address information from step 2 & geolocation information from step 4 to be saved in the database.
6. New user data is created and saved in with database with latitude and longitude data
