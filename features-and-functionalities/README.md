# Features and Functionalities - Airbnb Clone Backend

This document lists the **key features and functionalities** required for the Airbnb Clone backend.

---

## Core Features

### 1. User Authentication & Management
- User registration (sign up with email/password).
- User login/logout with JWT authentication.
- Profile management (update personal details, view profile).
- Role-based access (guest, host, admin).

### 2. Property Management
- Hosts can:
  - Add new properties.
  - Update property details (title, description, price, address).
  - Delete properties.
- Guests can:
  - View available properties.
  - Search/filter properties by location, price, etc.

### 3. Booking System
- Guests can:
  - Book available properties.
  - View their bookings (past and upcoming).
  - Cancel bookings.
- Hosts can:
  - Manage bookings (approve, decline, confirm).
  - View all bookings related to their properties.

### 4. Payments
- Process payments for confirmed bookings.
- Support multiple payment methods (credit card, PayPal).
- Track payment status (pending, completed, failed).
- Associate payments with bookings.

### 5. Reviews & Ratings
- Guests can leave reviews for properties they booked.
- Reviews include a rating (1–5) and a comment.
- Hosts can view reviews of their properties.

### 6. Admin Features
- Manage users (suspend, delete, update roles).
- Moderate properties and reviews.
- View overall system statistics.

---

## Why This Document?
This documentation ensures clarity on what features must be implemented in the backend, serving as a foundation for diagrams, user stories, and requirements.

![features and functionalities of the Airbnb Clone project](./alx-image-1.png)