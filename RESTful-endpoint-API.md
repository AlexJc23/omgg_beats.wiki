| Role        | Action                       | HTTP Method | Endpoint                      | Description                                 |
|-------------|------------------------------|-------------|-------------------------------|---------------------------------------------|
| General User| Book an Appointment           | POST        | /api/appointments             | Create a new appointment                     |
| General User| View My Appointments          | GET         | /api/appointments             | Get all appointments for the logged-in user |
| General User| Cancel My Appointment         | DELETE      | /api/appointments/:id         | Cancel a user's own appointment              |
| Helper      | View Upcoming Appointments    | GET         | /api/appointments/upcoming    | Get upcoming appointments for the helper    |
| Helper      | Mark Appointment Completed    | PUT       | /api/appointments/:id         | Update appointment status to completed       |
| Owner       | View All Appointments         | GET         | /api/appointments/all         | Get all appointments (past, upcoming, etc.) |
| Owner       | Add New Services              | POST        | /api/services                 | Create a new service                          |
| Owner       | Edit Services                 | PUT       | /api/services/:id             | Update details of a service                   |
| Owner       | Remove Services              | DELETE      | /api/services/:id             | Delete a service                              |
| Owner       | Cancel Any Appointment        | PUT       | /api/appointments/:id/cancel  | Cancel any appointment                        |
| Owner       | View Revenue Analytics        | GET         | /api/revenue-analytics        | Get revenue data filtered by date range      |
| Owner       | View All Users and Roles      | GET         | /api/users                   | Get list of users with their roles            |
| Owner       | Change User Roles             | PUT       | /api/users/:id/role           | Update a user's role                          |