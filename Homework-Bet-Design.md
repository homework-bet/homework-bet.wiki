## Project Description
Homework-Bet is a web app centered around the idea of students putting their money on the line to give financial motivation to do well in their courses. Students enter a course before the semester begins and pledge money into a betting pool. At the end of the semester, students that met the requirements (90+% on homework or at least A- for final grade) will split the pool, potentially receiving more money back from students that did not meet the requirements.

## Technologies used

* MongoDB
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
| view pool | GET | /pools/:poolId |
| view/confirm verifications | GET | /verifications | (admins only) |

## Backend Routes

| name | method | route | notes |
| ---- | -----  | ----- | ----- |
| create new user | CREATE | /users | blah |

## Database Entities

### Users

This table stores information about each user.

| field | type |
| ----- | ---- |
| id | primary key |
| first_name | string |
| last_name | string |
| email | string | 
| password | string (hash) |
| courses | many, not in users_table |
| transactions | many, not in users_table |
| roles | many, not in users_table |

### Courses

This table tracks information related to a course and its progress through the submission, verification and payment process.

| field | type |
| ----- | ---- |
| id | primary key |
| name | string |
| user_id | foreign key |
| pool_id | foreign key |
| school_name | string |
| start_date | dateTime |
| end_date | dateTime | 
| start_verification | foreign key (verifications) |
| paid_in | foreign key (transactions) |
| end_verification | foreigh key (verifications) |
| paid_out | foreign key (transactions) |

### Pools

This table tracks the courses and transactions associated with the pool.

| field | type |
| ----- | ---- |
| id | primary key |
| course_id | many, not in pools_table |
| transactions | many, not in pools_table |
| start_date | dateTime |
| end_date | dateTime |

### Transaction

All money transactions will be stored in this table and the amount of money in a pool or user's account can be calculated by adding up all of the transactions.

This might need a few more fields to track the course it is associated with and whether the transaction was voided for some reason.

| field | type |
| ----- | ---- |
| id |  primary key |
| user_id | foreign key |
| course_id | foreign key (if applicable) |
| pool_id | foreign key (if applicable) |
| amount | integer |
| method | choice/enum (paypal, venmo, etc) |
| processed_dateTime | dateTime |
| confirmation_number | string | 
| voidReason | string (NULL if valid) |

### Verifications

Used to track the verification process where a moderator approves the proof that is sent in for a course.

| field | type |
| ----- | ---- |
| id | primary key |
| course_id | foreign key (courses) |
| type | choice/enum (start or end) |
| photo (filename) | string |
| approved_by (user_id) | foreign key (users) |
| approval_dateTime | dateTime |

### Roles

Used to track additional permissions for users.

| field | type |
| ----- | ---- |
| id | primary key |
| user_id | foreign key |
| role | choice/enum (admin, moderator) |
| grantedBy_user_id | foreign key |