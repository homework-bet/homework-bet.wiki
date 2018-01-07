## Project Summary
HomeworkBet is a web app centered around the idea of students putting their money on the line to give financial motivation to do well in their courses. Students enter a course before the beginning of an academic term, and pledge money into a betting pool with a standard bet for each course. At the end of the term, students who have met the requirements (90%+ for their homework grade or an A- or better for their  final grade) will split the pool, potentially receiving more money back than they paid in from bets committed by students who did not meet the requirements.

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
1. Student adds a course, with start and end-dates. Courses must have start dates at least one week away.
1. Course is added to a bet-pool with other students that have courses in similar start/end dates (+/- 2 weeks).
1. Student is asked to provide scanned/photo verification of enrollment and start/end dates.
1. Enrollment and dates are confirmed by a moderator.
1. Once verification is complete and the course is started, money is moved from the student to the pool.
1. Once the course is over, the student is asked to send scanned/photo verification that their course performance met the requirements within 2 weeks.
1. A moderator confirms that the verification meets the requirements and marks the course as complete.
1. After all students have had their chance to submit for verification, and all verifications are confirmed, the pot is split amongst the students that are verified as meeting the requirements.