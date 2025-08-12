

## API Implementation
### List of implemented resources

Resource name | Resource URL | Resource description | Supported Methods | Implemented
-- | -- | -- | -- | --
Obtain JWT tokens | /api/v1/token/ | Get access + refresh tokens | POST | ✅
Refresh JWT token | /api/v1/token/refresh/ | Refresh access token | POST | ✅
Register user | /api/v1/accounts/register/ | Create a new user | POST | ✅
Logout user | /api/v1/accounts/logout/ | Logout and invalidate refresh token | POST | ✅
User activity log | /api/v1/accounts/activity/ | Retrieve activity history | GET | ✅
Profile detail | /api/v1/accounts/profile/{id}/ | View user profile | GET | ✅
Update profile | /api/v1/accounts/profile/{id}/ | Update profile | PUT, PATCH | ✅
Delete user | /api/v1/accounts/profile/{id}/ | Delete user account | DELETE | ✅
Change password | /api/v1/accounts/change-password/ | Update password | PUT, PATCH | ✅
Scan list | /api/v1/scans/ | List all scans for current user | GET | ✅
Create scan | /api/v1/scans/ | Create new scan | POST | ✅
Scan detail | /api/v1/scans/{id}/ | Retrieve scan details | GET | ✅
Update scan | /api/v1/scans/{id}/ | Update scan config | PUT, PATCH | ✅
Delete scan | /api/v1/scans/{id}/ | Delete scan | DELETE | ✅
Run scan | /api/v1/scans/{id}/run/ | Execute Nmap scan | POST | ✅
Cancel scan | /api/v1/scans/{id}/cancel/ | Cancel ongoing scan | POST | ✅
Dashboard summary | /api/v1/scans/dashboard/summary/ | Get scan statistics summary | GET | ✅

### Basic Implementation

- Backend developed in **Django REST Framework**.
- Authentication with **JWT** (`SimpleJWT`).
- **PostgreSQL** database with three main models: `CustomUser`, `Scan`, and `ActivityLog`.
- All scan logic is handled in the `scans/views.py` module, executing **Nmap** commands and parsing results into JSON.
- Swagger documentation automatically generated using **drf-spectacular**.

### RESTful API Testing

**Frameworks used:**
- `pytest` and `pytest-django` for functional and unit testing.
- `coverage` for ensuring endpoint completeness.

**Main errors resolved through testing:**
- **Authentication failures:** Fixed missing Bearer token in header for protected endpoints.
- **Scan permission issues:** Ensured that users can only access their own scans.
- **Nmap execution blocking:** Added async execution with `subprocess` and PID tracking.
- **Swagger auth issues:** Added Bearer token support in OpenAPI schema so endpoints can be tested directly from docs.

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

### REST Conformance

- Resource-based URIs (plural nouns, lowercase).
- Stateless interactions – each request contains authentication info; server stores no session.
- HTTP status codes used consistently (`200`, `201`, `400`, `401`, `403`, `404`).
- HATEOAS partially implemented via **Swagger UI** navigation.
- **JSON** is the sole data exchange format.

## Extras

### URL Converters
- `{id}` path converter used for retrieving and updating specific scans or profiles.
- Only integer IDs allowed, preventing malformed requests.

### Schema Validation
- Used Django’s built-in serializer validation to ensure request payloads match expected schema.
- All scan creation requests validated for `target` and `scan_type`.

### Caching
- No explicit server-side caching implemented in this version, but results stored in DB avoid redundant Nmap scans.

### Authentication
- Implemented using **JWT** (`SimpleJWT`).
- Access and refresh tokens used for all protected endpoints.
- `Bearer <access_token>` required in `Authorization` header.

## Use of AI

ChatGPT was used to:
- Structure API resource documentation and align it with course format.
- Suggest consistent naming for endpoints.
- Help format Swagger authentication setup.
