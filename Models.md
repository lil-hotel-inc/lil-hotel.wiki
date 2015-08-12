### Room
* **title**: string // Room 12
* **max_capacity**: integer // 4
* **single_beds**: integer // 1
* **double_beds**: integer // 0
* **bathroom**: boolean // true
* **price**: float // 9.99
* **amenities**: string

### RoomBookings
* **arrivalDate**: Date // 201507150000
* **departureDate**: Date // 201507150000
* **time**: //optional , or should this go in date?
* **room**: Room
* **guest**: Guest

### Guest
* **name**: string
* **gender**: string
* **age**: integer
* **telephone**: string
* **email**: string
* **comments**: string
* **previousRooms**: [Room]

