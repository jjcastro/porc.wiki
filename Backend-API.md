| Use case      | Node API                   | Angular SVC Function |
|---------------|----------------------------|----------------------|
| single user   | GET /api/users/:user_id	   | get(id)              |
| list users    | GET /api/users             | all()                |
| create user   | POST /api/users            | create(userData)     |
| update a user | PUT /api/users/:user_id    | update(id, userData) |
| delete user   | DELETE /api/users/:user_id | delete(id)           |