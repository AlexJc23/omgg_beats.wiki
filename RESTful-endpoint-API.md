# 🛠 API Endpoints

## 📌 General User Endpoints

| Action                | HTTP Method | Endpoint                 | Description                                   |
|-----------------------|-------------|--------------------------|-----------------------------------------------|
| Book an Appointment   | POST        | `/api/appointments`      | Create a new appointment                      |
| View My Appointments  | GET         | `/api/appointments`      | Get all appointments for the logged-in user   |
| Edit My Appointment   | PUT         | `/api/appointments/:id`  | Update details of a user's own appointment    |
| Cancel My Appointment | DELETE      | `/api/appointments/:id`  | Cancel a user's own appointment               |

---

## 🤝 Helper Endpoints

| Action                    | HTTP Method | Endpoint                    | Description                                  |
|---------------------------|-------------|-----------------------------|----------------------------------------------|
| View Upcoming Appointments| GET         | `/api/appointments/upcoming`| Get upcoming appointments for the helper     |
| Mark Appointment Completed| PUT         | `/api/appointments/:id`     | Update appointment status to completed       |

---

## 👑 Owner Endpoints

| Action                   | HTTP Method | Endpoint                         | Description                                     |
|--------------------------|-------------|----------------------------------|-------------------------------------------------|
| View All Appointments    | GET         | `/api/appointments/all`          | Get all appointments (past, upcoming, etc.)     |
| Cancel Any Appointment   | PUT         | `/api/appointments/:id/cancel`   | Cancel any appointment                          |
| Add New Services         | POST        | `/api/services`                  | Create a new service                            |
| Edit Services            | PUT         | `/api/services/:id`              | Update details of a service                     |
| Remove Services          | DELETE      | `/api/services/:id`              | Delete a service                                |
| View Revenue Analytics   | GET         | `/api/revenue-analytics`         | Get revenue data filtered by date range         |
| View All Users and Roles | GET         | `/api/users`                     | Get list of users with their roles              |
| Change User Roles        | PUT         | `/api/users/:id/role`            | Update a user's role                            |
