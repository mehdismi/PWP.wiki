
This web application allows users to create and execute Nmap-based network scans through a secure REST API. Authenticated users can configure scan types and targets, view results, and track their activity. The backend is implemented using Django REST Framework, with PostgreSQL as the database.

## Scan
Located in: scans/models.py

Each scan record stores the configuration and result of a single Nmap execution. Scan status is tracked and results are stored as parsed JSON.
### Database Design for Network Scanner

| Field         | Type             | Description                                 |
| ------------- | ---------------- | ------------------------------------------- |
| `user`        | FK to CustomUser | Owner of the scan                           |
| `name`        | CharField        | Title of the scan                           |
| `description` | TextField        | Optional description                        |
| `target`      | CharField        | Target IP, IP range or domain               |
| `scan_type`   | ChoiceField      | host_discovery, open_ports             |
| `status`      | CharField        | pending, running, complete                  |
| `result`      | JSONField        | Parsed Nmap results                         |
| `created_at`  | DateTime         | Auto-set on creation                        |
| `updated_at`  | DateTime         | Auto-updated on modification                |
| `progress`    | IntegerField     | Scan progress percentage (0–100)            |
| `pid`         | IntegerField     | Process ID of the scan (nullable, optional) |




## ActivityLog
Located in: accounts/models.py

Stores logs of user activity.

| Field       | Type             | Description                            |
| ----------- | ---------------- | -------------------------------------- |
| `user`      | FK to CustomUser | User who performed the action          |
| `action`    | CharField        | Description of the action taken        |
| `timestamp` | DateTime         | When the action was performed (logged) |

## Relationships

One CustomUser → Many Scan

One CustomUser → Many ActivityLog

All relationships are managed with Django’s ORM and foreign keys.


## Implementation Code
You can view the model implementations directly in the repository:
### CustomUser, ActivityLog:
network_scanner/accounts/models.py

### Scan:
network_scanner/scans/models.py



## Design Notes
result is stored as JSON for maximum flexibility when storing parsed Nmap output.

status helps track and display scan progress.

ActivityLog enhances accountability and transparency of user actions.




## CustomUser
Located in: accounts/models.py

Custom user model extending Django's AbstractUser. It supports user registration and authentication using a username and password.
## Custom User Model

| Field        | Type      | Description                                 |
| :----------- | :-------- | :------------------------------------------ |
| `username`   | CharField | Unique username (used for login)            |
| `first_name` | CharField | User’s first name                           |
| `last_name`  | CharField | User’s last name                            |
| `password`   | CharField | Encrypted password (handled by Django)      |
