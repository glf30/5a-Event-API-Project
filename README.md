# EventHub API Project

## Project Overview

You will design and build the backend for **EventHub**, a basic event management system.  You should create a repository on GitHub to keep track of your project.
You will:

- Design MongoDB models for key entities
- Build a RESTful API using Node.js, Express, and Mongoose
- Implement filtering on event listings where noted
- Develop clean and modular code with proper error handling
- Use Mongoose references to relate bookings to users and events
- Use `.populate()` where appropriate to return related data
- Make consistent updates to GitHub as you progress
- It is up to you to determine what additional properties (required, unique, default, etc.) are added to the types in your Schema


You can structure your project using **Models**, **Routes**, and **Controllers** OR **Bookings**, **Events**, and **Users** inside a routes folder.

---

## Key Features

### Events

- CRUD operations
- Fields:
  - `title` *(string)*
  - `description` *(string)*
  - `date` *(date)*
  - `location` *(string)*
  - `category` *(string)* *(e.g., concert, conference, workshop)*
  - `price` *(number)*
  - `availableTickets` *(number, default value greater than 0)*
- Events should support **filtering** through query parameters:
  - Filter by category, date, and price range (we'll do this together in class!)

#### Example Query:

```
GET /events?category=conference&minPrice=10&maxPrice=100&date=2025-01-01
```

---

### Users

- CRUD operations
- Fields:
  - `name` *(string)*
  - `email` *(string)*
  - `phone` *(string)*

---

### Bookings

- Users can book tickets for events
- Fields:
  - `user` *(reference to User)*
  - `event` *(reference to Event)*
  - `quantity` *(number)*
  - `totalPrice` *(calculated from event price and quantity)*
  - `status` *("confirmed", "cancelled")*
- Endpoints should allow:
  - Creating a booking
  - Updating a booking
  - Viewing all bookings for a user
- Decrease available tickets from the event when a booking is made

---

## Stretch Goals
- Add a `password` field to the User and use bcrypt to properly store the password in the DB.  
