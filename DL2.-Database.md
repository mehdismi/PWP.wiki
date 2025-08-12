### Database Design

The Network Scanner uses PostgreSQL as its database, managed via Django ORM.
The design follows a relational schema with three main tables: CustomUser, Scan, and ActivityLog.

### CustomUser:

Name | Type | Restrictions / Values | Description | Characteristics | Links
-- | -- | -- | -- | -- | --
id | Integer | Auto increment | Unique user ID | Primary key | —
username | CharField | Required, Unique | Login username | Used for authentication | —
password | CharField | Required | Encrypted password | Stored as Django hash | —
first_name | CharField | Optional, max 150 | User’s first name | — | —
last_name | CharField | Optional, max 150 | User’s last name | — | —
email | EmailField | Optional | User email | Can be used for communication | —


### Scan:
Name | Type | Restrictions / Values | Description | Characteristics | Links
-- | -- | -- | -- | -- | --
id | Integer | Auto increment | Unique scan ID | Primary key | —
user | ForeignKey | FK → CustomUser | Owner of the scan | on_delete=CASCADE | Links to CustomUser
name | CharField | Required, max 255 | Title of the scan | — | —
description | TextField | Optional | Additional scan description | — | —
target | CharField | Required, max 255 | Target IP / range / domain | — | —
scan_type | CharField | Choices: host_discovery, open_ports, os_services | Type of scan to perform | — | —
status | CharField | Choices: pending, running, completed, failed | Current scan status | Default = pending | —
result | JSONField | Optional | Parsed Nmap scan results | Can be null or blank | —
created_at | DateTime | auto_now_add | Timestamp of scan creation | — | —
updated_at | DateTime | auto_now | Last modification timestamp | — | —
progress | Integer | Default=0 | Scan progress percentage (0–100) | — | —
pid | Integer | Optional | Process ID of scan execution | Can be null or blank | —

### ActivityLog:
Name | Type | Restrictions / Values | Description | Characteristics | Links
-- | -- | -- | -- | -- | --
id | Integer | Auto increment | Unique log ID | Primary key | —
user | ForeignKey | FK → CustomUser | User performing the action | on_delete=CASCADE | Links to CustomUser
action | CharField | Required, max 255 | Description of the action | — | —
timestamp | DateTime | auto_now_add | When the action occurred | — | —

### Relationships

One CustomUser → Many Scan

One CustomUser → Many ActivityLog

All relationships are managed with Django’s ORM and foreign keys.


### Implementation Code
You can view the model implementations directly in the repository:
### CustomUser, ActivityLog:
network_scanner/accounts/models.py

### Scan:
network_scanner/scans/models.py



### Design Notes
result is stored as JSON for maximum flexibility when storing parsed Nmap output.

status helps track and display scan progress.

ActivityLog enhances accountability and transparency of user actions.


### Database Implementation

- Implemented in Django ORM (`models.py`).
- All relationships enforced with `ForeignKey` fields.
- Results stored in JSON for flexibility in storing parsed Nmap outputs.
- `status` and `progress` fields used to manage scan execution lifecycle.
- The `ActivityLog` table is used for accountability and audit purposes.

**Code References:**
- `network_scanner/accounts/models.py` → `CustomUser`, `ActivityLog`
- `network_scanner/scans/models.py` → `Scan`

## Use of AI

ChatGPT was used to:
- Structure the database documentation into the required Wiki format.
- Suggest clear table column definitions and relationships.
- Provide a readable schema diagram.



