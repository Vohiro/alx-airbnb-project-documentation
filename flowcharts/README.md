# Flowchart - Airbnb Clone Backend

This directory contains the flowchart (`data-flow-diagram.png`) of one backend process.

![data flow diagram](./data-flow-diagram.png)
---

## Process Visualized
**Property Booking Workflow**
1. Guest selects property.
2. Guest submits booking request.
3. System checks property availability.
   - If available → booking created → pending confirmation.
   - If not available → error message.
4. Guest makes payment.
5. System updates booking to confirmed upon successful payment.
