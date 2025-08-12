## Welcome to the Network Scanner Project

This project is a full-stack web application designed for managing and executing network scans using Nmap. The system enables users to authenticate, configure scanning tasks, launch scans, and view real-time results and summaries all through a secure RESTful API and interactive user interface.

## Key Features
- User registration and **JWT-based authentication**.
- Custom scan creation (**host discovery**, **open ports**, **OS detection**).
- Scan execution using **Nmap**.
- Scan progress tracking and result storage (**JSON**).
- Dashboard with visual summaries.
- User activity logging.
- Full API documentation with **Swagger** (OpenAPI 3).
- **PostgreSQL** for persistent data.



Component | Stack
-- | --
Backend | Django REST Framework
Frontend | React.js + MUI
Auth | JWT (SimpleJWT)
Scanning | Nmap
Documentation | drf-spectacular + Swagger UI
Database | PostgreSQL
| Web server           | Nginx   |

## Access:

Swagger API docs → http://YourServerIP:8000/api/docs/

React frontend → http://YourServerIP:8080/



## Author
Mohammad Mahdi Salmani

Mohammad.salmani@oulu.fi

University of Oulu — Master's in Web Development



