Errand GO TOC

Contents

[1\. Register a User or Errand Boy 2](#_Toc204238579)

[2\. Authenticate (Login) 3](#_Toc204238580)

[3\. Export Admin Report (Excel) 3](#_Toc204238581)

[🔐 Profile Endpoint — Authenticated Access Required 4](#_Toc204238582)

[ACCOUNT 5](#_Toc204238583)

[ADMIN 6](#_Toc204238584)

[TaskAttempt Base Url:: https://errand-go.railway.internal/rating 11](#_Toc204238585)

[Task 11](#_Toc204238586)

[USER: 12](#_Toc204238587)

Errand Go Backend API Documentation

| #   | Endpoint | Method | Description | Request Body Example | Response Example (Success) | Error Response Example |
| --- | --- | --- | --- | --- | --- | --- |
| 1   | /register | POST | Register a User or Errand Boy | json&lt;br&gt;{&lt;br&gt; "username": "johndoe",&lt;br&gt; "password": "securePassword123",&lt;br&gt; "email": "<johndoe@errandboy.com>"&lt;br&gt;} | json&lt;br&gt;{&lt;br&gt; "status": 201,&lt;br&gt; "message": "Account registered successfully as ERRAND_BOY"&lt;br&gt;} | json&lt;br&gt;{&lt;br&gt; "status": 409,&lt;br&gt; "message": "Username already exists"&lt;br&gt;} |
|     |     |     | 📝 Role Assignment Rule: | \- @errandboy.com → ERRAND_BOY - @gmail.com → USER - Others → ADMIN |     |     |
| 2   | /authenticate | POST | Authenticate (Login) | json&lt;br&gt;{&lt;br&gt; "username": "johndoe",&lt;br&gt; "password": "securePassword123"&lt;br&gt;} | json&lt;br&gt;{&lt;br&gt; "token": "JWT_TOKEN_HERE"&lt;br&gt;} | json&lt;br&gt;{&lt;br&gt; "error": "Invalid username or password"&lt;br&gt;} |

#

<br/>

# 3\. Export Admin Report (Excel)

Base url :: <https://errand-go.railway.internal>

| #   | Endpoint | Method | Description | Query Parameters | Success Response | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 3   | /admin/reports/export/excel | GET | Export Admin Report (Excel) | start=YYYY-MM-DDTHH:MM:SS end=YYYY-MM-DDTHH:MM:SS | Excel file download (.xlsx) | \- Make sure to use valid datetime format (ISO 8601) - Returns Excel file |

<br/><br/>

#

# ACCOUNT  

**Base url::** [**https://errand-go.railway.internal**](https://errand-go.railway.internal)

| Method | Endpoint | description | Request body | Response | Auth required |
| --- | --- | --- | --- | --- | --- |
| post | /account/register | Create or update a profile for the given account ID | JSON: email, username, password | Message + created account object | No  |
| post | /account/login | Log in and receive JWT token | JSON: username & password | JWT token + account info | No  |
| Get | /account/me | Get currently logged-in account details | None | Account object | Yes |
| Delete | /account/{id} | Delete an account by ID | None | success | Yes(admin/self) |

### ADMIN

**BASE URL::** [**https://errand-go.railway.internal/admins**](https://errand-go.railway.internal/admins)

| Method | End point | Description | Request Body | Response | Auth |
| --- | --- | --- | --- | --- | --- |
| GET | /admins | Get a list of all admins | ❌ None | ✅ 200 OK + List&lt;Admin&gt; |     |
| GET | /admins/{id} | Get admin by ID | ❌ None | ✅ 200 OK + Admin |     |
| POST | /admins | Create a new admin | ✅ Admin JSON | ✅ 200 OK + Admin |     |
| PUT | /admins/{id} | Update an existing admin | ✅ Admin JSON | ✅ 200 OK + Admin |     |
| DELETE | /admins/{id} | Delete an admin by ID | ❌ None | ✅ 204 No Content |     |

#### CATEGORY

Base URL:: <https://errand-go.railway.internal/categories>  
<br/>

| Method | End point | Description | Request bdy | Response | Auth |
| --- | --- | --- | --- | --- | --- |
| Get | /categories | Get all categories | ❌ None | ✅ 200 OK + List&lt;Category&gt; |     |
| Get | categories/{id} | Get category by ID | ❌ None | ✅ 200 OK + Category |     |
| Post | /categories | Create a new category | ✅ Category JSON | ✅ 200 OK + Category |     |
| Put | /categories/{id} | Update category by ID | ✅ Category JSON | ✅ 200 OK + Category |     |
| Delete | /categories/{id} | Delete category by ID | ❌ None | ✅ 204 No Content |     |

##### ERRAND BOY

##### **BASE URL::** <https://errand-go.railway.internal/errand-boys>

| Method | Endpoint | Description | Request Body | Auth Required | Response |
| --- | --- | --- | --- | --- | --- |
| GET | /errand-boys | Get all errand boys | ❌ None | ✅ Yes (any user) | ✅ 200 OK + List |
| GET | /errand-boys/{id} | Get errand boy by ID | ❌ None | ✅ Yes | ✅ 200 OK + Errand Boy |
| POST | /errand-boys | Create a new errand boy | ✅ Errand Boy JSON | ✅ Yes | ✅ 200 OK + Errand Boy |
| PUT | /errand-boys/{id} | Update errand boy by ID | ✅ Errand Boy JSON | ✅ Yes | ✅ 200 OK + Errand Boy |
| DELETE | /errand-boys/{id} | Delete errand boy by ID (Admin) | ❌ None | ✅ Yes (ADMIN) | ✅ 204 No Content |

**  
<br/>**

**HISTORY**  
<br/>BASE url:: <https://errand-go.railway.internal/history>

| HTTP Method | Endpoint | Description | Request Parameters / Body | Authorization Required |
| --- | --- | --- | --- | --- |
| GET | /history | Get all history records | None | ❌ No |
| GET | /history/{id} | Get a specific history record by ID | id (in path) | ❌ No |
| POST | /history | Log a new history action | accountId, action (as request params) | ❌ No |
| PUT | /history/{id} | Update an existing history record | newAction (as request param) | ✅ Yes (ADMIN only) |
| DELETE | /history/{id} | Delete a history record | id (in path) | ✅ Yes (ADMIN only) |

###### PAYMENT  

BASE URL :: <https://errand-go.railway.internal/payments>

######

<br/>

| Method | Endpoint | Description | Request Params / Body | Authorization |
| --- | --- | --- | --- | --- |
| GET | /payments | Get all payments | None | ✅ Yes (Any logged-in user) |
| GET | /payments/{id} | Get payment by ID | Path: id | ✅ Yes |
| POST | /payments | Create a new payment | Query Params: taskId, amount, method, transactionId | ✅ Yes |
| PUT | /payments/{id} | Update payment | Path: id Body: Payment object | 🔒 Admin only |
| DELETE | /payments/{id} | Delete a payment | Path: id | 🔒 Admin only |
| POST | /payments/{id}/refund | Refund a payment | Path: id | 🔒 Admin only |

###### NOTIFICATION

BASE URL :: <https://errand-go.railway.internal/payments>

| Method | Endpoint | Description | Request Params / Body | Authorization |
| --- | --- | --- | --- | --- |
| GET | /notifications | Get all notifications | None | ✅ Yes |
| GET | /notifications/{id} | Get notification by ID | Path: id | ✅ Yes |
| GET | /notifications/account/{accountId} | Get notifications for a specific account | Path: accountId | ✅ Yes |
| POST | /notifications/send | Send a notification | Query Params: accountId, message | ✅ Yes |
| PUT | /notifications/{id}/seen | Mark notification as seen | Path: id | ✅ Yes |
| DELETE | /notifications/{id} | Delete a notification | Path: id | ✅ Yes |

PROFILE  
<br/>BASE url:: <https://errand-go.railway.internal/api/profile>

| Method | Endpoint | Description | Request Params / Body | Authorization |
| --- | --- | --- | --- | --- |
| POST | /api/profile/{accountId} | Create or update a user profile | Path: accountId Body: ProfileDTO | ✅ Yes (Authenticated user) |
| GET | /api/profile/{accountId} | Get profile by account ID | Path: accountId | ✅ Yes (Authenticated user) |

###### RATING

BASE URL:: <https://errand-go.railway.internal/rating>

| Method | Endpoint | Description | Request Body (JSON) | Auth Required |
| --- | --- | --- | --- | --- |
| GET | /ratings | Get all ratings | —   | ❌   |
| GET | /ratings/{id} | Get a rating by ID | —   | ❌   |
| POST | /ratings | Create a new rating | { "rating": 5, "review": "Good" } | ❌   |
| PUT | /ratings/{id} | Update a rating | { "rating": 4, "review": "Okay" } | ✅ Admin only |
| DELETE | /ratings/{id} | Delete a rating | —   | ✅ Admin only |
| GET | /ratings/errand-boy/{errandBoyId} | Get ratings by Errand Boy ID | —   | ❌   |
| GET | /ratings/user/{userId} | Get ratings by User ID | —   | ❌   |

### TaskAttempt  

Base Url:: <https://errand-go.railway.internal/rating>  
<br/><br/>

| Method | Endpoint | Description | Request Params / Path Vars | Auth Required |
| --- | --- | --- | --- | --- |
| POST | /task-attempts | Create a new task attempt | taskId (Long), errandBoyId (Long), wasAccepted (boolean) | No  |
| GET | /task-attempts/task/{taskId} | Get attempts for a specific task | taskId (Long) | No  |
| GET | /task-attempts/errand-boy/{errandBoyId} | Get attempts by a specific errand boy | errandBoyId (Long) | No  |
| DELETE | /task-attempts/{id} | Delete an attempt by ID (Admin only) | id (Long) | ✅ Admin Only |

### Task

Base url ::  
<br/><br/>

| HTTP Method | Endpoint URL | Description | Request Body / Params | Secured? (Authorization) |
| --- | --- | --- | --- | --- |
| POST | /api/tasks | Create a new task | Task JSON (in request body) | ❌ Not secured |
| GET | /api/tasks | Retrieve all tasks | –   | ❌ Not secured |
| GET | /api/tasks/{id} | Retrieve a specific task by its ID | id in path | ❌ Not secured |
| PUT | /api/tasks/{id} | Update an existing task | id in path, updated Task JSON in body | ❌ Not secured |
| DELETE | /api/tasks/{id} | Delete a task | id in path | ✅ Requires ADMIN role |
| GET | /api/tasks/user/{userId} | Get tasks created by a specific user | userId in path | ❌ Not secured |
| GET | /api/tasks/errandBoy/{errandBoyId} | Get tasks assigned to a specific errand boy | errandBoyId in path | ❌ Not secured |
| POST | /api/tasks/{id}/complete | Mark a task as completed | id in path, paymentMethod and transactionId as query params | ❌ Not secured |

# USER

BASE URL:: <https://errand-go-production.up.railway.app/users>  
<br/>

| HTTP Method | Endpoint URL | Description | Request Body / Path Variable | Secured? (Authorization) |
| --- | --- | --- | --- | --- | --- |
| GET | /api/users | Get a list of all users | –   | ❌ Not secured |
| GET | /api/users/{id} | Get a user by ID | {id} | ❌ Not secured |
| GET | /api/users/email/{email} | Get a user by their email | {email} | ❌ Not secured |
| GET | /api/users/exists/username/{username} | Check if a username already exists | {username} | ❌ Not secured |
| GET | /api/users/exists/email/{email} | Check if an email already exists | {email} | ❌ Not secured |
| POST | /api/users | Create a new user | User JSON object in request body | ❌ Not secured |
| PUT | /api/users/{id} | Update an existing user | {id}, updated User JSON in request body | ❌ Not secured |
| DELETE | /api/users/{id} | Delete a user | {id} | ✅ Requires ADMIN role |
