# Task Manager API (Django + JWT)

A simple Task Manager REST API built with Django and Django REST Framework.  
Features:
- User Registration & Login (JWT Authentication)
- Task CRUD (Create, Read, Update, Delete)
- Token-based access control

---

## 🚀 Setup Instructions

1. **Clone & Install**
   ```bash
   git clone <repo-url>
   cd taskmanager
   pip install -r requirements.txt



2.Run Migrations

python manage.py migrate

3.Start Server

python manage.py runserver
Server runs at: http://127.0.0.1:8000/

🔑Authentication Flow

1. Register
Endpoint: POST /auth/register/

Body:

{
  "username": "demo",
  "password": "pass123"
}


Response: 201 Created

json
{
  "username": "demo"
}

2. Login

Endpoint: POST /auth/login/

Body:

json
{
  "username": "demo",
  "password": "pass123"
}

Response:

json
{
  "refresh": "<refresh_token>",
  "access": "<access_token>"
}

 Copy the access token for use in headers.

📌 Task Endpoints (JWT Required)

1. Create Task
Endpoint: POST /tasks/

Headers:

Code
Authorization: Bearer <access_token>

Body:

json
{
  "title": "Learn Django",
  "description": "Finish API project"
}

Response: 201 Created

2. List Tasks
Endpoint: GET /tasks/

Headers:

Code
Authorization: Bearer <access_token>

Response: 200 OK

json
[
  {
    "id": 1,
    "title": "Learn Django",
    "description": "Finish API project",
    "completed": false,
    "owner": 1
  }
]

3. Update Task
Endpoint: PUT /tasks/<id>/

Headers:

Code
Authorization: Bearer <access_token>

Body:

json
{
  "title": "Learn Django",
  "description": "Finish API project",
  "completed": true
}

Response: 200 OK

4. Delete Task
Endpoint: DELETE /tasks/<id>/

Headers:

Code
Authorization: Bearer <access_token>

Response: 204 No Content

🎯 Notes
->Always include Authorization: Bearer <access_token> header for task endpoints.

->Use refresh token to get new access token when expired.









