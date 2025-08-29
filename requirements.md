# Backend Requirements - Airbnb Clone

This document outlines the **technical and functional requirements** for core backend features.

---

## 1. User Authentication

### Functional Requirements
- Users must be able to register, log in, and log out.
- JWT tokens used for authentication.
- Passwords stored securely using hashing.

### API Endpoints
- `POST /api/v1/auth/register/` → Register new user.
- `POST /api/v1/auth/login/` → Login and receive token.
- `GET /api/v1/auth/profile/` → Retrieve user profile.

### Validation
- Email must be unique.
- Password must be minimum 8 characters.

---

## 2. Property Management

### Functional Requirements
- Hosts can add, update, delete, and view properties.
- Guests can only view/search/filter properties.

### API Endpoints
- `POST /api/v1/properties/` → Add property (host only).
- `GET /api/v1/properties/` → List all properties.
- `GET /api/v1/properties/{id}/` → Get property details.

### Validation
- Price must be > 0.
- Title and description required.

---

## 3. Booking System

### Functional Requirements
- Guests can book available properties.
- Hosts can approve or reject bookings.
- Bookings linked to payments.

### API Endpoints
- `POST /api/v1/bookings/` → Create booking.
- `GET /api/v1/bookings/` → List bookings for user.
- `PATCH /api/v1/bookings/{id}/` → Update booking status.

### Validation
- Check-in must be before check-out.
- Property must not be double-booked.

---

## Non-Functional Requirements
- **Security**: JWT authentication, hashed passwords.
- **Performance**: Response time < 200ms for most API calls.
- **Scalability**: Support 10,000+ concurrent users.
