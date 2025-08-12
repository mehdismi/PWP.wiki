**RESTful API description**


## Network Scanner – API Implementation
This document describes the REST API structure, implementation decisions, authentication system, testing approach, and documentation method for the Network Scanner web project.

## Tech Stack Summary

| Component         | Tool                               |
| ----------------- | ---------------------------------- |
| Backend Framework | Django REST Framework              |
| Authentication    | JWT (`rest_framework_simplejwt`)   |
| API Docs          | Swagger UI via `drf-spectacular`   |
| Testing           | `pytest`             |
| Code Quality      | `pylint` |





## Authentication & Tokens
All authenticated endpoints require Bearer token in the header.
```
Authorization: Bearer <access_token>
```
## Authentication Endpoints

| Method | Endpoint                 | Description                         |
| ------ | ------------------------ | ----------------------------------- |
| POST   | `/api/v1/token/`         | Obtain JWT access + refresh tokens |
| POST   | `/api/v1/token/refresh/` | Refresh access token               |





Account Management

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

## Scan Management API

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


## Testing & Code Quality
### Testing
Framework: pytest, pytest-django

Run tests:
```
pytest
```
![test1](https://github.com/user-attachments/assets/7a6dab7f-78f5-4630-9136-98764fe7fcf2)
![test2](https://github.com/user-attachments/assets/84142978-c50c-4503-9c8b-d307a8555cb3)
![test3](https://github.com/user-attachments/assets/918a67fd-5422-4a19-b437-18df44946f93)


### Linting
Run Pylint:
```
pylint accounts scans
```


![test account](https://github.com/user-attachments/assets/94e73ff7-ebb1-4afc-8e82-ee62ff96d7e1)
![test scans](https://github.com/user-attachments/assets/aedf5704-2ce9-4600-b291-0f87b0df6d3f)

## Design Overview
Framework: Django REST Framework

Authentication: JWT (via rest_framework_simplejwt)

Authorization: Authenticated users can access only their own scans.

API Structure: Follows RESTful design. Each resource is exposed as an endpoint.

Status handling: All scan records have a status field (Pending, Running, Complete).


## API Documentation (Swagger)
Live Swagger UI:
http://localhost:8000/api/docs/

OpenAPI schema (JSON):
http://localhost:8000/api/schema/

Swagger is powered by drf-spectacular, with Bearer token authentication support for testing endpoints directly in browser.


## Code Structure

File/Path | Description
-- | --
accounts/urls.py | Routing for user endpoints
scans/urls.py | Routing for scan API
accounts/views.py | Registration, profile, password, activity log
scans/views.py | Scan logic & dashboard
network_scanner/urls.py | Root project routes, token, swagger

## Demo Requirements

- Register / login

- Create + run scan

- Fetch dashboard summary

- Run pytest and show passing tests

- Show pylint results with minimal warnings

- Confirm Swagger /api/docs/ loads and works interactively



![api](https://github.com/user-attachments/assets/b1ad1229-cfda-4373-b7c4-d06abf0baf17)

![api2](https://github.com/user-attachments/assets/d63bca6d-7249-4e86-9584-81fd9e75e48f)

