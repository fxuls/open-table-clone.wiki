# Backend
## Reservations
- Don't let user place multiple reservations for the same time and day, but unregistered users can do that and no way to stop them other than putting cookies on their browser
- When unauthenticated user creates a reservation send a JWT to them that authorizes them to delete or modify the reservation 