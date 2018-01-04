## Project Description
Homework-Bet is a web app centered around the idea of students putting their money on the line to give financial motivation to do well in their courses. Students enter a class before the semester begins and pledge money into a betting pool. At the end of the semester, students that met the requirements (90+% on homework or final grade) will split the pool, potentially receiving more money back from students that did not meet the requirements.

## Technologies used

* MongoDB (mongoose)
* Express
* Angular
* Node.js

## Team members

* Colin Powell
* Nathan Perkins
* Neal Quigley
* Sarah Maas

## General Flow

1. Student registers an account.
1. Student adds a class, with start and end-dates. classes must have start dates at least n days away.
1. Class is added to a bet-pool with other students that have classes in similar start/end dates (+/- n weeks).
1. Student is asked to provide scanned/photo verification of enrollment and start/end dates.
1. Enrollment and dates are confirmed by a moderator.
1. Once verification is complete and the class is started, money is moved from the student to the pool.
1. Once the class is over, the student is asked to send scanned/photo verification that their class performance met the requirements within n weeks.
1. A moderator confirms that the verification meets the requirements and marks the course as complete.
1. after n additional weeks, the pot is split amongst the students that are verified as meeting the requirements.

## Pages

* landing (/)
* user registration (/register)
* user login /login
* view user profile /:user
* add a class /:user/classes/new
* view class /:user/classes/:classId
* view transactions /:user/transactions
* view pool /:poolId
* view/confirm verifications /verifications (admins only)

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