### Database Design

The Network Scanner uses PostgreSQL as its database, managed via Django ORM.
The design follows a relational schema with three main tables: CustomUser, Scan, and ActivityLog.

### Tables:
<html>
<body>
<!--StartFragment--><html><head></head><body>
Name | Type | Restrictions / Values | Description | Characteristics | Links
-- | -- | -- | -- | -- | --
CustomUser | Model / Table | Extends AbstractUser | Stores user authentication & profile data | username unique, password hashed | Primary key: id
id | Integer | Auto increment | Unique user ID | Primary key | —
username | CharField | Unique | Login username | Unique | —
first_name | CharField | Optional | User’s first name | — | —
last_name | CharField | Optional | User’s last name | — | —
password | CharField | Encrypted | Stored as Django hash | — | —
Scan | Model / Table | — | Stores scan configuration & results | — | Foreign key to CustomUser
id | Integer | Auto increment | Unique scan ID | Primary key | —
user | FK to CustomUser | Required | Owner of the scan | — | Links to CustomUser
name | CharField | Required | Title of the scan | — | —
description | TextField | Optional | Description of the scan | — | —
target | CharField | Required | Target IP / range / domain | — | —
scan_type | ChoiceField | host_discovery, open_ports | Type of scan to run | — | —
status | CharField | pending, running, complete | Current scan status | — | —
result | JSONField | — | Parsed Nmap results | — | —
created_at | DateTime | auto_now_add | Scan creation timestamp | — | —
updated_at | DateTime | auto_now | Last update timestamp | — | —
progress | IntegerField | 0–100 | Scan progress percentage | — | —
pid | IntegerField | Nullable | Process ID of running scan | — | —
ActivityLog | Model / Table | — | Records user actions | — | Foreign key to CustomUser
id | Integer | Auto increment | Unique log ID | Primary key | —
user | FK to CustomUser | Required | User performing the action | — | —
action | CharField | Required | Description of action | — | —
timestamp | DateTime | auto_now_add | When action was performed | — | —

</body></html><!--EndFragment-->
</body>
</html>

## Database Implementation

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



