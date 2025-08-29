# Data Flow Diagram - Airbnb Clone Backend

This directory contains the `data-flow.png` diagram, which illustrates how data moves across the system.

![data flow](./data-flow.png)

---

## Key Data Flows
1. **User Authentication**
   - Input: Registration/Login details.
   - Process: Authentication via backend + JWT.
   - Output: Token/session.

2. **Property Management**
   - Input: Property details from host.
   - Process: Stored in database.
   - Output: Displayed to guests.

3. **Booking System**
   - Input: Guest booking request.
   - Process: Check availability → confirm booking.
   - Output: Booking confirmation.

4. **Payments**
   - Input: Payment details.
   - Process: Sent to external payment system.
   - Output: Payment status stored.

5. **Reviews**
   - Input: Rating + comment.
   - Process: Stored and linked to property.
   - Output: Visible to all users.
