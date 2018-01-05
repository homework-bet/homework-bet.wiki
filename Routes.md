## User-Facing Pages and Routes

Routes for pages displayed to the user.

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

Routes used by the backend to create, update, and delete data.

| name | method | route | notes |
| ---- | -----  | ----- | ----- |
| create new user | CREATE | /users | blah |