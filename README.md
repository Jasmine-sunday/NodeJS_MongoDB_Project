# Nanyang Healthcare

I worked on this healthcare web application during polytechnic. It brings together appointment requests, vaccination records and user account management. For me, the most valuable part was learning what happens between clicking **Submit** on a form and seeing the saved record on another page.

## What I learned

### Following an appointment request from the browser to MongoDB

The appointment feature is a good example of how I learned to connect the different parts of a web application.

1. The [appointment form](views/addAppointment.html) collects details such as the patient's name, email and symptoms.
2. An [Express route](routes.js) handles `POST /addAppointment` and passes the request to the [appointment controller](controllers/AppointmentController.js).
3. The controller reads the submitted fields and uses the [Mongoose model](models/Appointment_Model.js) to save a document in MongoDB. Once the save succeeds, the browser returns to the appointment page.

This gave me a practical way to debug a missing field. For example, I could trace `MedicalConditionSymptoms` from the form through the controller to the database schema and check where the value stopped matching.

### Handling registration and login

In the [authentication controller](controllers/AuthController.js), I learned how bcrypt hashes a password during registration and compares a login attempt with the stored hash. I also learned to think through what the user should see when an email is already registered or a password is incorrect.

### Testing the backend separately

I used [Postman](Postman/) to practise sending requests directly to the server. For example, calling `GET /appointments` lets me check which records the server returns before I look at how the page displays them. That helps me narrow down where a problem is happening.

## Looking back

The design reflects where I was during polytechnic. Looking at it now, one of the first things I would revisit is the appointment form. It asks for symptoms and personal details, but it doesn't let someone choose a date or time. I'd make it clear that they're submitting a request, show a confirmation and explain how they'll know when their appointment is scheduled.

I'd also review which personal details the form really needs and add automated tests to check who can view or change a record.

> This is a student project. Use fictional data only.
