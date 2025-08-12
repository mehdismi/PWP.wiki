## API Deployment and Consumption
## RESTful Client

### Client Application Description – Overview
The **Network Scanner** web app is a full-stack system for authenticated network scanning using **Nmap**.  
The **React** frontend provides a modern and responsive UI for interacting with the **Django REST API** backend.

### Roles

**Registered User:**
- Create, edit, and delete scans.
- Run scans in real-time.
- View detailed results.
- Access dashboard visualizations.

### Planned Features
- User registration and login.
- Scan configuration via form.
- Execution of different scan types (`host_discovery`, `open_ports`, `os_services`).
- Scan history management.
- Structured scan results with visualizations.
- Downloadable scan reports.

### Functional requirements
Use case diagram:
```
[User] ---> (Register / Login) ---> (Create Scan)
[User] ---> (Run Scan) ---> (View Results)
[User] ---> (Access Dashboard) ---> (Download Report)
```
-All actions require JWT-based authentication.

-Only the scan owner can view or modify their scans.

### Client Design – GUI Layout

- **Login / Register Screen** – Authentication.
- **Scan List Screen** – View, edit, delete scans.
- **Scan Form Screen** – Create new scan.
- **Scan Detail Screen** – Show status, results, and actions (run/cancel).
- **Dashboard Screen** – Charts and summaries.

Screen workflow
```
Login/Register → Scan List → [Create Scan] → Scan Detail → Dashboard
```

Navigation is handled via React Router.
Axios is used for API calls with JWT token in Authorization header.

### Client Implementation

- Frontend built with **React**, **Axios**, and **MUI**.
- Fetches data from Django API and updates state dynamically.
- All scan actions call backend endpoints over **HTTPS** in production.

Web API Production Deployment
Deployment architecture – Overview
- **Frontend:** React, served via Nginx static files.
- **Backend:** Django REST API with Gunicorn.
- **Database:** PostgreSQL, manually configured.
- **Scan Engine:** Nmap installed on server.

### Tools Description

- **Django REST Framework:** Backend API development.
- **PostgreSQL:** Persistent storage of scans and results.
- **React + MUI:** Responsive frontend.
- **Nginx:** Reverse proxy for both frontend and backend.
- **Nmap:** Network scanning engine.
- **Bash installation script (`setup.sh`):** Automates environment setup without containerization.

### Deployment Steps

1. Clone repository.
2. Configure `.env` for frontend API base URL.
3. Run `setup.sh` to install dependencies, configure DB, run migrations, and start both servers.
4. Access frontend on port **8080** and backend on port **8000**.

### Use of AI

Used ChatGPT for:
- Structuring documentation according to Deadline 5 template.
- Drafting use case and workflow diagrams.
- Optimizing deployment architecture description.


