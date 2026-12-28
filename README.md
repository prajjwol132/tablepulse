# TablePulse — Restaurant QR Ordering & Kitchen Display System

**Project 28** | **Group:** Future dev (BIT 5th Semester, Section H)  
**Institution:** Texas College of Management and IT  
**Lecturer:** Mr. Saroj Dhital (`saroj.dhital@texascollege.edu.np`)

---

## Overview

**TablePulse** is a web-based Restaurant QR Ordering and Kitchen Display System (KDS) designed to streamline dine-in ordering and real-time kitchen ticket tracking. Customers scan a table-specific QR code to browse the menu and place orders from their phones, while kitchen staff view, prioritize, and update order statuses live on a Kitchen Display board.

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React |
| **Backend** | Node.js + Express (OpenAPI documented) |
| **Database** | PostgreSQL |
| **Containerization** | Docker & Docker Compose |
| **Collaboration & CI/CD** | GitHub (Issues, Projects, Pull Requests, Actions) |

## Team — Future dev

| Name | Role | GitHub | College Email |
|---|---|---|---|
| **Prajjwol Bhandari** | Team Leader | [@prajjwol132](https://github.com/prajjwol132) | `24f-bit.296@texascollege.edu.np` |
| **Biraj Pyakurel** | Developer | [@Biraj687](https://github.com/Biraj687) | `24f-bit.285@texascollege.edu.np` |
| *Member 3 (TBA)* | Developer | *To be added* | *To be added* |

## Repository Structure

```text
tablepulse/
├── frontend/          # React client (QR Menu Ordering UI & Kitchen Display System)
├── backend/           # Node.js + Express REST API (OpenAPI) & PostgreSQL integration
├── docs/              # Project charter, AI usage log, architecture & API docs
│   ├── charter.md
│   └── ai-usage-log.md
├── .gitignore
└── README.md
```

## Getting Started (Local Setup)

1. Clone the repository:
   ```bash
   git clone https://github.com/prajjwol132/tablepulse.git
   cd tablepulse
   ```
2. Create a feature branch before making changes (never push directly to `main`):
   ```bash
   git checkout -b feat/<short-description>
   ```
3. Commit your work using clear messages and open a Pull Request for peer review.

## Documentation

- [Team Charter](docs/charter.md)
- [AI Usage Log](docs/ai-usage-log.md)
