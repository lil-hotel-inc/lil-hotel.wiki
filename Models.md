### Room
* **title**: string // Room 12
* **max_capacity**: integer // 4
* **single_beds**: integer // 1
* **double_beds**: integer // 0
* **bathroom**: boolean // true
* **price**: float // 9.99
* **amenities**: string

### Events
* **type**: string // in or out - this should be specific I think, depending on the type of event the room will be free or not.
* **date**: Date // 201507150000
* **time**: //optional , or should this go in date?
* **room**: Room
* **guest**: Guest

### RoomBookings
* **arrivalDate**: Date
* **departureDate**: Date
* **room**: Room

### Guest
* **name**: string
* **gender**: string
* **age**: integer
* **telephone**: string
* **email**: string
* **comments**: string
* **previuosRooms**: [Room]

