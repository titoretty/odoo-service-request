# 🛠️ Odoo Service Request Management Module

A custom **Odoo 17 Community Edition** module for managing internal and
external service requests within an ERP environment. Built as a portfolio
project to demonstrate Odoo module development, ORM usage, REST API
integration, and QWeb reporting.

---

## 📋 Features

- **Custom ORM Model** — `service.request` with fields for title,
  description, priority, category, status, and assigned technician
- **Full UI Views** — Form, List, Kanban (grouped by state), and
  Search views built with Odoo XML
- **Workflow Management** — Status transitions (New → In Progress →
  Resolved / Cancelled) with tracked chatter history
- **Email Notifications** — Automated mail template triggers on
  technician assignment using Odoo's mail module
- **REST API Controller** — JSON endpoints to create and retrieve
  service requests from external systems
- **QWeb PDF Report** — Printable service request report with
  technician assignment details
- **Role-Based Access** — Security groups for Technician and Manager
  roles with model-level ACL configuration
- **PostgreSQL** — Schema managed via Odoo ORM with optimized
  relational fields

---

## 🗂️ Module Structure

```
service_request/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   └── service_request.py
├── views/
│   ├── service_request_views.xml
│   └── menu_items.xml
├── controllers/
│   ├── __init__.py
│   └── api.py
├── reports/
│   ├── service_request_report.xml
│   └── service_request_report_template.xml
├── security/
│   ├── security_groups.xml
│   └── ir.model.access.csv
└── data/
    └── mail_template.xml
```

---

## 🚀 Installation

### Prerequisites
- Docker & Docker Compose installed
- Git

### Setup

```bash
# Clone the repository
git clone https://github.com/titoretty/odoo-service-request.git
cd odoo-service-request

# Start Odoo 17 + PostgreSQL via Docker
docker-compose up -d

# Access Odoo at
http://localhost:8069
```

### Install the Module

1. Login to Odoo
2. Enable Developer Mode → Settings → Activate Developer Mode
3. Go to **Apps** → **Update Apps List**
4. Search for **"Service Request"** → Click **Install**

---

## 🔌 REST API Endpoints

### Create a Service Request
```http
POST /api/service-request
Content-Type: application/json
Authorization: Bearer 

{
  "title": "Printer not working",
  "description": "Office printer on 2nd floor is offline",
  "category": "hardware",
  "priority": "2"
}
```

**Response:**
```json
{
  "id": 42,
  "status": "created"
}
```

---

### Get a Service Request
```http
GET /api/service-request/42
Authorization: Bearer 
```

**Response:**
```json
{
  "id": 42,
  "title": "Printer not working",
  "state": "draft",
  "priority": "2",
  "assigned_to": null
}
```

---

## 🧪 Testing the API with Postman

Import the collection below or test manually:

|
 Method 
|
 Endpoint 
|
 Description 
|
|
--------
|
----------
|
-------------
|
|
 POST 
|
`/api/service-request`
|
 Create new request 
|
|
 GET 
|
`/api/service-request/<id>`
|
 Get request by ID 
|
|
 GET 
|
`/api/service-requests`
|
 List all requests 
|

---

## 🖥️ Screenshots

> *(Screenshots will be added after UI implementation)*

|
 View 
|
 Preview 
|
|
------
|
---------
|
|
 Kanban Board 
|
 Coming soon 
|
|
 Form View 
|
 Coming soon 
|
|
 PDF Report 
|
 Coming soon 
|
|
 API Response (Postman) 
|
 Coming soon 
|

---

## 🛠️ Tech Stack

|
 Layer 
|
 Technology 
|
|
-------
|
-----------
|
|
 ERP Framework 
|
 Odoo 17 Community 
|
|
 Backend 
|
 Python 3.11, Odoo ORM 
|
|
 Frontend 
|
 Odoo XML Views, JavaScript, CSS 
|
|
 Database 
|
 PostgreSQL 15 
|
|
 API 
|
 Odoo JSON-RPC Controller 
|
|
 Reporting 
|
 QWeb PDF Templates 
|
|
 Containerization 
|
 Docker, Docker Compose 
|
|
 Version Control 
|
 Git, GitHub 
|

---

## 📖 Key Odoo Concepts Demonstrated

- **Model Definition** — `models.Model` with field types, constraints,
  and computed fields
- **ORM Methods** — `create`, `write`, `browse`, `search`,
  `@api.onchange`, `@api.depends`
- **View Inheritance** — Extending base Odoo views using `_inherit`
  and XPath expressions
- **Security** — ACL via `ir.model.access.csv`, security groups in XML
- **Mail Integration** — `mail.thread` mixin for chatter and
  automated email templates
- **HTTP Controller** — Custom REST endpoints using `http.Controller`
  and `@http.route`
- **QWeb Reports** — PDF generation using Odoo's report engine

---

## 👨‍💻 Author

**Tito Retty** — Full Stack Developer | MCA 2026  
🔗 [Portfolio](https://tito-retty.vercel.app) |
[LinkedIn](https://linkedin.com/in/titoretty) |
[GitHub](https://github.com/titoretty)

---

## 📄 License

MIT License — free to use for learning and reference.
