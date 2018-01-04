## Summary
Homework-Bet is a web app centered around the idea of students putting their money on the line to give financial motivation to do their classwork.

## General Flow

1. Student registers an account.
1. Student adds a class, with start and end-dates. classes must have start dates at least 3 days away.
1. Class is added to a bet-pool with other students that have classes in similar start/end dates.
1. Student is asked to provide verification of enrollment and start/end dates.
1. Once verification is complete and the class is started, money is moved from the student to the pool.
1. Once the class is over, the student is asked to send verification including their name, the course name and their homework grade.
1. after 1 week of verification time, the pot is split amongst the students that met the requirements.

## Pages

* landing
* user registration
* user login
* add a class
* view user profile
* view class
* view pool
* view transactions
* pending_verifications (admins only)

## Database Entities

### Users

* id
* first_name
* last_name
* email
* password
* classes (many, not in users_table)
* transactions (many, not in users_table)

### Classes

* id
* name
* user_id
* pool_id
* school_name
* start_date
* end_date
* start_verification (verification_id)
* paid_in (transaction_id)
* end_verification (verification_id)
* paid_out (transaction_id)

### Pools
* id
* class_id (many, not in pools_table)
* transactions (many, not in pools_table)
* start_date
* end_date

### Transaction
* id
* user_id
* amount
* method (paypal, venmo, etc)
* processed_dateTime
* confirmation_number

### Verifications
* id
* class_id
* type (start or end)
* photo (filename)
* approved_by (user_id)
* approval_dateTime