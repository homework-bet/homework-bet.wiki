## Project Description
Homework-Bet is a web app centered around the idea of students putting their money on the line to give financial motivation to do well in their courses. Students enter a course before the semester begins and pledge money into a betting pool. At the end of the semester, students that met the requirements (90+% on homework or at least A- for final grade) will split the pool, potentially receiving more money back from students that did not meet the requirements.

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
1. Student adds a course, with start and end-dates. courses must have start dates at least n days away.
1. Course is added to a bet-pool with other students that have courses in similar start/end dates (+/- n weeks).
1. Student is asked to provide scanned/photo verification of enrollment and start/end dates.
1. Enrollment and dates are confirmed by a moderator.
1. Once verification is complete and the course is started, money is moved from the student to the pool.
1. Once the course is over, the student is asked to send scanned/photo verification that their course performance met the requirements within n weeks.
1. A moderator confirms that the verification meets the requirements and marks the course as complete.
1. After n additional weeks, the pot is split amongst the students that are verified as meeting the requirements.

## User-Facing Pages and Routes

| name | method | route | notes |
| ---- | -----  | ----- | ----- |
| landing | GET | / |       |
| new user registration form | GET | /register |
| user login form | GET | /login |
| view user profile | GET | /users/:userId |
| edit user profile form | GET | /users/:userId/edit |
| add a user course form | GET | /users/:userId/courses/new |
| edit a user course form | GET | /users/:userId/courses/:courseId/edit |
| view user courses | GET | /users/:userId/courses/:courseId |
| view user transactions | GET | /users/:userId/transactions |
| view pool | GET | /:poolId |
| view/confirm verifications | GET | /verifications | (admins only) |

## Backend Routes

| name | method | route | notes |
| ---- | -----  | ----- | ----- |
| create new user | CREATE | /users | blah |

## Database Entities

### Users

* id
* first_name
* last_name
* email
* password
* courses (many, not in users_table)
* transactions (many, not in users_table)

### Courses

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
* course_id (many, not in pools_table)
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
* course_id
* type (start or end)
* photo (filename)
* approved_by (user_id)
* approval_dateTime