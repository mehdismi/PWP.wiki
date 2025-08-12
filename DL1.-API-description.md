**RESTful API description**

Overview:
## Network Scanner – API Implementation
The Network Scanner project exposes a RESTful API that allows authenticated users to manage and execute Nmap scans through a web-based interface.
The API is built with Django REST Framework, uses JWT authentication for secure access, and is documented using Swagger UI via drf-spectacular.

## Tech Stack Summary

| Component         | Tool                               |
| ----------------- | ---------------------------------- |
| Backend Framework | Django REST Framework              |
| Authentication    | JWT (`rest_framework_simplejwt`)   |
| API Docs          | Swagger UI via `drf-spectacular`   |
| Testing           | `pytest`             |
| Code Quality      | `pylint` |


Main concepts and relations
Core entities:

User – Represents an authenticated account.

Scan – Represents a network scan configuration and result.

Dashboard Summary – Aggregated scan statistics for quick insights.

Relations:

Each User can own multiple Scan records.

A Scan has a status field (Pending, Running, Complete).

Dashboard summaries are generated per user from their scans.


## API uses
### Authentication & Tokens:
All authenticated endpoints require Bearer token in the header.
```
Authorization: Bearer <access_token>
```
### Authentication Endpoints

| Method | Endpoint                 | Description                         |
| ------ | ------------------------ | ----------------------------------- |
| POST   | `/api/v1/token/`         | Obtain JWT access + refresh tokens |
| POST   | `/api/v1/token/refresh/` | Refresh access token               |





### Account Management

Method | Endpoint | Description
-- | -- | --
POST | /api/v1/accounts/register/ | Register a new user
POST | /api/v1/accounts/logout/ | Logout the current user
GET | /api/v1/accounts/activity/ | Get list of user actions
GET | /api/v1/accounts/profile/{id}/ | View profile of user with ID
PUT | /api/v1/accounts/profile/{id}/ | Fully update user profile
PATCH | /api/v1/accounts/profile/{id}/ | Partially update user profile
DELETE | /api/v1/accounts/profile/{id}/ | Delete the user account
PUT | /api/v1/accounts/change-password/ | Fully change password
PATCH | /api/v1/accounts/change-password/ | Partial password change

### Scan Management API

Method | Endpoint | Description
-- | -- | --
GET | /api/v1/scans/ | List all scans of current user
POST | /api/v1/scans/ | Create a new scan
GET | /api/v1/scans/{id}/ | Retrieve scan details
PUT | /api/v1/scans/{id}/ | Fully update a scan configuration
PATCH | /api/v1/scans/{id}/ | Partially update a scan
DELETE | /api/v1/scans/{id}/ | Delete scan
POST | /api/v1/scans/{id}/run/ | Run the scan (execute Nmap)
POST | /api/v1/scans/{id}/cancel/ | Cancel an ongoing scan
GET | /api/v1/scans/dashboard/summary/ | Get scan statistics summary

Related work
This project is inspired by existing open-source network scanning tools such as:

Nmap – For actual scanning functionality.

OpenVAS – For structured vulnerability scanning.

Shodan API – For search-based network intelligence.

Unlike these tools, this API integrates authentication, per-user scan management, and a web-based dashboard, making it more suited for personal or small-team use.

Use of AI
During this deliverable, ChatGPT was used to:

Refine API documentation format for clarity.

Suggest best practices for RESTful endpoint naming.

Structure the wiki content according to course requirements.


