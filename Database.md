## Entities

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

All money transactions will be stored in this table and the amount of money in a pool or user's account can be calculated by adding up all of the valid transactions that are associated with the user or pool.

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